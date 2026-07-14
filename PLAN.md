# AgentCollect UX Bug Detection Plan

## Goal

Detect broken experiences in AgentCollect's PostHog session replays before a user reports them, while avoiding the mistake of treating unusual behavior as proof of a bug.

The central rule is:

> Unusual behavior tells us where to look. Expected behavior, matched successful sessions, and authoritative system state tell us whether something is broken.

The first version should cover three surfaces separately:

1. Debtor payment pages.
2. Debtor dispute pages.
3. The authenticated client dashboard (case management and reports).

Marketing sessions are excluded because their expected outcomes, users, and severity model are different.

## What counts as a bug

Rage clicks, dead clicks, repeated submissions, long pauses, abandonment, route loops, JavaScript exceptions, and slow or unsuccessful requests are **candidate signals**, not verdicts.

Each candidate follows this decision path:

```text
warning signal
-> infer attempted task
-> load expected outcome
-> compare observed outcome
-> check matched successful sessions
-> check backend/provider evidence
-> find recurrence or reproduce
-> classify and prioritize
```

Classification:

- **Warning:** suspicious behavior, but no demonstrated failure.
- **Anomaly:** different from comparable successful sessions, but possibly legitimate.
- **Probable bug:** expected and observed outcomes conflict, supported by recurrence or technical evidence.
- **Confirmed bug:** reproduced, or proven by an authoritative frontend/backend/provider mismatch.

Only probable and confirmed bugs should create alerts. If the expected outcome is unknown, the detector should create an **expected-behaviour question**, not a bug ticket.

## Expected-behaviour ground truth

Create a small **journey contract** for each important action. A contract records:

- User intent and preconditions.
- Action attempted.
- Valid and invalid next states.
- Expected UI response and timing.
- Authoritative backend or provider outcome.
- Legitimate variations such as role, payment method, device, integration, release, and feature flag.

Evidence priority:

1. Financial, compliance, and business rules.
2. Backend state machines and payment-provider outcomes.
3. Approved product specifications and acceptance tests.
4. Successful production sessions with equivalent conditions.
5. Product-owner confirmation for unresolved cases.

Successful sessions describe normal behavior, but do not define correctness by themselves; a common production path can still be wrong.

## Surface-specific contracts

### Debtor payment

Model the journey from a valid payment link through account loading, payment attempt creation, provider outcome, and matching UI/account state. Expected outcomes must cover success, decline, pending payment, additional authentication, cancellation, expired link, unavailable option, and an already-paid account.

Example candidate: a debtor clicks **Pay** repeatedly and leaves. This is not automatically a bug because the debtor may lack funds, cancel authentication, need approval, or decide to pay later. It becomes a probable bug if no payment attempt is created while matched successful sessions create one, or a confirmed bug if the provider reports success but the page still permits another payment.

Abandoned-payment recovery should consume an intent signal. UX detection separately asks whether the payment page behaved correctly.

### Debtor dispute

Model form validation, optional or required evidence upload, dispute creation, and confirmation/reference display. Expected outcomes must cover missing information, invalid or pending uploads, duplicate disputes, backend unavailability, and expired access.

Use state and outcome metadata rather than dispute text or document contents. A repeated Submit click is only a warning; a success message with no dispute record is a confirmed mismatch.

### Client dashboard

The dashboard is not one funnel, so define contracts for specific tasks: search, filtering, opening account details, reviewing conversations/disputes, changing an approved case state, importing, exporting, reporting, and role-restricted actions.

Match candidates by client configuration, role, permissions, data availability, integration, feature flags, release, browser, viewport, and attempted task. For example, an empty table is a bug only if the authoritative API returned authorized records that the UI did not render.

## Detection pipeline

### 1. Generate candidates

Extract privacy-safe features from replay/activity data rather than hardcoding known bugs or button selectors:

- Repeated interaction with the same semantic target.
- Interaction with no observable route, DOM/state, network, or semantic-event consequence.
- Repeated identical actions or short action loops.
- Abandonment after a clear high-intent action.
- JavaScript exception, unsuccessful request, or abnormal latency near an action.
- Unexpected journey transition.
- A sudden increase by release, browser, device, feature flag, provider, role, or tenant.

