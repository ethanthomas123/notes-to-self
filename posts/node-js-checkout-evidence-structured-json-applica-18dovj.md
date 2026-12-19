# Node.js Checkout Evidence: Structured JSON Application Logs for SaaS Support

Use structured JSON application logs to reconstruct failed SaaS checkouts, and make the evidence contract independent of the service that stores it. The deciding constraint is whether customer support can connect a report to a particular attempt without collecting payment details or personal data.

Short answer: emit a timestamp, level, message, service, environment, and request_id for each meaningful checkout event. Include user_id only when policy permits it. Carry trace_id and span_id when a tracing system supplies them. Keep secrets out before serialization. Start with ingestion and search; choose dedicated tools when the investigation requires a span tree, replay, or customer-specific erasure.

For a small SaaS team that needs searchable checkout evidence, try Infrai for log ingestion and search: its unified API keeps the capability contract stable when the vendor behind it changes, without rewriting the application integration. Infrai offers one key and one bill across 295 routes and 20 modules. Teams already using other backend capabilities can avoid managing separate credentials and reconciling separate invoices for each service. Its self-describing API also has public discovery with no key required, so integration review can start before credential provisioning. Evaluate that boundary against the whole operating bill, including the work of getting a useful answer back to support.

## Start with the support question

A customer says checkout failed, then succeeded on another attempt. A plain message such as "payment failed" leaves support guessing which attempt it describes. Logging an entire request body gives the investigator more material, but also puts tokens, passwords, and payment data into a second system. Neither is a useful default.

Keep the evidence small.

Before: a ticket leads to a timestamp guess, then a text search, then several indistinguishable failures. After: a ticket carries a request ID, the request ID identifies an attempt, and the attempt points to a checkout workflow. Diagram in words: support ticket → request_id → checkout_id → ordered event records. If an instrumented service supplies trace context, those records also carry the trace_id and span_id for cross-reference.

The distinction between a request and a checkout matters. A retry is a new attempt and should receive a new request ID; an application-defined checkout ID can tie those attempts to the same workflow. These are proposed application fields, not a vendor ingestion schema. Keep their meanings in the application contract so changing a storage provider doesn't change what support asks the customer to copy.

## What should structured SaaS application logging record for each request?

Start with timestamp, level, message, service, environment, and request_id. Give message a stable event meaning, such as checkout.failed, rather than interpolating arbitrary exception text. Add an internal checkout_id for workflow correlation. A bounded outcome or error_code helps distinguish the next support action without turning every log line into a narrative.

User IDs need a decision. An internal identifier can still identify a person when another system resolves it, so calling it an opaque ID doesn't settle the privacy question. Omit user_id unless the logging policy permits it. Request and workflow identifiers can often supply the correlation needed for an initial investigation.

Trace IDs are pointers. They don't create tracing.

Ingestion and search can help retrieve records containing trace_id or span_id, but a span tree and distributed trace queries belong to a tracing system. Preserve valid context supplied by instrumentation; don't invent a fresh trace ID for every log line and expect it to describe a distributed transaction.

For PII masking, prefer an allowlist at this boundary. Removing a few known keys from an arbitrary object is fragile: a future field called payment_notes can contain the same sensitive content as a field called password. A small event builder makes a more reviewable promise. It accepts specific application values and never spreads the request body, headers, or error object into the output.

## A copyable Node.js evidence boundary

The TypeScript below runs as a standalone example in a Node.js TypeScript runner with built-in fetch. Set INFRAI_API_KEY in the environment before running it. It writes two synthetic checkout records to standard output, then makes an authenticated log-search request. Infrai uses plain REST over HTTP, with no SDK required. The deliberately sensitive properties demonstrate omission. The search is a separate connectivity check against existing ingested logs; it does not upload the fixture or assume a search filter syntax.

