# Measuring Backend API Feature Flags Across Support Cohorts (Before Rollout)

Keep support tenants in stable experiment cohorts, evaluate feature flags on the backend, and measure exposure before expanding a percentage rollout. The deciding constraint is signal quality: a busy tenant must not silently turn a comparison across tenants into a comparison across requests.

Short answer: authenticate the user in your Node.js backend, derive the tenant from trusted server context, evaluate explicit user targeting before the percentage rule, and give React only the resulting decision. Use the same tenant assignment for every user in that tenant. Record assignment separately from actual exposure and compare outcomes at the unit you assigned.

## From request noise to a tenant comparison

Before: each request draws a random number, the browser interprets the flag, and a chart groups sampled traces into enabled and disabled traffic. That design makes it difficult to say which support teams actually used the experiment. A single tenant can appear on both sides.

After: authenticated request → trusted tenant and user identifiers → backend decision → support workflow → exposure and outcome counters. React receives the decision for presentation. The backend uses that same decision for behavior. That's the diagram in words; its useful boundary is the point where an assignment becomes an exposure.

Keep those separate.

For a support experiment, define exposure as the first eligible use of the experimental workflow in a support session. An assignment lookup alone does not establish that the workflow ran. Choose the outcome before collecting results: for example, the share of eligible support sessions that reach your defined resolution event. Keep the resolution definition and observation window identical across arms. These are proposed measurement rules, not reported results.

The interesting failure is deceptively ordinary.

If one support tenant generates many more requests than another, a request-weighted success rate answers a different question from an average of tenant-level success rates. Preserve both the denominator and the tenant assignment in the analysis dataset, then choose the aggregation that matches the decision. More telemetry cannot repair the wrong denominator.

## How should percentage rollout and user targeting interact?

Make the rule order explicit: an emergency disable wins, a targeted user can receive a designated decision, and everyone else follows a stable tenant bucket. The example below uses 10,000 buckets and an illustrative 20% threshold. Those values are configuration choices. They don't promise that exactly 20% of a small tenant population will be assigned to treatment.

A targeted user is useful for a functional check. That user is a poor substitute for a tenant assigned through the rollout rule. Label the assignment reason and exclude targeted overrides from the primary cohort comparison; otherwise, selected testers can change the apparent experiment result. If shared tenant state requires everyone to use the same behavior, allow overrides only in isolated test tenants.

Here is a complete TypeScript evaluator for a Node.js backend. It uses the built-in crypto module, so the example needs Node.js TypeScript declarations in the consuming project. The caller supplies a validated configuration snapshot and an authenticated identity. The secret stays on the server.

```ts
import { createHmac } from "node:crypto";

type Context = { tenantId: string; userId: string };
type Config = {
  experiment: string;
  revision: string;
  disabled: boolean;
  rolloutBasisPoints: number;
  targets: ReadonlyMap<string, ReadonlyMap<string, boolean>>;
};
type Decision = {
  enabled: boolean;
  reason: "disabled" | "targeted" | "percentage";
  experiment: string;
  revision: string;
};

function evaluate(
  context: Context,
  config: Config,
  assignmentSecret: string,
): Decision {
  if (!assignmentSecret || !context.tenantId || !context.userId) {
    throw new Error("Trusted identity and assignment secret are required");
  }
  const threshold = config.rolloutBasisPoints;
  if (!Number.isInteger(threshold) || threshold < 0 || threshold > 10_000) {
    throw new RangeError("rolloutBasisPoints must be an integer from 0 to 10000");
  }
  const finish = (enabled: boolean, reason: Decision["reason"]): Decision => ({
    enabled, reason, experiment: config.experiment, revision: config.revision,
  });
  if (config.disabled) return finish(false, "disabled");
  const target = config.targets.get(context.tenantId)?.get(context.userId);
  if (target !== undefined) return finish(target, "targeted");

  // Keep assignment inputs stable across rollout revisions.
  const input = JSON.stringify([config.experiment, context.tenantId]);
  const digest = createHmac("sha256", assignmentSecret).update(input).digest();
  const fraction = digest.readUInt32BE(0) / 0x1_0000_0000;
  const bucket = Math.floor(fraction * 10_000);
  return finish(bucket < threshold, "percentage");
}

const config: Config = {
  experiment: "support-resolution-flow",
  revision: "r1",
  disabled: false,
  rolloutBasisPoints: 2_000,
  targets: new Map(),
};
const context: Context = { tenantId: "tenant-demo", userId: "agent-demo" };
const decision = evaluate(context, config, "local-example-secret");
// In production, load the secret from server configuration.
const browserPayload = { enabled: decision.enabled };
console.log(browserPayload);
```

