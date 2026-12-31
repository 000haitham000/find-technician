# DB design v2 — proposal (2026-12-30)

Status: **proposal for review**, not agreed. Written fresh from `CONTEXT.md` (V1 + later requirements); the original `DATABASE_DESIGN.md` is not the basis.

## 1. Conventions
- PostgreSQL 16, Flyway migrations, Spring Boot / JPA.
- **IDs:** `uuid` primary keys (UUIDv7 generated in the app, time-ordered so they index well). Safe to expose in the API (no guessable `/requests/124`). Requests also get a short human code for support calls (`MF-000123`).
- **Money:** `bigint` in **piasters** (1 EGP = 100), never floats. `currency char(3) default 'EGP'` only where money moves (payments, ledger, payouts).
- **Time:** `timestamptz` stored in UTC; app shows Africa/Cairo.
- **Statuses:** `text` + `CHECK` constraint (easier to extend than Postgres enums).
- Every table: `created_at`; mutable tables also `updated_at`; contended rows (requests, payments, payouts) have `version` for optimistic locking.
- **Localized names:** `name_ar`, `name_en` columns (Arabic-first, English second).
- Append-only history tables are never updated or deleted.

## 2. Module overview
| Module | Tables (V1) | Prepared for later |
|---|---|---|
| Identity | `users`, `user_roles`, `otp_challenges`, `refresh_tokens`, `devices` | multi-role accounts (already in `user_roles`) |
| Profiles | `customer_profiles`, `technician_profiles`, `technician_documents`, `technician_specialties`, `technician_skills`, `technician_service_areas` | GPS location, availability calendar |
| Geography | `governorates`, `areas`, `addresses` | multi-city (just activate rows) |
| Catalog | `service_categories`, `services`, `service_category_links` | fixed-price catalog, bundles |
| Media | `media`, `request_media` | — |
| Requests | `service_requests`, `request_assignments`, `request_status_events`, `appointments` | broadcast / auto-matching, live tracking |
| Pricing | `request_quotes`, `request_quote_items`, `request_charges` | promotions / discounts (new charge type) |
| Money | `payments`, `payment_webhook_events`, `refunds`, `commission_rules`, `ledger_accounts`, `ledger_transactions`, `ledger_entries`, `payouts`, `technician_payout_methods` | customer wallet (new account type), more gateways (new `gateway:*` accounts) |
| Support | `complaints`, `complaint_updates` | warranty claims (complaint type + `warranty_until`) |
| Chat | `conversations`, `conversation_participants`, `messages` | — |
| Ratings | `ratings` | two-way ratings (`rater_role`), `rating_revisions` |
| Notifications | `notifications`, `notification_deliveries` | recurring reminders |
| Admin / system | `audit_log`, `app_settings`, `outbox_events` | analytics |

## 3. Tables

### 3.1 Identity
**users** — one row per person.
`id, phone (E.164, unique), phone_verified_at, password_hash null (null = OTP-only), full_name, email null, avatar_media_id null, locale ('ar'|'en'), status (active|suspended|deleted), deletion_requested_at null, deleted_at null, created_at, updated_at`
- Account deletion: set `status=deleted`, anonymize PII (name, phone → placeholder), keep financial/request rows for legal/accounting.

**user_roles** — `user_id, role (customer|technician|admin), granted_at`, PK `(user_id, role)`.
- V1: app allows one role per phone. Later multi-role just means allowing more rows.

**otp_challenges** — `id, phone, purpose (signup|login|reset_password|change_phone), channel (sms|whatsapp), code_hash, expires_at, attempts, consumed_at, created_at`. Rate limiting by phone + IP.

**refresh_tokens** — `id, user_id, device_id, token_hash, expires_at, revoked_at, created_at`.

**devices** — `id, user_id, platform (android|ios|web), push_token (FCM), app_version, last_seen_at`.

### 3.2 Profiles
**customer_profiles** — `user_id PK, default_address_id null`. (Thin now; room to grow.)

**technician_profiles** — `user_id PK, bio, years_experience, verification_status (pending|approved|rejected|suspended), verified_by, verified_at, is_available bool, rating_avg numeric(3,2), rating_count, completed_jobs_count`.
- Rating/count fields are cached aggregates updated in the same transaction as the rating — used for admin dispatch sorting and later auto-matching.

**technician_documents** — `id, technician_id, type (national_id_front|national_id_back|certificate|criminal_record|other), media_id (private), status (pending|approved|rejected), reviewed_by, reviewed_at, rejection_reason`.

