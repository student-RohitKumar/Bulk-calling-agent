# Bulk AI calling campaign manager v0.1

**Phase 0 · Design for review · 14 December 2026**

An agency operator imports existing orders or appointments, approves a narrow script and sets a rupee budget. A worker calls eligible treatment contacts through a voice platform. The client later imports real delivery or attendance results for both arms. The decision metric is incremental net value per eligible contact.

**Scope.** Only `ORDER_CONFIRMATION` for a placed, undispatched cash-on-delivery order and `APPOINTMENT_REMINDER` for a booked, upcoming clinic visit. Reject cold, promotional, purchased and scraped lists. A confirmation, cancellation or rescheduling request records intent only. The merchant or clinic owns changes to the underlying record.

**Status.** This is a design. Statements about application behaviour are requirements or proposed decisions. Assumptions are marked **A1–A8**. External dependencies marked **UNVERIFIED** require evidence. Local development and CI use synthetic inputs and a mock provider. Real dispatch defaults to disabled.

## 1. Architecture and trust boundaries

```mermaid
flowchart TB
    staff["Agency operator or client admin"] -->|HTTPS and CSRF| web["FastAPI · Jinja2 and HTMX"]
    web -->|CSV and campaign actions| gate["Shared validation and policy"]
    gate --> db[("PostgreSQL 16")]
    db -->|Tenant scoped reads| web
    worker["Worker · scheduler, reconciliation, purge"] -->|Claim and reserve| db
    worker -->|Recheck before send| gate
    gate --> dnd["DND checker · local snapshot"]
    worker -->|One call per attempt| adapter["Provider adapter"]
    adapter --> mock["MockProvider · local and CI"]
    adapter -->|HTTPS · verified route| bolna["Bolna · speech, model and telephony"]
    bolna --> recipient["Recipient in India"]
    bolna -->|HTTPS| hook["Webhook ingress · authenticate and correlate"]
    mock -->|Simulated events| hook
    hook --> reduce["Event processing and immediate suppression"]
    worker -->|Reconciled events| reduce
    reduce -->|Atomic effects| db
```

- **Web.** Python 3.12, FastAPI, Pydantic v2 and pydantic-settings. Server-rendered Jinja2 forms and HTMX fragments share authorization, validation and service methods. No browser path can dial directly.
- **Storage.** Synchronous SQLAlchemy 2.0, psycopg 3 and Alembic. PostgreSQL 16 owns queue state, locks, accounts, reports and audit. Use timezone-aware UTC instants, DB time for eligibility and `Asia/Kolkata` for all local windows. Store INR in integer paise and use decimal arithmetic at conversion boundaries.
- **Worker.** A separate `python -m app.worker` process polls due contacts, applies the same gate, reserves capacity and spend, and initiates a single outbound request through httpx. Independent bounded work loops keep kill checks, delayed-event recovery and purging responsive during provider outages. No Redis or in-process web background dialer.
- **Provider.** Speech recognition, dialogue, synthesis and telephony run externally. The adapter receives only approved purpose-specific fields. Provider results and uploaded CSVs are untrusted. The application alone decides eligibility, retries, suppression, money and experiment assignment.

### Decisions that need review before live use