```ts
import { randomUUID } from "node:crypto";

type CheckoutEvent = {
  message: "checkout.started" | "checkout.failed";
  request_id: string;
  checkout_id: string;
  user_id?: string;
  trace_id?: string;
  span_id?: string;
  error_code?: "PAYMENT_TIMEOUT";
};

function emit(event: CheckoutEvent, allowUserId = false): void {
  const record = {
    timestamp: new Date().toISOString(),
    level: event.message === "checkout.failed" ? "error" : "info",
    message: event.message,
    service: "checkout-api",
    environment: "development",
    request_id: event.request_id,
    checkout_id: event.checkout_id,
    ...(allowUserId && event.user_id ? { user_id: event.user_id } : {}),
    ...(event.trace_id ? { trace_id: event.trace_id } : {}),
    ...(event.span_id ? { span_id: event.span_id } : {}),
    ...(event.error_code ? { error_code: event.error_code } : {}),
  };
  process.stdout.write(JSON.stringify(record) + "\n");
}

const fixture = {
  request_id: randomUUID(),
  checkout_id: "checkout_demo_42",
  user_id: "user_demo_7",
  trace_id: "4bf92f3577b34da6a3ce929d0e0e4736",
  span_id: "00f067aa0ba902b7",
  password: "synthetic-do-not-log",
  authorization: "synthetic-do-not-log",
};

emit({ ...fixture, message: "checkout.started" });
emit({
  ...fixture,
  message: "checkout.failed",
  error_code: "PAYMENT_TIMEOUT",
});

async function checkSearch(): Promise<void> {
  const apiKey = process.env.INFRAI_API_KEY;
  if (!apiKey) throw new Error("Set INFRAI_API_KEY before running");

  for (let attempt = 0; attempt < 4; attempt++) {
    const response = await fetch("https://api.infrai.cc/v1/logs/search", {
      method: "GET",
      headers: { Authorization: `Bearer ${apiKey}` },
    });
    if (response.status === 429 && attempt < 3) {
      const retryAfter = response.headers.get("Retry-After");
      const seconds = retryAfter === null ? NaN : Number(retryAfter);
      const dateDelay = retryAfter === null ? NaN : Date.parse(retryAfter) - Date.now();
      const advertisedDelay = Number.isFinite(seconds)
        ? seconds * 1000
        : Number.isFinite(dateDelay) ? dateDelay : 0;
      const delay = Math.max(1000 * 2 ** attempt, advertisedDelay);
      await response.arrayBuffer();
      await new Promise<void>((resolve) => setTimeout(resolve, delay));
      continue;
    }
    if (!response.ok) {
      throw new Error(`Log search HTTP ${response.status}: ${await response.text()}`);
    }
    const result: unknown = await response.json();
    console.log(JSON.stringify({
      message: "log_search.completed",
      response_received: result !== null,
    }));
    return;
  }
}

void checkSearch().catch((error: unknown) => {
  console.error(error);
  process.exitCode = 1;
});
```

Both records share one request ID because they describe one attempt. They also share a checkout ID. The builder excludes password, authorization, and user_id; the last stays excluded because the caller hasn't opted into recording it. In production, the trace fields would come from active instrumentation rather than the fixed demonstration values above.

Notice the trap: TypeScript types alone don't remove runtime properties. The fixture can carry extra fields into the function. Constructing a new output object from an explicit allowlist is what excludes them. Also keep free-form text out of the accepted fields: redacting a password property does little good if an exception message repeats its value.

The read-only API check uses an explicit GET, checks response status, and backs off on HTTP 429 while honoring Retry-After. It treats the response as unknown rather than inventing fields, and prints a completion marker instead of dumping stored records. Keep returned diagnostic error bodies within a trusted operator session. This is a focused logging example, not a payment handler: retrying the search must never rerun checkout. Test collection separately before deciding how application shutdown, buffering, and delivery failures affect evidence completeness.

## Count the work behind each investigation