**technician_specialties** — `technician_id, category_id`, PK both. Professions, e.g. Plumber, Electrician (any number).
**technician_skills** — `technician_id, service_id`, PK both. Individual services (any number), **independent of specialties**, e.g. a Plumber + Electrician who also installs washing machines and stovetops.
- Dispatch match (agreed): a technician fits a request if they have the request's **service as a skill**, or a **specialty that the service belongs to**.

**technician_service_areas** — `technician_id, area_id` PK both.

### 3.3 Geography
**governorates** — `id, name_ar, name_en, is_active, sort_order`.
**areas** — `id, governorate_id, name_ar, name_en, is_active, sort_order`. Pilot = activate one governorate.
**addresses** — `id, user_id, label, area_id, street, building, floor, apartment, landmark, lat null, lng null, is_default, deleted_at`.

### 3.4 Catalog
**service_categories** — `id, parent_id null, code (unique), name_ar, name_en, icon_media_id, sort_order, is_active`. Two levels (e.g. Plumbing → Water heaters) if needed.

**services** — `id, code, name_ar, name_en, description_ar, description_en, pricing_model (fixed|quote), fixed_price null, visit_fee null, warranty_days, estimated_minutes, is_active`.
- `CHECK`: fixed → `fixed_price` set; quote → `visit_fee` set.
- Requesting by profession (agreed): each category has a general "<profession> inspection" service (quote model: visit fee + quote), so every request still points to one service.
- **service_category_links** — `service_id, category_id`, PK both. A service can belong to **several categories or none** (a skill unrelated to any profession is still searchable by name).
- `warranty_days` per service supports the warranty selling point.
- Prices here are the current list price; each request **snapshots** the price it was created with, so editing a price never rewrites history.

### 3.5 Media
**media** — `id, uploaded_by, provider ('cloudinary'), public_id, resource_type, visibility (public|private), mime_type, bytes, width, height, created_at, deleted_at`. Private (IDs, documents) are served only through short-lived signed URLs.
**request_media** — `request_id, media_id, stage (problem|before|after|quote)`.

### 3.6 Requests (the core)
**service_requests**
```
id, code (unique, human readable)
customer_id, service_id, technician_id null   -- set when an assignment is accepted
pricing_model, fixed_price_snapshot, visit_fee_snapshot, warranty_days_snapshot
address_id, area_id, address_text, lat, lng   -- address snapshot
description
preferred_start, preferred_end                -- customer's preferred window
status
cancelled_by null, cancel_reason_code null, cancel_note null
work_done_at null          -- technician marked done
auto_confirm_at null       -- work_done_at + X hours (from app_settings)
completed_at null          -- customer confirmed or auto-confirmed
warranty_until null        -- completed_at + warranty_days_snapshot
created_at, updated_at, version
```
- `technician_id` points to a **user**, not to an assignment, so there is no circular reference. It replaces the old `current_assignment_id`.

**Request status machine (V1)**
```
submitted ──(admin offers)──► offered ──(tech accepts)──► scheduled ──► in_progress
   ▲                            │ declined / expired           │
   └────────────────────────────┘                              ▼
                                       quote model:   quoted ──(customer accepts)──► in_progress
                                                        └─(customer rejects)──► work_done (visit fee only)
in_progress ──► work_done ──(customer confirms | auto_confirm_at passes)──► completed
work_done ──(customer disputes)──► disputed ──(admin resolves)──► completed | cancelled
any pre-work state ──► cancelled ;  submitted with no technician found ──► unfulfilled
```
Only the server changes the status; every change writes a `request_status_events` row.

**request_assignments** — offers to technicians.
`id, request_id, technician_id, method (admin|broadcast|auto), offered_by null, status (offered|accepted|declined|expired|withdrawn), offered_at, expires_at, responded_at, decline_reason`
- Partial unique index: **at most one `accepted` per request**.
- V1 (admin dispatch): the app also allows only one `offered` at a time. Broadcast later = several `offered` rows at once; the first to accept wins, with the schema unchanged.

**request_status_events** — `id, request_id, from_status, to_status, actor_user_id null, actor_role (customer|technician|admin|system), reason_code, note, metadata jsonb, created_at`.

