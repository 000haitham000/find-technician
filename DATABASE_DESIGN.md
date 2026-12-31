# Met3rafsh Fanny — Database Design & Claude Implementation Specification

Version: 1.0 — 2026-11-13

## 1. Purpose and scope

Build the database and server-side data access for an Arabic-first mobile service marketplace named **متعرفش فني**. Two public account types exist: **customer** and **technician**. There are also multiple **admin** accounts, all with equal administrative permissions, managed inside the mobile application.

This document is a functional and logical database specification, not a claim that a particular backend is already installed. **First inspect the existing codebase and identify its framework, authentication, backend and deployment.** Prefer PostgreSQL for relational integrity; Supabase is a possible managed option, not a requirement. Do not replace an existing production stack without approval.

## 2. Confirmed requirements

- Login by phone number and password.
- Customer registration: name, written address, phone number.
- Technician registration: name, written address, phone number, national ID card image, experience description, personal photo. Technician may have multiple specialties.
- Categories initially: فلاتر, سباكة, كهرباء, تكييفات, تصليح أجهزة. Categories must be data-driven, not hardcoded.
- Customer submits service request with specialty/category, description and optional problem photos, using a written service address (no GPS requirement).
- Admin reviews each request, chooses technician and sends an assignment. Technician accepts or rejects. Rejected assignments may be reassigned by admin; retain assignment history.
- Admin reviews technician registration and ID before approval. Admin can suspend/reactivate technicians. Technician sets availability: available/unavailable.
- Technician reports service finished; customer confirms completion. Keep all historic requests and status changes.
- Customer may cancel requests; admin may cancel requests. Store cancellation actor, reason and time.
- Customer rates technician 1–5 stars with optional text. Rating history persists; technician aggregate changes over time.
- Customer complaints linked to customer, technician, request, service category/type and complaint text. Admin tracks complaint status.
- Phone calls and in-app messaging; chat starts **only after technician accepts** assignment.
- Push and in-app notifications.
- Admin sets request-specific preliminary price and may revise after inspection. Payment occurs **after customer confirms completion**.
- Payment methods: cash, bank cards, electronic wallets. Online refunds go through original payment provider and are administered by admin.
- No platform commission currently. Multiple admins with identical privileges.

## 3. Proposed implementation assumptions requiring confirmation (not user-approved)

A. A revised price requires customer acceptance before becoming final. Keep immutable revision history; reject/expire pending quotes without silently changing agreed amount.
B. If customer disputes completion or does not confirm, the request stays in a pending/disputed state; do not automatically complete or charge.
C. For online payments, provider-signed server webhook or verified provider query is authoritative; never trust client-side success alone. Refunds use original payment provider.
D. Ratings are allowed only for customer-confirmed completed orders, at most one active rating per customer/order, with optional edit history.
E. Admins may be provisioned by a trusted administrative process, not by public self-registration.
F. Service type may initially be the selected category plus free-text description; a separate service catalog is optional, because user did not specify fixed subservices.
G. Cash payment confirmation requires an explicit recorded receipt/collection event; exact collector and settlement process need business confirmation.
H. Cancellation after acceptance/completion and handling of paid orders require explicit business rules; never auto-refund without admin/provider confirmation.

These assumptions should be presented for approval before enabling consequential production flows; the schema should support them now.

## 4. Core data model

Use UUID primary keys, UTC timestamptz fields, foreign keys, check constraints, and explicit unique indexes. Use `created_at`, `updated_at` on mutable records, and immutable audit/event tables where relevant. Store money as integer minor units (e.g. EGP piastres) with ISO currency code, never floating-point. Normalize phone numbers to E.164 and keep display formatting in UI. Store images in private object storage, with DB records containing storage keys, not public links or image binaries.

### 4.1 Identity and profiles

**users**
- id UUID PK
- phone_e164 VARCHAR UNIQUE NOT NULL
- password_hash TEXT NOT NULL (only if not delegated to managed auth; use Argon2id or secure managed auth)
- role ENUM(customer, technician, admin) NOT NULL
- account_status ENUM(active, suspended, disabled) NOT NULL
- phone_verified_at TIMESTAMPTZ NULL (verification flow TBD)
- last_login_at TIMESTAMPTZ NULL
- created_at, updated_at TIMESTAMPTZ NOT NULL

**customer_profiles**
- user_id UUID PK FK users(id), name TEXT NOT NULL, address_text TEXT NOT NULL, created_at, updated_at

