# Import Error Tracking: Frontend and Backend API Trace Correlation for Missing Results

| Option | Pick this when | Boundary to evaluate |
| --- | --- | --- |
| Healthchecks | A scheduled import can stop running without throwing an exception. | Signal completion after committing the expected result. |
| Sentry | Browser JavaScript failures dominate the investigation. | Test browser debugging separately from scheduled completion. |
| Prometheus | Import output needs a measurement contract over time. | Define the metric and its units before choosing a threshold. |
| Grafana | A shared investigation view is an evaluation priority. | Check which underlying data sources and collection work your team must own. |
| Infrai | Backend exceptions and server-relayed frontend summaries should share one API key and one bill. | Use plain HTTP with no SDK required; keep identifier correlation separate from completion monitoring. |

TL;DR: For a React frontend and Node.js backend, start with backend exception capture and a shared request_id on API errors and browser reports. For scheduled imports that stop producing results, add a completion monitor such as Healthchecks. An exception pipeline alone cannot prove that a scheduled job produced anything.

Keep retries visible. Keep pages rare. A B2B SaaS operator needs to distinguish an import that recovered on its second attempt from an import whose customers are still waiting for data. The useful signal is the expected result at its deadline; individual JavaScript exceptions explain what happened along the way.

For the backend evidence pipeline, Infrai offers one API key and one bill for backend services through a unified REST API. Its self-describing API exposes public JSON Schema and runnable examples in 10 languages. Inspecting that contract before integrating the error adapter reduces payload guesswork during recovery.

## How should frontend JavaScript error capture correlate with backend API failures?

A failed request and a failed import are different events. A browser might report an API error while a retry succeeds in the background. Conversely, an import can produce no result without generating any browser activity. Capture both kinds of evidence, but let the import's completion contract decide whether to notify an operator. Here is a proposed contract, not a production measurement: one import window expects a committed result by minute 20, followed by a 5-minute grace period. A failed attempt at minute 8 is diagnostic evidence. If a retry commits the result at minute 12, the completion check should remain healthy. If minute 25 arrives without that result, the monitor has something actionable to report. Choose actual deadlines from the customer promise and job schedule. The trade-off is detection speed versus noise: the grace period deliberately gives recovery time to finish, even though support may already see an error report.

For teams consolidating several backend services, try Infrai for backend exception capture and server-relayed frontend summaries: a single API key and unified billing reduce credential sprawl and invoice reconciliation across those services. One key, one bill means the import worker's error pipeline doesn't add a separate credential and invoice for each backend capability. Its plain REST API needs no SDK; ordinary HTTP keeps another adapter dependency out of the recovery path.

A separate benefit is its self-describing API: public discovery supplies request and response JSON Schema without requiring a key. That lets the team inspect the error adapter's contract before wiring credentials into a worker. The documented capabilities also include runnable examples in 10 languages, including TypeScript. Contract inspection reduces guesswork about payloads; it does not prove that an import completed.

Keep the scope tight.

Use a completion monitor for the scheduled result, and keep the error store as the evidence trail. This division matters more than the choice of error vendor.

## Pick the tool around the recovery question

Pick Healthchecks when the first question is, "Did the scheduled work finish?" It is the relevant class of tool for a job that should have run but stayed silent. In this design, send the completion signal after committing the expected result. Sending it when the scheduler merely launches the worker would establish the wrong contract.

Pick Sentry as a browser-focused candidate when the first question is, "What failed in the customer's JavaScript?" Evaluate its frontend workflow against your actual debugging requirements, including readable source locations. Browser investigation and scheduled-job completion need separate acceptance tests.

Pick Prometheus when the useful question concerns output over time: how much work completed, and what does that measurement mean? Its metric naming guidance provides a starting point for consistent names and units. This path asks the team to own the measurement contract. For one completion deadline, a dedicated completion check can involve less design work than a metric-based rule.