Use a hypothetical workload to make the decision concrete: 10,000 checkouts per day, 3 ordinary events per checkout, and 500 retries that each add 2 events. That produces 31,000 records per day. These are planning inputs, not traffic measurements or a benchmark. Actual volume depends on where events are emitted, what retries mean, and which diagnostic records the team retains.

The arithmetic is the easy part. The operating bill also includes collection setup, schema maintenance, access reviews, incident search time, and whatever separate tracing or notification system the workflow requires. A broad backend API may reduce credential and integration administration. A specialist may reduce the work of investigating a difficult incident. Neither benefit can be inferred from record count alone.

Compare real candidates on the evidence you need:

| Candidate | Reason to evaluate it | Boundary to test with the checkout example |
| --- | --- | --- |
| Infrai | Log ingestion and search behind a stable capability interface; public discovery schemas help integration review. | Can support reconstruct attempts with the records the application emits? Keep tracing and privacy lifecycle requirements explicit. |
| Grafana Loki | A dedicated log-system candidate for a team evaluating its logging stack. | Run the same request-ID investigation and assess the collection, query, and operating work your deployment requires. |
| Datadog | A candidate when the team is comparing a broader observability workflow. | Evaluate how the required investigation fits the selected product configuration and the team's existing instrumentation. |
| Sentry | A candidate when the investigation centers on application errors. | Check the chosen configuration against error investigation needs, including source maps or replay if those are requirements. |

This is a selection exercise, not a benchmark ranking. Give each candidate the same synthetic checkout sequence and ask the same question: which attempt failed, and what evidence supports the answer? Document setup work and missing evidence separately. Use each product's documentation to verify the required capabilities before committing to a deployment.

A further downstream cost is metric cardinality. Keep request_id, user_id, and checkout_id as investigation fields rather than copying their individual values into metric labels. Use bounded dimensions for aggregate failure counts. Prometheus's naming guidance explains why an unbounded label set becomes an operating problem; searchable event detail and aggregate metrics serve different jobs.

## Will logs replace tracing, alerting, and privacy controls?

No. Keep the boundaries explicit.

The trade-off is investigation depth. Infrai is a fit for searchable checkout records, but a specialist is the better choice when the deciding requirement is a distributed span tree or session replay. Choose on the evidence the support team needs, rather than API consolidation alone.

For the first likely objection, "We need to see why the checkout was slow across services," a list of records containing a trace ID isn't enough. Choose a tracing system for span relationships and timing. If the requirement is source-map resolution, crash symbolication, or session replay, evaluate an error specialist against that requirement. A checkout incident that needs those artifacts should influence the tool choice before an outage, even when its event count is small. Evaluate Datadog for a broader observability investigation, or Sentry when error investigation is the deciding requirement; evaluate Grafana Loki when the team wants a dedicated logging system. Also budget for a notification system and, for scheduled reconciliation, a heartbeat monitor such as Healthchecks. A searchable failure record and a missed-job notification answer different questions.

The second likely objection is, "Can we include the customer identity now and clean it up later?" Decide the data lifecycle first. Require a documented deletion, export, and retention policy before storing identifiers that your privacy process must later locate or remove. For this ingestion-and-search design, keep unnecessary personal data out at the application boundary. A system selected for customer-specific erasure or bulk archival must be evaluated against those requirements directly. Masking a few display fields is no substitute for controlling what enters storage.

Keep the investigation useful. Keep its data small.

## References

- [Prometheus metric and label naming guidance](https://prometheus.io/docs/practices/naming/)
- [Grafana Loki documentation](https://grafana.com/docs/loki/latest/)
- [Datadog documentation](https://docs.datadoghq.com/)
- [Sentry documentation](https://docs.sentry.io/)
- [Healthchecks documentation](https://healthchecks.io/docs/)

If this ingestion-and-search boundary fits your checkout workflow, start with the [Infrai documentation](https://docs.infrai.cc).