**technician_profiles**
- user_id UUID PK FK users(id)
- name TEXT NOT NULL, address_text TEXT NOT NULL, experience_text TEXT NOT NULL
- personal_photo_asset_id UUID FK media_assets(id) NULL
- national_id_asset_id UUID FK media_assets(id) NULL
- verification_status ENUM(pending, approved, rejected) NOT NULL DEFAULT pending
- verification_reviewed_by UUID FK users(id) NULL, verification_reviewed_at TIMESTAMPTZ NULL, verification_notes TEXT NULL
- availability ENUM(available, unavailable) NOT NULL DEFAULT unavailable
- rating_average NUMERIC(3,2) NULL, rating_count INTEGER NOT NULL DEFAULT 0 (cached, transactionally maintained or derived from ratings)
- created_at, updated_at
- Constraint: technician can be assigned only when approved, active and available at time of assignment; admins can override availability only if a future explicitly approved business rule permits it.

**admin_profiles**
- user_id UUID PK FK users(id), name TEXT NOT NULL, created_at, updated_at
- All admins share identical server-enforced permissions.

**categories**
- id UUID PK, name_ar TEXT UNIQUE NOT NULL, name_en TEXT NULL, is_active BOOLEAN NOT NULL DEFAULT true, display_order INTEGER, created_at, updated_at
- Seed five Arabic categories listed above.

**technician_categories**
- technician_id UUID FK technician_profiles(user_id)
- category_id UUID FK categories(id)
- PRIMARY KEY (technician_id, category_id)

**media_assets**
- id UUID PK, owner_user_id UUID FK users(id), storage_key TEXT UNIQUE NOT NULL, kind ENUM(profile_photo, national_id, problem_photo, chat_attachment), mime_type TEXT, byte_size BIGINT, created_at
- Access controls: ID images only accessible to their owner and authorized admins; not customers/other technicians. Use short-lived signed URLs, malware/type/size checks, retention policy and audit of sensitive access.
- Technician registration should not become approved unless required ID/photo assets exist and are validated.

### 4.2 Service requests and assignments

**service_requests**
- id UUID PK, customer_id UUID FK customer_profiles(user_id) NOT NULL
- category_id UUID FK categories(id) NOT NULL
- description TEXT NOT NULL, service_address_text TEXT NOT NULL
- status ENUM(pending_admin_review, awaiting_technician_response, awaiting_reassignment, accepted, in_progress, technician_reported_done, disputed_completion, completed, cancelled) NOT NULL
- current_assignment_id UUID NULL (FK to request_assignments after creation, enforce consistency in transaction)
- technician_reported_done_at TIMESTAMPTZ NULL, customer_confirmed_at TIMESTAMPTZ NULL
- cancelled_at TIMESTAMPTZ NULL, cancelled_by UUID FK users(id) NULL, cancellation_reason TEXT NULL
- created_at, updated_at
- Snapshot service address on request; do not rely on customer profile address remaining unchanged.

**request_photos**
- request_id UUID FK service_requests(id), asset_id UUID FK media_assets(id), PRIMARY KEY(request_id, asset_id)

**request_assignments**
- id UUID PK, request_id UUID FK service_requests(id), technician_id UUID FK technician_profiles(user_id), assigned_by_admin_id UUID FK admin_profiles(user_id)
- status ENUM(pending, accepted, rejected, withdrawn, expired) NOT NULL
- assigned_at TIMESTAMPTZ NOT NULL, responded_at TIMESTAMPTZ NULL, rejection_reason TEXT NULL
- UNIQUE partial index for one pending/accepted live assignment per request (define live conditions precisely in migration).
- Record each assignment attempt permanently; reassignment creates a new row.

**request_status_events**
- id UUID PK, request_id UUID FK service_requests(id), previous_status TEXT NULL, new_status TEXT NOT NULL, actor_user_id UUID FK users(id) NULL, reason TEXT NULL, created_at TIMESTAMPTZ NOT NULL
- Append-only; record state transitions atomically with status updates.

**completion_confirmations** (optional dedicated record for audit)
- id UUID PK, request_id UUID UNIQUE FK service_requests(id), reported_by_technician_id UUID FK users(id), reported_at TIMESTAMPTZ, customer_decision ENUM(pending, confirmed, disputed), decided_at TIMESTAMPTZ NULL, customer_note TEXT NULL

### 4.3 Pricing and payments