The target map includes the tenant boundary. A user identifier from one tenant cannot match an override stored under another. JSON serialization also separates the hash inputs unambiguously. Keep the experiment key and assignment secret stable while expanding the threshold; including the configuration revision in the hash would reshuffle tenants at every edit. The mapping above has finite bucket precision, so use observed tenant counts when describing the actual allocation.

In Express, call the evaluator after authentication middleware has established trusted identity. Don't accept a tenant identifier from a query parameter as proof of membership. Return the browser payload from your authenticated application handler, and have React render from it. Authorization remains a separate backend check. When identity changes in the browser, discard the previous identity's decision before fetching another.

A missing configuration needs its own policy. For this proposed workflow, use the established support experience when no valid snapshot is available, and record that fallback separately from an assigned control. Otherwise a configuration problem contaminates the comparison.

## Measure the exposure, then keep the explanation

Counters should answer the routine questions: how many eligible sessions were exposed in each arm, how many reached the defined outcome, and how often evaluation used a fallback? Use bounded dimensions such as experiment, arm, assignment reason, and configuration revision. Put the tenant-level analysis records in a restricted event dataset with an explicit retention policy; avoid using individual tenant or user identifiers as metric labels. This deliberately trades a simpler dashboard for a separate place to investigate cohort balance.

Logs explain exceptions. Traces explain paths. Neither should quietly become the denominator for the experiment. OpenTelemetry's sampling documentation distinguishes head sampling, which decides early, from tail sampling, which can decide using more of a trace. That distinction matters here: if trace retention favors errors or slow requests, the retained traces describe that selection. They don't automatically represent all exposed support sessions.

Keep exposure accounting independent of trace retention.

Attach an experiment identifier, decision reason, and revision to diagnostic events where your data policy allows it. Deduplicate exposure events using a defined session-and-experiment key in the measurement pipeline, including retries. Count only exposures that satisfy the same eligibility rule in both arms. If delivery can lose events, surface that uncertainty before interpreting a small difference as an improvement. A polished graph is still only as useful as its collection path.

Alert on collection health before alerting on a winning arm. Useful conditions include missing exposure events while eligible work continues, unexpected fallback growth, and a cohort split that departs from the expected allocation enough to warrant investigation. Choose thresholds from your traffic and review process; there is no defensible universal alert threshold in this example.

## Can a small tenant cohort support a useful decision?

Sometimes the honest result is that the comparison remains inconclusive. A 20% threshold is an assignment rule, not a guarantee of balanced tenant sizes, workloads, or support outcomes. Inspect tenant counts and baseline workload by arm before interpreting the outcome. Report the amount of evidence alongside the estimate and its uncertainty, using an analysis method appropriate to tenant-level assignment.

Don't promote a trace anecdote into an experiment result.

It's a lead for investigation.

Expansion creates another wrinkle: increasing the threshold moves some tenants from control into treatment. Preserve exposure timestamps and rollout revisions so that the analysis can identify the period and assignment rule being compared. For a fixed comparison window, keep the allocation fixed. If the business needs continued expansion, define a staged analysis instead of pooling every revision into one result. This is the practical trade-off: faster exposure creates more complicated interpretation.

## Does this require a large telemetry pipeline?

Start with the evaluator, reliable exposure accounting, and an outcome definition the support team can inspect. Keep diagnostic detail proportionate to the question. Sample traces for investigation, budget event retention deliberately, and retain the aggregate evidence needed for the comparison. The benefit of extra detail must justify its collection and review burden.

Before deployment, check stable decisions for repeated tenant inputs, the 0 and 10,000 thresholds, explicit false overrides, emergency disable precedence, and separation between tenants with matching user IDs. Also check that changing only the revision leaves assignment unchanged, while the measurement records retain that revision. Exercise event retries and configuration fallback as part of the release check; a correct Boolean alone does not make the comparison trustworthy.

Expand when the cohort comparison supports the support outcome you defined, collection health is understood, and the remaining uncertainty fits the decision. Hold when noise still dominates. A dependable experiment ends with an interpretable decision, even when that decision is to wait.

## References

- Node.js crypto module, HMAC construction and hashing: https://nodejs.org/api/crypto.html
- Node.js Buffer integer reads: https://nodejs.org/api/buffer.html
- OpenTelemetry sampling concepts, including head and tail sampling: https://opentelemetry.io/docs/concepts/sampling/