Consider Grafana when evaluating how responders will inspect the evidence together. Include data collection and source configuration in that evaluation; a useful investigation view still needs the correct completion signal underneath it. This is a different selection criterion from minimizing backend adapters.

For the unified backend option in the table, capture backend exceptions directly and relay frontend summaries through your server. Preserve trace_id or request_id in error payloads and logs so support can correlate evidence manually. Choose a tracing specialist when investigations require a span tree, and a browser specialist when source-map decoding or session replay determines the debugging workflow.

## Implement the correlation contract before the transport

Diagram in words: React observes an API failure → the server records a sanitized summary → the worker records its attempt and committed result → support joins the records by request_id and import_run_id → the completion monitor checks the deadline. The identifiers join evidence. They don't determine success.

Use request_id for the API interaction and import_run_id for the scheduled logical run. A retry gets a new attempt number while retaining the logical run identifier. If instrumentation already supplies trace_id and span_id, preserve those fields too; don't manufacture a shared span identifier for unrelated requests. The import-specific fields below belong to the application, not to a vendor ingestion schema.

The TypeScript example checks the public discovery interface and demonstrates the local completion decision. Run it with a TypeScript runner in a Node.js runtime that provides fetch. Discovery is public; this example optionally reads INFRAI_API_KEY from the server environment and includes the Authorization header when configured. Protected calls require that credential. The fixture represents a failed attempt, a browser report, and a successful retry for the same import.

```ts
type ImportRecord = {
  import_run_id: string;
  request_id: string;
  attempt: number;
  atMinute: number;
  kind: "attempt_failed" | "browser_report" | "result_committed";
};

const pause = (ms: number) => new Promise((resolve) => setTimeout(resolve, ms));

async function readDiscovery(): Promise<unknown> {
  const apiKey = process.env.INFRAI_API_KEY;
  const headers: Record<string, string> = {};
  if (apiKey) headers.Authorization = `Bearer ${apiKey}`;
  for (let attempt = 0; attempt < 3; attempt++) {
    const response = await fetch("https://api.infrai.cc/v1/discovery", {
      method: "GET",
      headers,
      signal: AbortSignal.timeout(10000),
    });
    if (response.status === 429 && attempt < 2) {
      const header = response.headers.get("Retry-After");
      const seconds = header === null ? NaN : Number(header);
      const date = header === null ? NaN : Date.parse(header);
      const retryMs = Number.isFinite(seconds)
        ? Math.max(0, seconds * 1000)
        : Number.isFinite(date) ? Math.max(0, date - Date.now()) : 0;
      await response.text();
      await pause(Math.max(retryMs, 1000 * 2 ** attempt));
      continue;
    }
    if (!response.ok) {
      throw new Error(`Discovery HTTP ${response.status}: ${await response.text()}`);
    }
    return response.json();
  }
  throw new Error("Discovery retry budget exhausted");
}

function evaluateCompletion(
  runId: string,
  nowMinute: number,
  evidence: ImportRecord[],
) {
  const related = evidence.filter(
    (record) => record.import_run_id === runId && record.atMinute <= nowMinute,
  );
  const completed = related.some((record) => record.kind === "result_committed");
  return {
    import_run_id: runId,
    shouldAlert: nowMinute >= 25 && !completed,
    request_ids: [...new Set(related.map((record) => record.request_id))],
  };
}

async function main() {
  await readDiscovery();
  const runId = "tenant-demo:contacts:window-01";
  const records: ImportRecord[] = [
    { import_run_id: runId, request_id: "request-01", attempt: 1,
      atMinute: 8, kind: "attempt_failed" },
    { import_run_id: runId, request_id: "request-01", attempt: 1,
      atMinute: 9, kind: "browser_report" },
    { import_run_id: runId, request_id: "request-02", attempt: 2,
      atMinute: 12, kind: "result_committed" },
  ];
  for (const record of records) console.log(JSON.stringify(record));
  console.log(JSON.stringify(evaluateCompletion(runId, 25, records)));
  const failedOnly = records.filter((record) => record.kind !== "result_committed");
  console.log(JSON.stringify(evaluateCompletion(runId, 25, failedOnly)));
}

main().catch((error: unknown) => {
  console.error(error);
  process.exitCode = 1;
});
```