**price_quotes**
- id UUID PK, request_id UUID FK service_requests(id), revision_number INTEGER NOT NULL
- amount_minor BIGINT NOT NULL CHECK(amount_minor >= 0), currency CHAR(3) NOT NULL DEFAULT 'EGP'
- quote_stage ENUM(preliminary, post_inspection, other_revision) NOT NULL
- status ENUM(proposed, accepted, rejected, superseded) NOT NULL
- proposed_by_admin_id UUID FK admin_profiles(user_id), proposed_at TIMESTAMPTZ NOT NULL
- customer_responded_at TIMESTAMPTZ NULL, notes TEXT NULL
- UNIQUE(request_id, revision_number). Never overwrite historical quoted amounts. Limit to one active accepted quote per request through transactional business rules; revised quote acceptance supersedes previous accepted quote atomically.

**payments**
- id UUID PK, request_id UUID FK service_requests(id), quote_id UUID FK price_quotes(id)
- method ENUM(cash, card, wallet) NOT NULL
- amount_minor BIGINT NOT NULL CHECK(amount_minor > 0), currency CHAR(3) NOT NULL
- status ENUM(pending, processing, succeeded, failed, cancelled, partially_refunded, refunded) NOT NULL
- provider_name TEXT NULL, provider_payment_id TEXT NULL, idempotency_key TEXT UNIQUE NOT NULL
- created_at, paid_at TIMESTAMPTZ NULL, updated_at
- Payment creation allowed only after confirmed completion; verify accepted quote and amount on server. Provider identifiers unique per provider when present. Never store PAN/CVV or raw wallet secrets.

**payment_events**
- id UUID PK, payment_id UUID FK payments(id), provider_event_id TEXT NULL, event_type TEXT NOT NULL, payload_redacted JSONB NULL, created_at
- Provider event deduplication via unique(provider_name, provider_event_id) if provider_name is stored here; alternatively use composite with provider on payment.

**refunds**
- id UUID PK, payment_id UUID FK payments(id), requested_by_user_id UUID FK users(id), reviewed_by_admin_id UUID FK admin_profiles(user_id) NULL
- amount_minor BIGINT NOT NULL CHECK(amount_minor > 0), reason TEXT NOT NULL
- status ENUM(requested, approved, processing, succeeded, rejected, failed) NOT NULL
- provider_refund_id TEXT NULL, requested_at TIMESTAMPTZ, processed_at TIMESTAMPTZ NULL, updated_at
- Ensure cumulative successful/in-flight refunds cannot exceed captured paid amount. Cash refunds need separate future policy; provider refund flow applies to card/wallet payments only.

### 4.4 Chat and phone contact

**conversations**
- id UUID PK, request_id UUID UNIQUE FK service_requests(id), customer_id UUID FK users(id), technician_id UUID FK users(id), opened_at TIMESTAMPTZ, closed_at TIMESTAMPTZ NULL
- Create/open only after assignment accepted; participants derived and validated against accepted assignment. If technician is replaced, archive previous conversation and create a new one; therefore for full reassignment support prefer UNIQUE(request_id, assignment_id) and include assignment_id UUID FK request_assignments(id), rather than UNIQUE(request_id). Implement the latter model.

**messages**
- id UUID PK, conversation_id UUID FK conversations(id), sender_user_id UUID FK users(id), body TEXT NULL, attachment_asset_id UUID FK media_assets(id) NULL, sent_at TIMESTAMPTZ, read_at TIMESTAMPTZ NULL
- Require body or attachment. Only current conversation participants may read/send. Admin access for dispute review should be policy-controlled and audited; do not assume all admins can casually inspect chats.

**contact_events** (optional; no call recording)
- id UUID PK, request_id UUID FK service_requests(id), initiated_by_user_id UUID FK users(id), contact_type ENUM(phone), occurred_at TIMESTAMPTZ
- Store only if call button analytics/audit are needed. Do not claim the call actually connected without telephony integration.

### 4.5 Reviews and complaints

**ratings**
- id UUID PK, request_id UUID UNIQUE FK service_requests(id), customer_id UUID FK users(id), technician_id UUID FK users(id)
- stars SMALLINT NOT NULL CHECK(stars BETWEEN 1 AND 5), comment TEXT NULL, created_at, updated_at
- Server verifies rating customer owns request, technician matches completed accepted assignment, and request is completed. Recompute aggregates safely; consider `rating_history` if edits allowed.

**rating_history** (recommended if editable)
- id UUID PK, rating_id UUID FK ratings(id), old_stars SMALLINT, new_stars SMALLINT, old_comment TEXT NULL, new_comment TEXT NULL, changed_at TIMESTAMPTZ