**appointments** — `id, request_id, technician_id, scheduled_start, scheduled_end, status (active|rescheduled|cancelled|done|no_show), created_by, reason, created_at`.
- Partial unique: one `active` per request. Rescheduling = old row → `rescheduled`, new row `active` (full history kept).

### 3.7 Pricing
**request_quotes** — `id, request_id, technician_id, revision_no, status (proposed|accepted|rejected|superseded), total_amount, note, revision_reason, decided_by, decided_at, admin_override bool, created_at`. Unique `(request_id, revision_no)`.
**request_quote_items** — `id, quote_id, kind (labor|part|other), description, quantity, unit_amount`.

**request_charges** — the bill, as lines.
`id, request_id, type (fixed_service|visit_fee|quote|cancellation_fee|adjustment|discount), amount (signed), quote_id null, reason, created_by, created_at`
- Amount due = `SUM(amount)`. New kinds of charge (promo codes, tips, materials) add a type, not columns.

### 3.8 Money
**payments** — `id, request_id, payer_id, method (cash|card|mobile_wallet), provider null (paymob…), provider_ref, amount, gateway_fee_amount, currency, status (pending|paid|failed|cancelled|refunded|partially_refunded), collected_by_technician_id null (cash), idempotency_key unique, paid_at, created_at, updated_at, version`.

**payment_webhook_events** — `id, provider, provider_event_id, payload jsonb, signature_valid, received_at, processed_at, error`. Unique `(provider, provider_event_id)`, so a duplicate webhook is processed once.

**refunds** — `id, payment_id, complaint_id null, amount, reason, status (requested|approved|processing|done|failed), provider_ref, requested_by, approved_by, created_at, processed_at`.

**commission_rules** — `id, service_id null, type (percent|fixed), percent_bps null (1500 = 15%), fixed_amount null, valid_from, valid_to null, created_by`.
- Per-service rule if one is active, else the default rule (`service_id` null). No per-category rules (a service can be in several categories). Agreed. The result is **snapshotted** in the ledger at completion.

**Ledger: double-entry (agreed 2026-12-30).** Every money movement is one transaction with two or more entries that **sum to zero**. Append-only: mistakes are fixed by a reversing transaction, never by editing.

**ledger_accounts** — `id, code (unique), name, type (asset|liability|revenue|expense), technician_id null (unique when set), currency, is_system, created_at`.
| Account (code) | Type | Meaning |
|---|---|---|
| `gateway:paymob` | asset | money paid by customers, still held at the gateway |
| `bank:main` | asset | platform bank account |
| `customer_funds_held` | liability | customer money received for jobs not yet completed |
| `technician:<id>` (one per technician) | liability | what we owe the technician; a debit balance means the technician owes us (e.g. holds cash) |
| `revenue:commission` | revenue | our commission |
| `revenue:cancellation_fees` | revenue | cancellation fees kept by the platform |
| `expense:gateway_fees` | expense | gateway charges |
| `expense:refunds_warranty` | expense | refunds/warranty costs borne by the platform |
| `expense:adjustments` | expense | write-offs, goodwill, admin corrections |

**ledger_transactions** — `id, type (customer_payment|gateway_fee|cash_collected|job_settlement|cash_remitted|payout|refund|clawback|cancellation_fee|adjustment), request_id null, payment_id null, refund_id null, payout_id null, description, idempotency_key unique, created_by null, occurred_at, created_at`.
- `idempotency_key` (e.g. `settle:<request_id>`) makes it impossible to post the same event twice.

**ledger_entries** — `id, transaction_id, account_id, amount bigint (debit +, credit −, never 0), created_at`.
- A deferred constraint trigger rejects any transaction whose entries don't sum to zero.
- Balances = `SUM(amount)` per account (add a cached `account_balances` table only if this ever gets slow).
- The UI shows natural positive numbers (technician balance, revenue); the signs are internal.

**Postings** (500 EGP job, 15% commission, 10 EGP gateway fee borne by the platform; who bears it is still open):
| Event | Debit (+) | Credit (−) |
|---|---|---|
| Card/wallet payment received | `gateway:paymob` 500 | `customer_funds_held` 500 |
| Gateway fee | `expense:gateway_fees` 10 | `gateway:paymob` 10 |
| Cash collected by technician (instead of card) | `technician:<id>` 500 | `customer_funds_held` 500 |
| Job completed (settlement) | `customer_funds_held` 500 | `technician:<id>` 425, `revenue:commission` 75 |
| Payout to technician | `technician:<id>` 425 | `bank:main` 425 |
| Technician remits cash commission owed | `bank:main` 75 | `technician:<id>` 75 |
| Gateway settles to our bank | `bank:main` 490 | `gateway:paymob` 490 |
| Refund before completion | `customer_funds_held` x | `gateway:paymob` x |
| Platform-paid refund after completion | `expense:refunds_warranty` x | `gateway:paymob` x |
| Refund charged back to technician | `technician:<id>` x | `expense:refunds_warranty` x |

