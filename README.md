# Client Onboarding Saga Orchestration System

**A stateful n8n orchestration control plane for coordinating multi-step client onboarding, durable step intents, external child-workflow evidence, lifecycle rollups, and scheduled recovery.**

<p align="left">
  <img src="https://img.shields.io/badge/n8n-workflow-FF6D5A?style=for-the-badge&logo=n8n&logoColor=white" alt="n8n" />
  <img src="https://img.shields.io/badge/Architecture-Saga%20Orchestration-315C9B?style=for-the-badge" alt="Saga orchestration" />
  <img src="https://img.shields.io/badge/State-Data%20Table-249B72?style=for-the-badge" alt="Data Table" />
  <img src="https://img.shields.io/badge/Reconciliation-UTC-6554C0?style=for-the-badge" alt="UTC reconciliation" />
</p>

---

## System at a glance

| Metric | Implementation |
|---|---|
| Workflow nodes | **54** |
| Connection groups | **49** |
| Entry points | Authenticated `POST` webhook + 30-minute UTC reconciliation sweep |
| Persistence | 7 n8n Data Tables |
| Coordinated domains | Offer, invoice, booking, document + parent-owned steps |
| Operational notification | Gmail reconciliation alert with send-state tracking |
| Identity & fingerprints | SHA-256 deterministic identifiers and canonical request snapshots |

## Workflow canvas

![Client Onboarding Saga Orchestration System — n8n workflow overview](workflow-overview.png)

## Architecture

### 1. Intake, claim and planning

```mermaid
flowchart LR
  A[POST /client-onboarding] --> B[Validate intake token]
  B --> C{Authorized?}
  C -- No --> D[401 JSON response]
  C -- Yes --> E[Normalize identity and payload]
  E --> F{Contract valid?}
  F -- No --> G[422 validation response]
  F -- Yes --> H[Read Onboardings]
  H --> I[Build deterministic claim]
  I --> J{Claim required?}
  J -- Yes --> K[Insert CLAIMED parent row]
  J -- No --> L[Read existing step rows]
  K --> L
  L --> M[Diff planned vs persisted steps]
  M --> N{Missing intents?}
  N -- Yes --> O[Insert only missing step intents]
  N -- No --> P[Read child evidence]
  O --> P
  P --> Q[Resolve saga decisions]
  Q --> R[Update terminal step rows]
  R --> S[Recompute parent rollup]
  S --> T[202 JSON response]
```

### 2. Child evidence and parent/step state

```mermaid
flowchart LR
  subgraph P[Parent saga plan]
    A[offer_out]:::intent
    B[first_invoice]:::intent
    C[kickoff_booking]:::intent
    D[signed_document]:::intent
    E[welcome_email]:::parent
    F[internal_checklist]:::parent
  end
  subgraph X[External child result stores]
    G[(Quote_Offers)]
    H[(Dunning_Invoices)]
    I[(Bookings)]
    J[(Intake_Documents)]
  end
  A -. evidence keyed by submission ID .-> G
  B -. evidence keyed by invoice key .-> H
  C -. evidence keyed by booking UID .-> I
  D -. evidence keyed by document key .-> J
  G --> K[Evidence classifier]
  H --> K
  I --> K
  J --> K
  K --> L{Proof is conclusive?}
  L -- Success --> M[TERMINAL_SUCCESS]
  L -- Review / side-effect conflict --> N[HUMAN_REQUIRED or TERMINAL_REVIEW]
  L -- Proven failure before send --> O[RETRYABLE_FAILURE]
  L -- Ambiguous / conflicting evidence --> R[UNKNOWN_CHILD_RESULT]
  M --> S[Parent rollup]
  N --> S
  O --> S
  R --> S
  classDef intent fill:#EAF2FF,stroke:#4778B8,color:#17365D;
  classDef parent fill:#EAF7F1,stroke:#39936B,color:#174D36;
```

**Execution boundary:** this export is the parent saga/control-plane workflow. It persists child-step intents and reconciles evidence from the companion `Quote_Offers`, `Dunning_Invoices`, `Bookings`, and `Intake_Documents` tables. It contains symbolic `EXTERNAL_*_WORKFLOW_ID` references, but no Execute Workflow node; companion workers or an external dispatcher must produce the corresponding child records.

### 3. Scheduled reconciliation and repair

```mermaid
flowchart LR
  A[Every 30 minutes] --> B[Load parent and step records]
  B --> C[Load offer / invoice / booking / document evidence]
  C --> D[Build UTC reconciliation decisions]
  D --> E{New alert intent?}
  E -- Yes --> F[Insert alert intent]
  F --> G[Send controlled Gmail alert]
  G --> H[Persist SENT_CONTROLLED]
  E -- No --> I{Step adoption or parent repair?}
  H --> I
  I -- Step evidence changed --> J[Update adopted step rows]
  J --> K[Rebuild parent rollups]
  I -- Parent projection drift --> K
  K --> L[Update parent state and summary]
  I -- No change --> M[No-op]
```