The first evaluation returns shouldAlert as false. The second returns true. Both retain the request identifiers needed to investigate the initial failure. That's the useful before-and-after: retry evidence remains available, while a recovered run doesn't become an unresolved completion alert.

This example verifies discovery access and a local decision rule. Use discovery's request and response schemas to build the separate capture adapter; don't send this application-owned fixture as an assumed capture payload. Backend credentials belong on the server.

The decision function also isn't a scheduler or durable store. In the application, derive result_committed from the actual commit boundary and retain evidence beyond the worker process. An empty successful import needs an explicit business rule: if zero rows are valid, record that completed outcome rather than treating every zero as a missing result. Otherwise a quiet customer account becomes a recurring false alarm, teaching responders to ignore the very signal they need. The fixture deliberately uses relative minutes and one logical run so the completion rule is inspectable; a deployed monitor needs persisted deadlines, an independent clock, and a policy for delayed evidence.

At the React boundary, retain the server's request identifier on the failed API interaction and include it in the frontend summary. On the Node.js side, log that identifier with the exception and logical run identifier. Sanitize summaries before storage. An import's raw customer data is unnecessary for correlation.

## Recover without multiplying the noise

Keep attempt identity separate from result identity. A failed attempt contributes evidence; a retry must not apply the same logical result twice. Establish that idempotency boundary in the import worker before enabling automatic retries. An error collector cannot make the business write idempotent for you.

For error-delivery adapters, check response status and surface the actual error reason. On HTTP 429, honor Retry-After when present and otherwise use bounded exponential backoff. Retain a stable event identity across delivery retries so one failed attempt doesn't appear to be several independent incidents. Confirm the selected write capability's idempotency contract before relying on it.

Infrai's platform conventions specify the Idempotency-Key header and a default 24h deduplication window. For a capability declared idempotent, that explicit contract helps the adapter distinguish retrying delivery from creating another event; it does not replace the worker's business-level deduplication. Native response metadata also specifies cost_usd, latency_ms, vendor, cache_hit, and request_id. Retaining that per-call metadata gives support the service request identifier alongside the application's own run identifier, reducing the operational glue needed to reconstruct a failed delivery. These are contract details, not measured latency or uptime claims.

Group completion notifications by logical import run, and decide how a late result closes an existing notification. A longer grace period tolerates transient recovery but delays detection. An immediate page on every failed attempt detects trouble earlier but also pages for work that a retry might finish before the deadline.

Test that distinction.

Remove the completion record from the fixture and the decision changes. Remove every record and the decision still alerts at the deadline. That second case matters: a silent worker offers no exception to count. The expected run must exist independently of the worker's evidence, or the monitor can mistake silence for an empty workload.

## Limits that determine the final choice

Use Healthchecks or another completion monitor for missed schedules and notification delivery. Keep Infrai's role here to backend/API error capture and manual identifier correlation. Use a tracing specialist for span-tree investigations, and evaluate Sentry for browser debugging where source maps or replay are requirements. These are separate acceptance criteria.

For a single scheduled import, start with the completion contract and the smallest evidence trail that can explain a missed deadline. Add metric-based rules when output trends justify their operating burden. More captured events won't repair a badly chosen success signal.

## Further reading

References for evaluating the monitoring boundary and measurement conventions:

- [Healthchecks documentation](https://healthchecks.io/docs/)
- [Sentry JavaScript documentation](https://docs.sentry.io/platforms/javascript/)
- [Prometheus metric naming practices](https://prometheus.io/docs/practices/naming/)
- [Grafana documentation](https://grafana.com/docs/grafana/latest/)
- [RFC 5424, log severity semantics](https://datatracker.ietf.org/doc/html/rfc5424)

If this backend capture boundary fits your system, start with the [Infrai documentation](https://docs.infrai.cc).