### 2. Identify intent and expected outcome

Map the session to a surface, task, and journey contract. Viewing a payment page is not the same as attempting payment; browsing a dispute form is not the same as submitting it.

### 3. Corroborate

Compare state sequence, requests, timing, UI transitions, terminal outcome, and retry behavior with successful sessions matched on variables that legitimately affect behavior. Join to sanitized backend/provider state through a privacy-safe correlation ID when available.

A finding grows stronger when matched successes consistently transition from state A to B while independent candidates remain in A or reach invalid state C, especially after the same release or within the same cohort.

### 4. Produce a triageable finding

Each result should contain:

- Surface and attempted task.
- Severity and confidence.
- Expected versus observed outcome.
- Signals that fired and supporting session count.
- Relevant cohort/release concentration.
- One-line, privacy-safe reason and an internal replay reference.

Severity combines business impact, confidence, recurrence, and blast radius. A high-confidence payment or dispute mismatch is more urgent than dashboard exploration with a single weak signal.

Good finding:

> Three mobile Safari payment attempts received `payment_succeeded`, but the payment form remained available. In 47 matched sessions, confirmation appeared within five seconds. The difference began after release Y.

Bad finding:

> Three users rage-clicked Pay and abandoned.

## Privacy and security

- Verify masking before analysis: mask all inputs and debtor-page text, redact URL/query identifiers, and exclude sensitive request/response bodies.
- Do not send raw payment/dispute replays or customer data to a third-party LLM.
- Prefer deterministic feature extraction and derived metadata inside approved infrastructure.
- Use opaque correlation IDs; do not copy dispute text, uploaded documents, names, invoices, or payment details into findings.
- Apply least-privilege replay access, audit access, and retain derived findings only as long as needed for triage.
- Stop recording third-party payment/authentication screens if they cannot be safely masked.

## Questions before implementation

| Question | Why it matters | Default if unanswered | What the answer changes |
|---|---|---|---|
| What replay/activity fields and semantic events are available? | Determines which consequences can be observed reliably. | Use page/activity events, sanitized element identity, DOM changes, exceptions, and request status/latency only. | Custom attempt/success/error events become stronger evidence than inferred UI changes. |
| What is the authoritative expected outcome for payment, dispute, and dashboard actions? | A warning cannot become a bug without knowing what should happen. | Draft contracts from backend states, provider outcomes, tests, and matched successes; route unresolved cases to product review. | Approved contracts allow deterministic mismatch checks and higher-confidence alerts. |
| Can replay sessions be joined to backend/provider state with a safe ID? | UI behavior alone can misclassify declines, pending states, or successful submissions. | Corroborate with client-visible events and recurrence; do not claim confirmation. | A safe join can prove frontend/backend mismatches and raise confidence. |
| Are release, feature flag, provider, role, integration, browser, and viewport available? | These variables explain legitimate differences and expose regressions. | Match on surface, task, browser/device, and time window; label confidence lower. | Rich cohort data improves baselines, root-cause hints, and blast-radius estimates. |
| What false-positive rate and alert volume can the team support? | A noisy detector will be ignored. | Real-time alerts only for high-confidence payment/dispute mismatches; daily review for lower-confidence clusters. | Sets thresholds, recurrence requirements, and delivery channel. |
| What masking and retention controls are already enforced? | Debtor payment/dispute replays can contain PII and financial data. | Block processing until maximum masking and access controls are verified. | Determines which features are safe to use and whether replay capture must change first. |

## Validation and rollout

1. Have product/engineering approve the first few journey contracts.
2. Sample historical sessions across the three surfaces and label warning/anomaly/probable/confirmed with reasons.
3. Run in shadow mode and measure precision on probable/confirmed findings; review misses from known incidents.
4. Tune matching variables and thresholds by surface rather than using one global rule.
5. Start with high-confidence payment/dispute alerts and a daily dashboard digest.
6. Feed reviewer decisions back into contracts, suppressions, and thresholds without hardcoding individual bugs.

The first success criterion is not "many sessions flagged." It is a small number of findings where an engineer can see the attempted task, expected outcome, contradictory evidence, affected cohort, and reason to act.