The reconciler re-reads persisted child evidence, adopts newly provable outcomes, repairs stale parent projections, and writes throttled alert intents. Alert identity is deterministic and scoped to the onboarding, smoke tag, step, alert bucket, and UTC day.

---

## Core engineering mechanisms

| Mechanism | Implementation detail |
|---|---|
| Stable parent identity | `SHA256(namespace + deal_id or client_external_id)`; `deal_id` takes precedence when supplied. |
| Canonical payload | Object keys are sorted before serialization and hashing. |
| Step identity | `SHA256(onboarding_id + step_name + step_version + child_version_id + request_snapshot_hash)` |
| Request immutability | Each step stores canonical `request_snapshot_bytes` and `request_snapshot_hash`. |
| Claim / replay handling | Existing parent and step rows are read by `onboarding_id + smoke_tag`; only missing step intents are emitted. Terminal and cancelled replay states are recognized. |
| Evidence matching | Child rows are matched by predicted child key and exact onboarding/smoke scope. |
| Fail-closed retry policy | Retry is considered legal only when all matching evidence proves failure occurred before send. Conflicting or ambiguous evidence resolves to `UNKNOWN_CHILD_RESULT`. |
| Side-effect policy | Each step carries an explicit policy such as `cannot_unsend_invoice` or `quarantine_or_supersede_not_delete`. |
| Parent projection | Required step states are aggregated into a durable parent state and `step_summary_json`; duplicate step identities force human review. |
| Alert throttling | SHA-256 `alert_key`, UTC-day buckets, persisted alert intents, and a post-send status update. |

### Onboarding step plan

| Step | Domain | Child identity / policy |
|---|---|---|
| `offer_out` | Quote / Offer | Deterministic submission ID · `cannot_unsend_offer` |
| `first_invoice` | Invoice Dunning | First-invoice job key · `cannot_unsend_invoice` |
| `kickoff_booking` | Booking Lifecycle | Booking UID derived from onboarding + slot · `change_or_human_if_reschedule` |
| `signed_document` | Document Intake | SHA-256 or attachment-derived document key · `quarantine_or_supersede_not_delete` |
| `welcome_email` | Parent-owned | Controlled welcome record · `cannot_unsend_welcome` |
| `internal_checklist` | Parent-owned | `onboarding-checklist-v1` · `checklist_reopen_close` |

### State model

| Scope | States used by the workflow |
|---|---|
| Parent | `CLAIMED`, `COMPLETE`, `PARTIAL_BLOCKED`, `HUMAN_REQUIRED`, `UNKNOWN_CHILD_RESULT`, `CANCELLED` |
| Step | `INTENT_WRITTEN`, `PRECONDITION_FAILED`, `KICKOFF_SLOT_MISSING`, `DOC_WAITING_UPLOAD`, `TERMINAL_SUCCESS`, `TERMINAL_REVIEW`, `TERMINAL_DEAD_LETTER`, `RETRYABLE_FAILURE`, `HUMAN_REQUIRED`, `UNKNOWN_CHILD_RESULT`, `SKIPPED_BLOCKED_BY_REGISTRY` |

A webhook `202 Accepted` means the orchestration request was accepted and processed by the parent workflow; the response's `ok` field is the completion signal. `ok: true` is emitted only when the required step decisions satisfy the workflow's completion rule.

## Reconciliation policy

The current thresholds are defined in `Build UTC Reconcile Alerts`:

| Condition | Threshold |
|---|---:|
| Parent claim remains `CLAIMED` | 15 minutes |
| Child intent remains `INTENT_WRITTEN` / `CALL_IN_FLIGHT` | 15 minutes |
| Parent is `UNKNOWN_CHILD_RESULT` | 5 minutes |
| Kickoff slot remains missing | 24 hours |
| Signed document remains pending upload | 24 hours |
| Parent is `HUMAN_REQUIRED` | 24 hours |
| Overall onboarding remains nonterminal | 72 hours |

Alerts are grouped into UTC-day buckets. The workflow first persists an `INTENT_WRITTEN` alert record, sends the email, then records the controlled send result. The Gmail node is configured for up to **2 attempts** with a **1-second** wait.

## Persistence model

| Data Table | Role |
|---|---|
| `Onboardings` | Parent claim, lifecycle state, required steps, rollup and progress timestamps |
| `Onboarding_Steps` | Deterministic step intents, snapshots, child state, proof and side-effect policy |
| `Quote_Offers` | Offer worker evidence keyed by submission ID |
| `Dunning_Invoices` | Invoice worker evidence keyed by invoice key / dedupe key |
| `Bookings` | Booking evidence keyed by `booking_uid` and slot timestamps |
| `Intake_Documents` | Document evidence keyed by `document_key` |
| `Onboarding_Reconcile_Alerts` | Alert intent, throttle key, send status and Gmail message metadata |