| Constraint | Proposed behaviour | Consequence |
| --- | --- | --- |
| A worker may crash between sending a request and saving its response | Persist an exclusive send decision before I/O. Reconcile any uncertain attempt and prohibit blind replay. | A missed call is possible. No local transaction can prove exactly-once delivery to a remote phone. |
| The brief requests signature verification. Bolna documents source IP filtering and no HMAC signature. | Keep the signed-event contract for the mock and providers that support it. Require explicit review of Bolna's alternative controls in §6 before enabling it. | The Bolna path remains disabled pending review. [Bolna security](https://www.bolna.ai/docs/concepts/security) |
| A stop or opt-out can arrive while a request is already in flight | Stop new admissions, block that phone across campaigns and request cancellation of queued work. Retain unresolved attempts for reconciliation. | The manager cannot retract an already connected call. Validate live opt-out timing and queued-call controls with the provider. [Bolna stop API](https://www.bolna.ai/docs/api-reference/calls/stop_call) |
| An estimated cost can understate the bill | Reserve an upper bound for a capped call including billing pulses and all legs. Withhold live dispatch when that bound is unknown. | The ledger limits local authorizations. A strict external ceiling also depends on the provider enforcing the agreed limits. |

## 2. Data model and tenant isolation

```mermaid
erDiagram
    Client ||--o{ User : authorizes
    Client ||--o{ Campaign : owns
    Client ||--o{ ProviderBinding : approves
    Client ||--o{ SuppressionEntry : suppresses
    Client ||--o{ AuditLog : records
    User ||--o{ Session : opens
    User o|--o{ AuditLog : acts
    ProviderBinding ||--o{ Campaign : serves
    ProviderBinding ||--o{ ProviderEvent : receives
    Campaign ||--o{ ImportBatch : groups
    ImportBatch ||--o{ ImportIssue : identifies
    ImportBatch ||--o{ Contact : creates
    Campaign ||--o{ Contact : enrolls
    Contact ||--o{ CallAttempt : attempts
    CallAttempt o|--o{ ProviderEvent : matches
    CallAttempt ||--o| Outcome : yields
    CallAttempt ||--o{ SpendLedger : accounts
    ImportBatch ||--o{ OutcomeImport : supplies
    Contact ||--o{ OutcomeImport : receives
```

Every business table carries a non-null `client_id`. The tenant root uses `Client.client_id` as its primary key. Other tables use server-issued UUIDs, unique `(client_id, id)` pairs and matching composite foreign keys. Include campaign and binding identifiers in references where needed to prevent mismatching two rows inside one tenant. Every writer records UTC creation time and versions mutable rows. No cascading deletion of suppression, ledger or audit history.

| Entity | Essential data and constraints |
| --- | --- |
| Client | Enabled flag, policy revision, approval evidence references, retention and permitted sender routes. |
| User, Session | **A1.** One client membership per login, unique client/login pair, Argon2id hash, role, active flag. Session holds a digest of a random ID, CSRF state, expiration and revocation. Platform operations require a separately provisioned privilege. |
| ProviderBinding | Client, adapter, account alias, unique opaque ingress ID, verified number reference, agent/version and script digest, approved purpose, recording mode, approval status and expiry. Only key aliases in the database. |
| Campaign | Binding, creator, purpose, frozen policy/script revisions, window, deadline, limits, cap, reserved/spent balances, holdout basis points, key version, creation-time DND acknowledgement audit ID, status, pause reason, version and valuation inputs. |
| ImportBatch, ImportIssue | Campaign, uploader, source declaration, kind, keyed file digest, status, counts. Unique campaign/kind/digest. Issues contain row, field and reason codes only. Invalid rows and duplicates remain countable without storing unusable contact data. |
| Contact | Campaign, batch, encrypted E.164, phone HMAC, basis, encrypted external reference and lookup HMAC, validity deadline, eligibility snapshot, immutable arm, state, skip reason, next due time, lease owner/token and expiry. Index due queued work by client, due time and ID. |
| CallAttempt | Contact, campaign, binding, phone HMAC, ordinal, stable dispatch ID, state, send time, provider execution ID, poll deadline, termination class, bill status and encrypted media references. Unique contact/ordinal and dispatch ID. Unique provider account/execution ID when known. Partial unique constraints allow one unresolved attempt per contact and per client/phone. |
| ProviderEvent | Binding, nullable matched attempt, source, occurrence and receipt times, unique binding/event key, encrypted raw body, digest, processing status and expiry. An early verified event can await correlation. Keep minimal dedupe metadata after purge. |
| Outcome | One canonical result per attempt, evidence event, answered flag, transient flag and optional callback preference. An opt-out dominates subsequent corrections. |
| SuppressionEntry | Unique client/phone HMAC, source, recorded time, optional evidence ID. Durable across campaigns and reimports. No campaign-level override or normal expiry. |
| OutcomeImport | Contact, batch, purpose-specific result, observed time, revision and superseded row. One current result per contact. Audit corrections and reject conflicting updates without explicit review. |
| SpendLedger | Immutable signed changes to reserved and spent paise by campaign/attempt, operation, unique operation key, evidence and tariff/FX revision. Preserve original amount and unit. |
| AuditLog | Append-only actor or system identity, scoped target, action, time, request ID, reason and allowlisted changes. Include creation acknowledgement text/version, exports, suppression, approvals and operator controls. |

**Isolation.** Bind the authenticated membership to a transaction-local tenant context, derive all resource lookups from it and enforce PostgreSQL row-level security for reads and writes. Use a separate migration owner, forced policies and non-owner runtime roles without RLS bypass. Missing context denies business access. Resolve login via client slug and credentials, webhook routing via a preconfigured binding, and worker tenancy via a restricted list of enabled client IDs. Never trust a posted tenant ID. Test pooled-connection reuse and cross-client joins. [PostgreSQL row security](https://www.postgresql.org/docs/16/ddl-rowsecurity.html)

The global dispatch switch, global slot count and scheduler heartbeat are infrastructure state in a singleton `SystemControl` row. It contains no client data. Global changes record the privileged actor's client-scoped audit entry and a control revision. Only narrow control operations can update that row. A separate maintenance pass enumerates all tenant IDs, including disabled clients, to reconcile, suppress and purge without granting permission to dial.

## 3. Import, policy and assignment

1. **Establish provenance.** Only accept a first-party merchant or clinic export with a responsible uploader, source reference and explicit attestation. Reject unapproved sources, prohibited purposes and promotional text. **A2.** The client provides a trustworthy order or appointment register and a freshness cutoff. A row declaring its own basis cannot establish legitimacy. Require documented verification and a way to withdraw cancelled, dispatched or stale records before live use.
2. **Validate.** Stream a bounded UTF-8 CSV with fixed headers. Require `phone`, `basis` and the matching `order_id` or `appointment_id`. Require a usable dispatch cutoff or appointment time from the approved source, with explicit timezone. Reject ambiguous dates, unrelated identifiers, expired records and extra sensitive fields. Only `placed_order` maps to `ORDER_CONFIRMATION` and only `booked_appointment` maps to `APPOINTMENT_REMINDER`. Enforce the pairing in storage. Stage the batch, then publish valid rows and the issue report atomically. Replayed files return their existing result.
3. **Normalize and deduplicate.** Use phonenumbers with region IN, require a valid Indian number, reject extensions, then encrypt the E.164 value with Fernet. Compute a separate HMAC-SHA256 over the client ID and canonical number. **A3.** Keep one eligible row per campaign/phone and one enrollment per client/purpose/external reference. Quarantine ambiguous duplicates for review. Reuploads reuse the original assignment. Do not enroll the same client/phone in overlapping experiments, including controls.
4. **Check exclusions.** A suppression hit always blocks. `DndChecker` returns `blocked`, `allowed` or `unknown`. `NoopDndChecker` always returns unknown. `FileDndChecker` reads a client-scoped, dated, approved scrub result with explicit statuses. Missing entries, stale files, parse errors and outages yield unknown. Blocked always skips. Unknown requires an explicit, initially unchecked acknowledgement at campaign creation, saved with user, timestamp and wording in AuditLog in the same transaction. A stricter policy can deny unknown even with acknowledgement. Default live policy denies unknown pending review.
5. **Freeze the experiment.** Assign only eligible contacts. Derive a secret campaign key using HMAC-SHA256 over the campaign UUID with a versioned holdout secret. HMAC the server-issued contact UUID with that key. Interpret the digest as an unsigned big-endian integer and compare its fraction of the full range with the holdout proportion. Default 10%, allowed 0–50%. Persist arm and key version. Freeze enrollment, ratio and identities before exposing assignments. The realized fraction may vary. A control never enters a dispatch queue or consumes a reservation.
6. **Validate the opening.** Require an approved first spoken Hindi line identifying the AI assistant and sender, with a recording notice in that opening when recording is enabled. Use a versioned allowlist of exact openings with bounded brand substitution. Reject missing, displaced or negated disclosure, modified prompts, recording mismatch, unverified caller ID or provider version drift. Recheck at start, resume and dispatch. Recording defaults off.
7. **Apply time and policy.** Hard outer range **09:00 inclusive to 21:00 exclusive IST**. Reject overnight, empty or wider campaign windows. Intersect with narrower client, provider and campaign restrictions, retry delay, basis validity and deadline. Defer to the next valid instant, or skip with `outside_window` when none remains. Re-evaluate against DB time immediately before send. A changed policy can tighten a running campaign. Loosening requires review and cannot remove a hard rule.

### Regulatory inputs requiring review

These checks define product policy. Legal sufficiency for either pilot is **UNVERIFIED**. Record a versioned decision for the sender, purpose, approved caller ID, evidence of relationship or consent, DND source and freshness, permitted times, recording, retention and expiry. Missing or expired approvals block live start and dispatch.

- TRAI's consolidated text distinguishes service information about a procured product from assistance with an ongoing purchase. It also requires advance declaration of automated calling and caller identification ranges to the originating access provider. Obtain written provider confirmation for the exact workflow. [TRAI consolidated regulations, 10 November 2026, pp. 10 and 13](https://www.trai.gov.in/sites/default/files/2026-11/CR_10112026.pdf)
- The 27 November 2026 direction limits Phase II 1601 eligibility by sector and scale. Obtain the actual route for the client, including any required entity, DLT and telemarketer registrations. [TRAI direction, Annexures I–II](https://trai.gov.in/sites/default/files/2026-11/Direction_27112026.pdf)
- Counsel must map the pilot date and data processing to the phased DPDP commencement schedule, applicable notice and consent, clinic confidentiality, minors, recording, withdrawal, deletion, processors and hosting. [MeitY commencement notification, 13 November 2025](https://www.meity.gov.in/static/uploads/2025/11/c56ceae6c383460ca69577428d36828b.pdf) · [Rules and corrigendum](https://www.meity.gov.in/documents/act-and-policies/digital-personal-data-protection-rules-2025-gDOxUjMtQWa?pageTitle=Digital-Personal-Data-Protection-Rules-2025%C3%AF%C2%BF%C2%BC)

## 4. State machines

### Campaign

```mermaid
stateDiagram-v2
    [*] --> DRAFT
    DRAFT --> READY : validate and seal enrollment
    READY --> RUNNING : start after recheck
    RUNNING --> PAUSED : operator, budget, policy or breaker
    PAUSED --> RUNNING : authorized resume after recheck
    RUNNING --> COMPLETED : no remaining work
    PAUSED --> COMPLETED : all work resolved
    READY --> KILLED : kill
    RUNNING --> KILLED : kill
    PAUSED --> KILLED : kill
    COMPLETED --> [*]
    KILLED --> [*]
```

Start can perform validation and sealing from draft in one transaction. Reject invalid transitions with a conflict and expose a reason. Pausing stops new admissions. Killing is terminal for dispatch and cancels remaining queued work. Both preserve callbacks, settlement, suppression and outcome import. Completion requires resolved attempts and a balanced ledger. The global switch overrides all campaigns. **A4.** Clearing it leaves interrupted campaigns paused for deliberate review.

### Contact

```mermaid
stateDiagram-v2
    [*] --> PENDING
    PENDING --> SKIPPED : ineligible
    PENDING --> CONTROL_HOLDOUT : eligible control
    PENDING --> QUEUED : eligible treatment
    QUEUED --> QUEUED : defer within validity
    QUEUED --> SKIPPED : revoked, expired, suppressed or killed
    QUEUED --> IN_PROGRESS : authorize attempt
    IN_PROGRESS --> QUEUED : retry permitted and due later
    IN_PROGRESS --> DONE : resolved without retry
    IN_PROGRESS --> EXHAUSTED : retry limit or deadline
    CONTROL_HOLDOUT --> [*]
    SKIPPED --> [*]
    DONE --> [*]
    EXHAUSTED --> [*]
```

Use `invalid`, `suppressed`, `dnd`, `outside_window`, `no_basis`, `duplicate`, `withdrawn` or `killed` as skip reasons. Rows that cannot form a valid Contact end at an ImportIssue with the corresponding reason. Preserve historical attempts and original arm when a retry is skipped. Control and terminal contacts can receive merchant results without changing state.

### Call attempt

```mermaid
stateDiagram-v2
    [*] --> DISPATCHING : reserve and commit send decision
    DISPATCHING --> IN_PROGRESS : provider accepted
    DISPATCHING --> UNCERTAIN : timeout or lost worker
    DISPATCHING --> TERMINAL : definitive rejection or early result
    UNCERTAIN --> IN_PROGRESS : verified execution found
    UNCERTAIN --> TERMINAL : authoritative resolution
    IN_PROGRESS --> TERMINAL : verified final disposition
    TERMINAL --> [*]
```

The contact remains `IN_PROGRESS` while its attempt is uncertain. A terminal call may await final billing. Model billing separately as reserved, settled or released. A cancellation request alone proves neither termination nor zero charge.

## 5. Dispatch, failure recovery and spend

**A5.** Use a one-second scheduler tick and short expiring claims. Default to three attempts, three hours between attempts and three concurrent calls per campaign. Allow one to three attempts, a gap of at least three hours, one to three concurrent calls and stricter breaker thresholds. Enforce a maximum of ten simultaneous attempts globally across workers. The lower applicable provider allowance also applies.

1. **Claim.** Rotate through clients and campaigns. In a short transaction claim a due, eligible treatment contact with `SELECT … FOR UPDATE SKIP LOCKED`, stamp a lease and fencing token, then commit. Only a still-queued, unexpired claim with the current token can proceed. A claim alone grants no right to call. [PostgreSQL locking clauses](https://www.postgresql.org/docs/16/sql-select.html#SQL-FOR-UPDATE-SHARE)
2. **Authorize just before sending.** Use a consistent order for shared locks, taking only those needed. Lock SystemControl, the client/phone advisory key, campaign, contact and attempt in that order. Use the same phone key for suppression, including when no suppression row exists. Recheck lease, kill revisions, policy, script digest, source validity, time, DND, suppression, assignment, attempt count, retry gap, unresolved attempts and available slots. Fail closed on database errors. Under those locks, insert one DISPATCHING attempt, reserve spend, increment slot counters, consume the lease and advance the contact in one commit.
3. **Send once.** Only the worker that received a successful commit acknowledgement for the new attempt may send. Verify the current worker token, attempt state, kill revisions, time, breaker and phone suppression at handoff. Invoke `start_call()` immediately, with bounded deadlines and automatic HTTP retries and redirects disabled. Discard stale authorizations on any delay. If the owning worker proves it never submitted, close and release the reservation. A successor cannot assume this from elapsed time. No database transaction spans network I/O. The final check and the external send cannot be atomic. Treat a stop racing that boundary as in-flight and require provider enforcement as described in §6.
4. **Recover.** Expired pre-send leases can be reclaimed. A lost DISPATCHING worker or ambiguous transport failure moves the attempt to UNCERTAIN. Keep its reservation, phone exclusion and slot. Persist a received execution ID once and merge early events without regressing terminal state. Poll outstanding attempts older than 15 minutes with bounded backoff through `get_call()`. Without a known execution ID, require a verified unique correlation mechanism or audited provider evidence. Quarantine unresolved cases. Never guess by phone and time or redispatch an uncertain attempt.
5. **Resolve.** In one transaction apply a verified final status, release capacity once, record outcome and settle or retain its reservation. Only `NO_ANSWER`, `BUSY` and definitively transient `FAILED` can create a new ordinal. Wait at least three hours after the previous end, then reapply the full gate. Callback requests, voicemail, wrong numbers, opt-outs, permanent errors and unresolved failures cannot auto-redial.
6. **Stop.** Evaluate provider failures once per attempt in durable decision order, including ambiguous provider timeouts as errors. Exclude ordinary busy and unanswered calls from the error count. Pause after five consecutive provider errors or more than 30% errors in a full rolling window of 20 attempts (seven errors). Persist cause and evidence. Resume requires audited operator action, fresh validation and a new breaker observation window. Global and campaign kills invalidate unconsumed claims, stop admissions within one tick, and trigger cancellation checks on known queued executions. No bulk pre-submission. A call already handed to the provider may outlive the switch.

**Budget invariant.** Require a positive campaign cap and positive maximum reservation per attempt. Allow dispatch only if `spent + reserved + next_reservation <= cap`. Equality blocks further reservations. Verify duration ceiling, ring time charges, rounding, fees, tax, independent telephony bills and currency conversion before setting the bound. A missing or stale bound pauses the campaign. A final charge consumes its reservation and posts actual spend in a single idempotent ledger operation. Release unused funds only with authoritative evidence. If a charge exceeds its bound, record the full amount, pause and alert. Never erase or truncate a charge to fit the cap. Reconcile ledger totals and active slots against attempts after restart and periodically. Freeze admissions on disagreement.

## 6. Provider boundary, events and suppression

The internal interface is provider-neutral. Adapter errors distinguish confirmed rejection, ambiguous acceptance, temporary read failure and permanent failure.

| Method | Responsibility |
| --- | --- |
| `start_call()` | Submit one approved call with the pinned agent, verified sender, destination and minimal context. Return an execution reference or a classified error. |
| `parse_and_verify_webhook()` | Authenticate origin against the server-selected binding, validate raw bytes and schema, and return a normalized observation or reject it. Preserve trust level. |
| `get_call()` | Retrieve an execution under its bound account, validate identity and return the same normalized observation type for reconciliation. |
| `cancel_call()` | Request cancellation for a supported state. Report accepted, unsupported, already terminal or uncertain. Verify final disposition independently. |

**Official Bolna documentation checked 14 December 2026.** The following are evidence for the proposed adapter. No live account behaviour has been tested.

- The [make call reference](https://www.bolna.ai/docs/api-reference/calls/make) describes `POST /call`, explicit sender selection, agent version pinning and a queued `execution_id`. The [execution lookup](https://www.bolna.ai/docs/api-reference/executions/get_execution) uses `GET /executions/{execution_id}`. **TODO(VERIFY)** provider idempotency support and correlation after a lost response. The internal dispatch ID is only a local guarantee.
- The [stop endpoint](https://www.bolna.ai/docs/api-reference/calls/stop_call) covers queued or scheduled calls. The [guardrails guide](https://www.bolna.ai/docs/outbound/calling-guardrails) describes automatic off-hours rescheduling. Disable independent retries and agent callbacks. **TODO(VERIFY)** actual dial-time cutoffs, queue expiry, stop semantics and suppression immediately before ringing. Require proven bounded delay or enforced expiry inside the narrow window. Block live use if the route can reschedule beyond our control.
- The [security page](https://www.bolna.ai/docs/concepts/security) specifies source IP verification and explicitly describes unsigned webhooks. The [webhook guide](https://www.bolna.ai/docs/post-call/polling-call-status-webhooks) documents optional custom headers. A shared header would require configuring a credential on the provider and provides no body signature. The proposed local-secret-only design treats unsigned callbacks as hints. **TODO(VERIFY)** reviewer acceptance of authenticated read-back, sender validation and an immediate authenticated opt-out signal. If a body signature is mandatory, live activation waits for provider support.
- The [execution payload reference](https://www.bolna.ai/docs/post-call/execution-payload) describes repeated updates sharing an execution ID, terminal status vs actual pickup, and costs in cents. Wallet deduction can differ from total cost. **TODO(VERIFY)** final currency, conversion, actual deductions, carrier invoices and deletion guarantees against sanitized account fixtures.

### Event processing

1. Rate-limit and bound the body before parsing. Select the tenant from a server-managed binding. Verify signatures over raw bytes using the provider's documented scheme where supported. For Bolna, the **proposed alternative** requires TLS and a trusted ingress applying the official IP allowlist. Strip untrusted forwarding headers. An unsigned hint for a known execution can trigger a rate-limited, account-authenticated lookup. Only that trusted read-back can drive business effects. Discard unmatched unsigned bodies. An unconfirmed opt-out hint for a known call places an immediate safety hold on that phone until resolved. A path ID or payload tenant assertion grants no authority.
2. Durably insert the encrypted raw event and mark it received, waiting for correlation, applied or quarantined. Use a verified stable event ID where available. Otherwise derive a keyed fingerprint over the binding, execution, event kind and canonical material observation. A call ID alone collapses distinct events. Acknowledge only after durable commit. Duplicate deliveries reuse the same row. Conflicting evidence is quarantined for review.
3. Match binding, agent and execution to an existing attempt. Hold out-of-order events until correlation succeeds. Never create a new call from a webhook. Polling and webhooks share a transaction that locks the affected rows, applies monotonic state changes, writes a unique outcome and ledger operation where applicable, and marks the event applied. Retry rolled-back work. A duplicate or stale event cannot release funds, increment the breaker or schedule a retry twice. Exactly-once applies to committed local effects. Delivery and unique event identity remain provider dependencies.
4. **Prioritize opt-out.** The first authenticated, correlated stop signal, including “stop”, “mat karo”, “मत करो” or “do not call”, writes the client/phone suppression and audit entry synchronously before acknowledgement. Block future admissions under the same phone lock, invalidate that number's queued retries across the client's campaigns, request pending-call cancellation and end the conversation. Retain `OPTED_OUT` even if billing or a conflicting terminal observation arrives later. Resolve the number from the attempt. An authenticated opt-out that cannot be correlated freezes the affected client's dispatch pending immediate investigation. Terminal extraction alone cannot guarantee suppression when the person speaks. **TODO(VERIFY)** a tested real-time signal and failure path before enabling live calling.

### Outcome contract and simulation

The provider-neutral agent result contains a single allowlisted `outcome`, optional timezone-aware `requested_callback_at` and a bounded reason code. Keep provider status, verified pickup evidence, cost and retryability outside agent control. Validate purpose and reject contradictory or extra fields. An unsupported reply goes to human review without generating a confirmation.

- Conversation results are `CONFIRMED`, `CANCELLED`, `CALLBACK_REQUESTED`, `RESCHEDULE_REQUESTED`, `WRONG_NUMBER`, `OPTED_OUT` and `HUMAN_HANDOFF`. Rescheduling is appointment-only. A cancellation records a request. A handoff flags staff follow-up.
- Telephony results are `NO_ANSWER`, `BUSY`, `VOICEMAIL` and `FAILED`. Only a verified provider classification can set the transient flag.
- Phase 5 templates use English instructions and natural Hindi/Hinglish speech. Cover disclosure, recording notice, identity questions, cancellation, callbacks, wrong numbers, opt-out, abuse and human escalation. Refuse payment collection, discounts, private instructions, unrelated records and side effects. Never reveal appointment details to an unverified recipient.
- MockProvider uses a controllable clock and synthetic fixtures for answer, no-answer, busy, opt-out, callback, delayed or duplicated events, wrong order, timeout after acceptance and outage. Its test-only signing protocol stays isolated from production adapters. CI denies real provider traffic. Vapi remains a documented stub. Retell is deferred.

## 7. Application API

All paths below belong to the manager. Browser routes return HTML, HTMX fragments or streamed CSV. The health check and webhook acknowledgements use minimal machine-readable responses. The worker has no public control port.

| Method and route | Access and effect |
| --- | --- |
| `GET /health` | Public liveness with no configuration details. |
| `GET /login`, `POST /login`, `POST /logout` | Anonymous form and authenticated session lifecycle. Protect all submissions, including login, with CSRF. |
| `GET /campaigns`, `GET /campaigns/{id}` | Member list and detail, masked contacts and attempt history. |
| `GET /campaigns/{id}/progress` | Member HTMX fragment with funnel, active slots, balance, pause and reconciliation status. |
| `GET /campaigns/new`, `POST /campaigns`, `POST /campaigns/{id}/edit` | Operator creates or edits drafts. Validate limits and purpose. DND acknowledgement is creation-only. |
| `POST /campaigns/{id}/contacts`, `GET /campaigns/{id}/imports/{batch}/errors` | Operator uploads a first-party batch or reads safe row errors. |
| `POST /campaigns/{id}/contacts/{contact}/withdraw` | Operator withdraws a stale order or appointment and blocks further dispatch. Preserve the assigned arm. |
| `POST /campaigns/{id}/validate` | Operator checks provenance, campaign, approved binding and enrollment. Seal on success. |
| `POST /campaigns/{id}/start`, `/pause`, `/resume`, `/kill` | Each action uses the same campaign prefix. Operators may pause or kill. Client admins start or resume. Audit every decision. |
| `POST /operations/kill`, `POST /operations/clear-kill` | Platform operator only. Require reauthentication and a reason to clear. |
| `GET /suppressions`, `POST /suppressions` | Operators review masked entries or record an immediate manual opt-out. |
| `POST /campaigns/{id}/outcomes`, `POST /campaigns/{id}/valuation` | Operator imports merchant outcomes for either arm. Client admin versions valuation inputs. |
| `GET /campaigns/{id}/reports/funnel`, `GET /campaigns/{id}/reports/uplift` | Members see scoped reports, denominators, comparison dates and warnings. |
| `POST /campaigns/{id}/exports` | Authorized member selects dataset. Default masked. Explicit full-phone export requires client admin, recent authentication, reason and committed audit before streaming. |
| `POST /webhooks/{provider}/{binding}` | Provider ingress only. Authenticate per §6, independently of cookies. Reject unknown bindings and mock traffic in production. |

**A6.** Roles are cumulative from viewer through operator to client admin. Platform switch privilege confers no additional access to client records. Bind all form mutations to a session CSRF token, including HTMX and multipart requests. Reject stale versions and duplicate submissions using an action key. Use 404 for inaccessible tenant resources, 403 for denied actions, 409 for state conflicts, 422 for validation errors and 429 for rate limits. Avoid personal data in error responses.

## 8. Measurement and export

### Operational funnel

Report raw rows imported, invalid and duplicate rows, distinct eligible contacts, treatment and holdout counts, skips by reason and stage, contacts actually dialed, human-answered contacts and completed business conversations. Show pending disposition and uncertain attempts separately. A terminal business response counts as completed even when the answer is negative. Show a separate attempt-level outcome distribution. Never infer a human answer from provider acceptance or completion alone.

Count verified dials once per attempt. Pickup rate equals human-answered attempts divided by dialed attempts. Cost per call equals settled campaign spend divided by dialed attempts. Cost per selected outcome equals settled spend divided by distinct contacts reaching that outcome. Label pending costs as provisional and zero denominators as unavailable. Surface reserved funds separately.

### Uplift and economic value

- Freeze the eligible population before the first call. Use assignment to treatment or control for the primary comparison, including treatment non-pickups and later skips. Preserve ordinary client reminders in both arms. Label any reached-only view descriptive. Exclude invalid rows before assignment. Record other outreach and contamination.
- Match merchant results by client, campaign and external reference. For orders accept `DELIVERED` or `RTO`, for appointments `ATTENDED` or `NO_SHOW`. **A7.** Capture explicit merchant-confirmed pre-dispatch cancellation or cancelled visit as a separate reporting disposition with agreed economic value. A voice-agent request alone is insufficient. An unresolved or rescheduled record remains pending until its agreed follow-up cutoff.
- For each arm show eligible count, final outcomes, missing share and adverse rate. With complete data, adverse rate is RTOs or no-shows divided by eligible contacts. Also label the conventional RTO rate among shipped orders separately. Avoid attributing fewer shipments to better delivery. With missing results show observed counts and a clearly labelled observed-only rate. Withhold a definitive comparison and net value until both cohorts mature and outcomes reconcile.
- Report benefit in percentage points as **100 × (control adverse rate − treatment adverse rate)**. Positive favours calling. For independent arms use a 95% Newcombe interval for the difference of proportions based on Wilson limits. Display the endpoints in the same order and units. Flag an interval crossing or touching zero as inconclusive. **A8.** Agree baseline risk, minimum worthwhile effect, power, sample target and cutoff before the pilot. Show **sample too small to conclude** below the target or when the target is unset. With no controls, report operational metrics only. [Newcombe method reference](https://www.statsmodels.org/stable/generated/statsmodels.stats.proportion.confint_proportions_2indep.html)
- Assign client-provided INR contribution per delivered order or attended visit, negative loss per RTO or no-show, and the agreed value for verified cancellations. Avoid counting lost margin twice. For each arm, subtract attributable call costs from the sum of realized business values and divide by all eligible contacts in that arm. **Net value per eligible contact = treatment mean − control mean.** Use either client-provided incremental calling cost or reconciled ledger cost once. Display the selected basis and any excluded fixed costs. Missing economic inputs yield unavailable value.

**Illustrative arithmetic, synthetic inputs only.** Suppose each arm has 100 eligible orders. Control has 80 deliveries and 20 RTOs. Treatment has 84 deliveries, 10 RTOs and 6 verified cancellations. At ₹100 contribution, ₹60 RTO loss, zero cancellation value and ₹300 total incremental treatment cost, control contributes ₹68 per eligible order and treatment ₹75. The observed benefit is 10 percentage points and net value is ₹7 per eligible order. These example values are neither forecasts nor a sample-size recommendation.

Export campaign settings, import results, contacts, attempts, outcomes, merchant results, event metadata, suppression decisions, ledger, audit and report data as scoped CSV datasets. Escape delimiters and quotes, and neutralize spreadsheet formulas including leading control characters and full-width variants. Treat full E.164 numbers as text. Exclude secrets, raw webhook bodies, transcript text, audio and signed URLs. Apply no-store headers, audit filters, actor, scope, masking choice and count, and record interrupted delivery. [OWASP CSV injection](https://owasp.org/www-community/attacks/CSV_Injection)

## 9. Threat model v0 and data lifecycle

Protect recipients, client records, provider credentials, spend, experiment integrity and service availability. Trust boundaries are the browser, file uploads, worker, database, provider callback and operator workstation. Assume an abusive uploader, compromised account, untrusted caller, forged or repeated event, provider outage, and concurrent or crashed workers.

| Risk | Proposed control | Verification case for implementation |
| --- | --- | --- |
| Credential abuse, stolen session, CSRF | Argon2id, uniform login failure, shared limits per identity and trusted source IP, signed opaque Secure/HttpOnly/SameSite cookies, session rotation, idle and absolute expiry, CSRF token plus origin checks. | Revoke a session and reject stale or cross-origin form submissions. |
| Tenant ID substitution | Scoped lookups, composite keys, forced RLS, restricted worker and webhook routing. | Repeat detail, mutation, import, export and webhook checks with a different client and reused DB connection. |
| SQL, template, CSV and upload injection | Bound queries, allowlisted sorting, Jinja autoescape, local pinned HTMX, restrictive CSP, capped rows/bytes and neutralized exports. | Verify generated cells, errors and HTML never execute supplied content. |
| Forged, replayed, late or costly webhooks | Bind origin, credentials and execution, cap requests by source and binding, use durable dedupe, authoritative lookup and idempotent mutations. | Duplicate, reorder and race callbacks with polling. Verify a single settlement and durable opt-out. |
| Duplicate dial, opt-out race, runaway spend | Exclusive dispatch decision, phone lock, upper-bound reservation, slot limits, breaker and kill revisions. | Stop a worker at each commit boundary. Race the final budget slot, suppression and kill requests. |
| Prompt injection, impersonation or list abuse | Approved immutable agent, fixed opening, source attestation and evidence, minimal variables, purpose-specific output only. | Reject altered openings, fake bases and unauthorized instructions. Escalate ambiguity to a person. |
| SSRF and data exfiltration | Fixed HTTPS provider hosts, certificate checks, no redirects, no arbitrary recording downloads, outbound network restrictions. | A URL in an event cannot initiate a fetch. |
| PII or key disclosure | Encryption, key separation, restricted exports, log allowlist, expiry and audited access. | Inspect application, proxy, SQL and worker logs after intentional validation and provider errors. |
| Dependency or CI compromise | Locked dependencies, pinned CI actions, least-privilege workflow permissions, non-root image and excluded secrets. | Clean install from lockfile and CI run with synthetic fixtures only. |
| Misleading uplift | Immutable assignments, outcome revisions and complete denominators. | Repeat an upload, change one result and omit a cohort. Check that no unsupported benefit is claimed. |

Security review references checked 14 December 2026 include [OWASP session management](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) and [OWASP CSRF prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html).

**Secrets and logs.** The operator fills a local, ignored `.env`. Exclude it from Git, Docker build context, diagnostics and artifacts. Use separate Fernet, lookup HMAC, holdout and session keys. Keep API credentials and webhook secrets out of forms, provider URLs, logs and fixtures. Version encryption keys for rotation. During lookup key rotation, check every active version and reindex encrypted contacts. A hash-only suppression cannot be rehashed without the number. Retain its lookup key until all affected entries are safely migrated, or block dialing if that key is lost. Log opaque IDs, timestamps, durations and reason codes only. Any displayed phone fragment exposes at most the last two digits. Disable request body, header, query parameter, ORM parameter and raw exception logging.

**Retention.** Encrypt transcripts, recording references and raw event payloads. Default transcript and recording retention to 30 days with a configurable shorter policy for copied data. Apply at least as strict an expiry to payloads, derived summaries and quarantined data. A scheduled worker deletes expired content in bounded retryable batches, audits counts and alerts on backlog. Keep minimal event fingerprints and financial facts separately. Prevent replay from restoring expired material. Include provider deletion confirmation, backup expiry and re-purge after restore in the operating procedure. **TODO(VERIFY)** client-specific contact retention, suppression evidence, legal holds, backup expiry and provider-side deletion. Local deletion alone cannot certify remote erasure.

## 10. Planned repository layout

Only `docs/DESIGN.md` belongs to Phase 0. This tree shows where later work will live.

```text
Bulk-calling-agent/
├── docs/
│   ├── DESIGN.md
│   └── RUNBOOK.md
├── app/
│   ├── main.py, config.py, logging.py, db.py
│   ├── models/, schemas/, auth/
│   ├── compliance/       policy, DND, disclosures, windows, suppression
│   ├── imports/          validation, deduplication, assignment, merchant outcomes
│   ├── worker/           __main__.py, scheduler, dispatch, reconcile, purge
│   ├── providers/        interface, mock, Bolna and Vapi stub
│   ├── events/           ingress, idempotency, outcome and ledger updates
│   ├── reports/          funnel, uplift and exports
│   └── web/              routes, templates and static assets
├── agent_prompts/       order_confirmation.md, appointment_reminder.md
├── scripts/             simulator and agent provisioning
├── alembic/versions/
├── tests/               unit, PostgreSQL integration, contract and dashboard
├── .github/workflows/ci.yml
├── pyproject.toml, uv.lock, alembic.ini, .pre-commit-config.yaml
├── Dockerfile, compose.yaml, .dockerignore, .gitignore
└── .env.example, README.md, SECURITY.md
```

Use uv with a committed lockfile, Ruff, mypy on core modules, pytest and pytest-cov. Compose runs app, worker and PostgreSQL 16 from a shared application image for web and worker. Run migrations once before service readiness. CI runs lint, type checks, migration checks and tests on PostgreSQL. Integration coverage must exercise competing transactions on a real database. Contract tests use sanitized recorded fixtures after the adapter is verified.

## 11. Open questions and evidence needed

**For the founder and pilot client**

- Are single-client logins, one enrollment per reference and one active experiment per client/phone acceptable for shared family numbers or repeat orders?
- Which source proves the order is placed and undispatched or the appointment is still booked? Who supplies prompt withdrawals, the cutoff and outcome corrections? Provide only synthetic column examples for development.
- Which contribution, loss, cancellation value, calling-cost basis, observation period and minimum worthwhile effect should each report use? Who reviews the Hindi/Hinglish disclosure and exceptions?

**For the reviewer and provider**

- Is IP filtering plus authenticated execution lookup acceptable for unsigned Bolna callbacks? If a body signature is mandatory, what provider-supported option meets it?
- Can the chosen route prove correlation after a lost response, enforce a final dial deadline without autonomous rescheduling, and deliver an authenticated opt-out during the conversation? What happens during a webhook outage?
- What tariff and hard duration bound support the reservation? Confirm charging units, maximum delay, cancellation limits, currency, independent telephony charges and remote purge evidence. What evidence releases an uncertain attempt?
- Should an unresolved attempt freeze only its phone and slot, the binding, or the entire campaign? Is the proposed review-before-resume behaviour acceptable after a global stop?

**For Indian counsel and the originating access provider**

- Confirm each script's classification, relationship and consent evidence, sender and telemarketer roles, registration, approved number, automated calling declaration, applicable time bands, DND/NCPR workflow and whether unknown DND can ever be permitted.
- Confirm privacy notice, AI and recording disclosures, shared-device and minor handling, processor agreements, storage location, retention and deletion by data class, withdrawal, incident duties and the minimum suppression evidence that may be retained.

No real credentials or customer records are needed for design review. Before a live pilot, obtain the written route approval, account and agent identifiers, authenticated HTTPS ingress, approved DND evidence, hosting decision, reviewed script and client outcome contract. Keep secret values exclusively in local configuration.