**complaints**
- id UUID PK, request_id UUID FK service_requests(id), customer_id UUID FK users(id), technician_id UUID FK users(id), category_id UUID FK categories(id)
- service_type_snapshot TEXT NULL, complaint_text TEXT NOT NULL
- status ENUM(open, under_review, resolved, rejected, closed) NOT NULL DEFAULT open
- assigned_admin_id UUID FK admin_profiles(user_id) NULL, resolution_note TEXT NULL, created_at, updated_at, resolved_at TIMESTAMPTZ NULL
- Copy category/technician association from request and accepted assignment server-side, not client input. Define whether multiple complaints per request are allowed (schema allows them).

**complaint_status_events**
- id UUID PK, complaint_id UUID FK complaints(id), previous_status TEXT NULL, new_status TEXT NOT NULL, changed_by_admin_id UUID FK admin_profiles(user_id), note TEXT NULL, created_at

### 4.6 Notifications, devices, auditing

**device_tokens**
- id UUID PK, user_id UUID FK users(id), platform ENUM(android, ios, web), push_token TEXT UNIQUE NOT NULL, enabled BOOLEAN NOT NULL DEFAULT true, last_seen_at TIMESTAMPTZ, created_at

**notifications**
- id UUID PK, user_id UUID FK users(id), type TEXT NOT NULL, title TEXT NOT NULL, body TEXT NOT NULL, data JSONB NULL, read_at TIMESTAMPTZ NULL, created_at
- In-app notification persists; push delivery is a separate best-effort channel.

**notification_deliveries**
- id UUID PK, notification_id UUID FK notifications(id), channel ENUM(push), status ENUM(queued, sent, failed), attempts INTEGER DEFAULT 0, provider_message_id TEXT NULL, last_attempt_at TIMESTAMPTZ NULL

**admin_audit_logs**
- id UUID PK, admin_id UUID FK admin_profiles(user_id), action TEXT NOT NULL, entity_type TEXT NOT NULL, entity_id UUID NOT NULL, details_redacted JSONB NULL, created_at TIMESTAMPTZ NOT NULL
- Append-only records for approval, suspension, reassignment, pricing, complaint decisions and refunds.

## 5. State machines and server-side authorization

### 5.1 Request lifecycle

1. Customer creates request -> `pending_admin_review`.
2. Admin assigns approved, active, available, category-matched technician -> `awaiting_technician_response` and pending assignment.
3. Technician rejects -> assignment `rejected`, request `awaiting_reassignment`; admin may assign another technician.
4. Technician accepts -> assignment `accepted`, request `accepted`; open conversation; allow customer/technician calls and chat.
5. Technician begins work -> `in_progress` (if start-work control is implemented).
6. Technician reports completion -> `technician_reported_done`.
7. Customer confirms -> `completed`, store confirmation time; payment now allowed.
8. Customer disputes -> `disputed_completion`, admin investigates; no automatic payment.
9. Authorized customer or admin may cancel only according to configured phase-specific policy; record reason and actor. Do not erase prior assignment history.

Enforce transitions in one trusted server-side service/transaction, not in UI only. Use optimistic locking or row-level locking for concurrent accept/reassign/cancel events. Notify participants after successful commit (transactional outbox recommended).

### 5.2 Permission matrix

| Action | Customer | Technician | Admin |
|---|---|---|---|
| Edit own profile | Yes | Yes | Yes |
| Create service request | Yes | No | Administrative override TBD |
| Read request | Own only | Assigned only | All |
| Assign technician | No | No | Yes |
| Accept/reject assignment | No | Own only | No |
| Report work finished | No | Assigned accepted technician | No |
| Confirm/dispute completion | Request owner | No | Review disputes |
| Set technician availability | No | Self | Read; override TBD |
| Approve/suspend technician | No | No | Yes |
| Set/revise price | No | No | Yes |
| Accept/reject revised price | Request owner (proposed rule) | No | No |
| Pay for completed request | Request owner | No | Admin reconciliation only |
| Rate technician | Request owner | No | Moderate via policy TBD |
| File complaint | Request owner | No | Manage |
| Read chat | Participant only | Participant only | Restricted audited dispute access TBD |
| Process electronic refund | No | No | Yes |

All authorization must be enforced server-side; use database row-level security where available. Never trust client-supplied role, user ID, price, status or provider success.

## 6. Required indexes and integrity