Results: card job → technician account 425 owed to them; cash job → technician owes 75. Profit for any period = revenue − expenses (here 75 − 10 = 65).

**payouts** — `id, technician_id, payout_method_id, destination_snapshot jsonb, amount, status (pending|processing|paid|failed), reference, created_by, paid_at, created_at, version`.
**technician_payout_methods** — `id, technician_id, type (bank_account|mobile_wallet|instapay), details jsonb (encrypted at app level), is_default, verified_at`.

### 3.9 Support
**complaints** — covers completion disputes, quality issues and (later) warranty claims.
`id, request_id null, raised_by, against_user_id null, type (completion_dispute|quality|no_show|behavior|payment|warranty|other), status (open|in_review|resolved|rejected), resolution (none|refund_full|refund_partial|redo|technician_warning) null, assigned_admin_id, description, resolution_note, resolved_at, created_at`.
- An open `completion_dispute` stops auto-confirm.
- Warranty claim = complaint of type `warranty` allowed while `now() <= warranty_until`; a "redo" can spawn a linked follow-up request (`service_requests.parent_request_id`, added when warranty ships).

**complaint_updates** — `id, complaint_id, author_id, body, media_id null, is_internal bool, created_at`.

### 3.10 Chat
**conversations** — `id, request_id unique, closed_at`.
**conversation_participants** — `conversation_id, user_id, role, last_read_message_id, joined_at`. (Admin can join a chat.)
**messages** — `id, conversation_id, sender_id null (null = system), type (text|image|system), body, media_id, created_at, deleted_at`. Index `(conversation_id, created_at)`.

### 3.11 Ratings
**ratings** — `id, request_id, rater_id, ratee_id, rater_role (customer|technician), score 1–5, comment, is_hidden (admin moderation), created_at, updated_at`. Unique `(request_id, rater_id)`.
- Two-way ratings later: technicians insert rows with `rater_role='technician'`, no schema change.
- Edit history later: add `rating_revisions (rating_id, old score/comment, changed_at)`, no change to `ratings`.

### 3.12 Notifications
**notifications** — in-app inbox. `id, user_id, template_key, params jsonb, request_id null, read_at, created_at`. The text is rendered in the user's language at display time.
**notification_deliveries** — one row per attempt per channel. `id, notification_id, channel (push|sms|whatsapp), device_id null, status (queued|sent|failed), provider_message_id, error, attempts, sent_at`. Used to debug "I didn't get it" and to retry.

### 3.13 Admin / system
**audit_log** — `id, actor_user_id, action, entity_type, entity_id, before jsonb, after jsonb, ip, created_at`. Every admin write action.
**app_settings** — `key PK, value jsonb, updated_by, updated_at`. Tunables: assignment expiry minutes, auto-confirm hours, cancellation fees, default commission…
**outbox_events** — `id, type, payload jsonb, created_at, processed_at, attempts`. Written in the same DB transaction as the business change, so notifications and pushes are never lost or sent for rolled-back changes. Scheduled jobs use the db-scheduler library's own table.

## 4. Dropped from the original design
- `current_assignment_id` → replaced by `service_requests.technician_id`.
- `completion_confirmations` → request fields + status events.
- `contact_events` → later (off-platform contact accepted, decision 8).

## 5. Owner answers (2026-12-30)
1. UUID primary keys — **agreed**.
2. Specialties and skills are **independent**: a technician has 1+ specialties (categories) and 1+ skills (services), unrelated to each other; services may belong to several categories or none → `technician_specialties`, `technician_skills`, `service_category_links`.
3. Ledger — **double-entry** (section 3.8) — **agreed**.
2b. Specialty covers all services linked to its category; skills add services outside; general inspection service per category; commission per service + default — **agreed**.
4. "Wallet" = mobile wallets (Vodafone Cash etc.) through the gateway — **confirmed**; no in-app customer balance in V1.
5. Request status machine — **agreed**.
6. One role per account in V1, multi-role later — **agreed**.