## Intake contract

**Required fields**

| Field | Rule |
|---|---|
| `deal_id` or `client_external_id` | Stable identity; bounded string, maximum 256 characters |
| `verified_email` or `email` | Valid email syntax |
| `service_code` | `ai_audit`, `automation_retainer`, `workflow_build`, or `ops_sprint` |
| `quantity` | Integer from 1 to 10,000 |
| `contract_or_offer_details` or `request_details` | Non-empty, maximum 5,000 characters |

**Optional booking fields:** `kickoff_slot_start`, `kickoff_slot_end`, and `kickoff_slot_tz`. A valid slot requires start before end and an explicit UTC offset or `Z` suffix. Without a valid slot, the booking step is recorded as `KICKOFF_SLOT_MISSING`.

**Document fields:** `filename` / `file_name`, `mime_type` / `mimeType`, `attachment_id` / `attachmentId` or a 64-character SHA-256 value, and `ocr_text` / `text` / `extracted_text`. Supported MIME types are PDF, PNG, JPEG, TIFF, HEIC, and plain text. Optional `ocr_confidence` and `scan_text_ratio` values must be numeric in the range `0..1`. No document payload creates `DOC_WAITING_UPLOAD`; partial or malformed document metadata creates a precondition state.

The invoice price-book mapping in this export is explicit: `ai_audit → automation_audit` (1), `automation_retainer → support_retainer` (1–6), and `workflow_build → workflow_build` (1–3). The `ops_sprint` service code is accepted by the intake allow-list but has no invoice mapping in the current workflow code.

## API and response contract

**Endpoint:** `POST /webhook/client-onboarding` (n8n production URL)

**Authentication:** send `x-onboarding-token: <token>` or `Authorization: Bearer <token>`. The token is read from the n8n variable `ONBOARDING_INTAKE_TOKEN`; missing server configuration fails closed.

| HTTP | Meaning |
|---:|---|
| `401` | Intake token is missing or invalid |
| `422` | Normalized onboarding payload failed validation |
| `202` | Parent orchestration completed its request-handling path; inspect `ok` and `state` for saga completion |

Response fields include `ok`, `onboarding_id`, `state`, `decisions`, `replay_noop`, and the controlled-inbox indicator.

## Configuration and deployment

1. Import `Client Onboarding Saga Orchestration System.json` into n8n. The exported workflow is inactive; configure and test it before activation.
2. Create the seven Data Tables named in the persistence model and replace every `REPLACE_WITH_TABLE_ID` reference with the matching table ID.
3. Set n8n variables: `ONBOARDING_INTAKE_TOKEN`, `ONBOARDING_SMOKE_TAG`, `ONBOARDING_ALLOW_TEST_OVERRIDES`, and the child version variables `ONBOARDING_CHILD_OFFER_VERSION`, `ONBOARDING_CHILD_INVOICE_VERSION`, `ONBOARDING_CHILD_BOOKING_VERSION`, `ONBOARDING_CHILD_DOCUMENT_VERSION` as required.
4. Replace the symbolic `EXTERNAL_OFFER_WORKFLOW_ID`, `EXTERNAL_INVOICE_WORKFLOW_ID`, `EXTERNAL_BOOKING_WORKFLOW_ID`, and `EXTERNAL_DOCUMENT_WORKFLOW_ID` references with the identifiers expected by the companion worker/dispatcher design.
5. Configure the Gmail credential and replace the `user@example.com` recipient placeholder in the reconciliation email node and any controlled-inbox response fields.
6. Ensure companion workflows write evidence into the expected child tables using the onboarding ID, smoke tag, and predicted child keys.
7. Test the intake and reconciliation paths with isolated test tags before enabling production traffic.

**Test override gate:** fixture overrides require all three controls: server variable `ONBOARDING_ALLOW_TEST_OVERRIDES=true`, request `test_mode: true`, and header `x-onboarding-test-mode: fixtures`. Test smoke tags must use the `TEST-FIX...` or `TEST-DRAFT...` pattern.

## Technology stack

`n8n` · `JavaScript Code nodes` · `n8n Data Tables` · `Webhook / HTTP semantics` · `SHA-256` · `Gmail` · `UTC scheduled reconciliation` · `Saga state management`

## Repository layout

```text
.
├── README.md
├── workflow-overview.png
└── Client Onboarding Saga Orchestration System.json
```

## Security notes

- Store the intake token and provider credentials in n8n variables / credentials; never commit secrets.
- Keep test overrides disabled outside isolated test environments.
- Restrict webhook exposure and Data Table access to trusted services.
- Avoid storing unnecessary personal or document content in public repositories or logs.
- Replace example recipients and symbolic worker IDs before production use.

---

**Built as an advanced n8n portfolio project demonstrating durable orchestration, deterministic identity, evidence-based state transitions, and scheduled saga reconciliation.**