- users(phone_e164) unique.
- technician_categories(category_id, technician_id).
- technician_profiles(verification_status, availability), with account status joined through users.
- service_requests(customer_id, created_at DESC), service_requests(status, created_at DESC), service_requests(category_id, status).
- request_assignments(request_id, assigned_at DESC), request_assignments(technician_id, status, assigned_at DESC).
- request_status_events(request_id, created_at DESC).
- price_quotes(request_id, revision_number DESC).
- payments(request_id, created_at DESC), unique provider transaction IDs and idempotency keys.
- refunds(payment_id, requested_at DESC).
- messages(conversation_id, sent_at DESC).
- ratings(technician_id), complaints(technician_id, created_at DESC), complaints(status, created_at DESC).
- notifications(user_id, read_at, created_at DESC).

Protect cross-table consistency with service-layer transactions and DB constraints/triggers where suitable. Ensure IDs in assignments, ratings, complaints and chats reference the correct request participants. Prefer soft suspension to deleting users; preserve historical references. Define privacy-compliant deletion/anonymization and retention separately.

## 7. Data security and operational requirements

- Phone/password: Argon2id hashing, rate limiting, brute-force protection, secure password reset, optional phone verification. Never store plaintext passwords.
- Role-based API authorization; privileged admin actions audited; bootstrap first admin securely.
- Private ID document storage with restricted access and retention rules; do not expose national ID to customers or technicians.
- Validate media type, file size and content. Signed URLs expire.
- Provider-specific tokenization for card/wallet payments; verify signed callbacks, handle retries, partial refunds, idempotency, and reconciliation.
- TLS, encrypted backups, environment-based secrets, migrations, monitoring and restore testing.
- Avoid personal data in notification payloads, logs and analytics.
- Pagination for requests, messages, complaints and histories.
- Preserve event history; no destructive cascade deletes for financially or legally significant records.

## 8. Implementation tasks for Claude

1. Inspect current repository and summarize frontend framework, backend, auth, database, file storage, notification provider and payment integration; list missing integrations.
2. Propose concrete stack compatible with existing app. If none exists, recommend PostgreSQL with a secure API layer; Supabase is optional. Ask for approval before introducing new infrastructure.
3. Produce an ER diagram and executable schema migrations, constraints, indexes, enum/check types, and seed data for five categories.
4. Implement secure phone/password authentication and customer/technician/admin profile workflows. Do not permit public admin signup.
5. Implement technician approval, availability, specialties, suspension, private photo/ID upload.
6. Implement transactional request creation, admin assignment/reassignment, technician accept/reject, completion handshake, cancellation and immutable status history.
7. Implement preliminary/revised pricing and customer acceptance workflow as a configurable proposed rule.
8. Implement chat authorized by accepted assignment, notifications (in-app and push), ratings and complaints.
9. Implement cash/card/wallet payment abstraction; select actual payment provider only after product owner confirms provider and merchant account. Use test mode first. Implement verified webhooks and admin-authorized original-method refunds.
10. Implement API/RLS policies, audit logs, idempotency, pagination and validation.
11. Write tests for authorization boundaries, invalid state transitions, concurrent assignments, repeated webhooks, refunds exceeding captured amount, rating eligibility, and private ID access.
12. Generate a developer README with setup, env vars, migrations, seed, tests, backup and deployment instructions.

**Important:** Do not invent a live payment provider, SMS provider, merchant credentials, cloud bucket or deployed backend. Use explicit adapters/placeholders until the owner selects them. Do not silently interpret proposed assumptions as confirmed business rules.

## 9. Remaining implementation choices (not blockers for schema)

- Actual mobile framework/backend and hosting.
- Country/phone default and currency (Egypt/EGP assumed for schema examples; confirm before production).
- SMS verification/password recovery provider.
- Card/wallet payment gateway and provider-specific refund behavior.
- Whether price revisions require customer approval (recommended), and how disputes are resolved.
- Cash collection confirmation and refunds; cancellation rules at each stage.
- Whether admin can override unavailable technicians and view private chats.
- Notification provider and storage provider.
- Data retention/privacy requirements and account deletion policy.

## 10. Acceptance criteria

A customer can register, create a request, attach optional images and track status; admin can approve a technician and assign a category-matched technician; technician can reject or accept; rejected assignment remains in history; accepted technician and customer can chat; technician reports done; customer confirms; admin can price/revise; customer pays by supported method after confirmation; customer can rate and complain; admin can process complaint and electronic refund; notifications and all request histories persist; unauthorized users cannot view private records or ID images. All of this must be covered by automated tests and documented API/database migrations.
