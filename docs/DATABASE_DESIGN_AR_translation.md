# English translation of `شرح_قاعدة_البيانات.docx` ("Database Explanation")

Source: Arabic management-facing summary, dated 13 Nov 2026. It is a non-technical companion to `DATABASE_DESIGN.md` (same design, simplified). Translated 2026-12-07.

> Several statements here are **superseded** by decisions in `CONTEXT.md` (marked ⚠).

---

## Database design for the "Met3rafsh Fanny" app
Simplified management document | 13 November 2026

Purpose: explain how the database will be built, what it stores, how the service steps work, and which decisions were agreed. This is an explanatory document for management, not code.

### 1. General idea
One central database serves the app and links three account types: customer, technician, administration. Each account has its own data and permissions; each request has its own number and its history can be followed from creation to closure. ⚠ Administration works from inside the app itself, not from a separate web panel. *(Superseded: admin uses a web panel; mobile admin later.)*

### 2. User types and required data
**Customer** — name, written address, phone number, protected password. Can create and track requests, communicate with the technician after acceptance, confirm completion, rate, and file complaints.

**Technician** — name, written address, phone number, ID card image, experience description, personal photo, protected password. May register multiple specialties and sets their own availability. Receives no requests before admin approves the account; admin can suspend or reactivate.

**Administration** — multiple admin accounts, all with identical permissions: review technicians, receive requests, assign technicians, set and revise prices, follow complaints, payments and refunds, suspend/reactivate technicians.

### 3. Service categories
Water filters, plumbing, electricity, air conditioning, appliance repair. Stored in a separate table so new categories can be added without rebuilding the DB. A technician may belong to more than one category.

### 4. Request journey step by step
- Customer picks a category, writes a problem description and service address, optionally attaches photos.
- Request is recorded and shown to admin; the technician is **not** chosen automatically.
- ⚠ Admin reviews the request and sets a preliminary price specific to it, then picks an approved, available technician and sends it. *(Superseded: fixed price OR visit fee + technician quote.)*
- Technician accepts or rejects. On rejection admin can send it to another technician; all assignment attempts are kept.
- After acceptance, calls and in-app chat become available and the work starts.
- ⚠ After inspection admin may revise the price, recording old price, new price and the reason for change.
- Technician declares work finished, then customer confirms completion.
- After customer confirmation, payment becomes available; customer may then rate the technician or file a complaint.

### 5. Request statuses
Current status is stored plus a timeline of every transition. Proposed statuses: new, under admin review, sent to technician, technician rejected, technician accepted, in progress, technician declared done, completed (customer-confirmed), cancelled, disputed. Detailed statuses to be refined during implementation while keeping the agreed meanings: **not done, not finished yet, service finished**.

Customer or admin may cancel; who cancelled, when, and why are recorded. Old requests (including cancelled and rejected) are kept.

### 6. Prices and payments
⚠ Admin sets the price for each request individually. The system supports a preliminary price and post-inspection revision, keeping a revision log. Payment happens after the technician declares completion and the customer confirms. Methods: cash, bank card, e-wallet. ⚠ No app commission currently. *(Superseded: platform collects money, deducts commission, pays technician.)*

Online payments go through a payment gateway chosen at implementation. Transaction number, status and amount are stored, never sensitive card data. Admin reviews refund requests; electronic refunds go through the original gateway, with a record kept.

### 7. Chat and notifications
Each accepted request has a conversation between customer and technician; messages and timestamps are stored. Chat does not start before the technician accepts. Phone calls are also possible. In-app notifications are stored, and push notifications are sent for important events such as assignment, acceptance and status changes.

### 8. Ratings and complaints
1–5 stars with optional comment. Each rating is tied to a request, technician and customer; the technician's average is computed from stored ratings, so it changes over time without losing old ratings.

A complaint includes customer, technician, request, category, service type, complaint text and date. Admin follows its status until resolved or closed, recording updates.

### 9. What the database looks like inside
Data is split into related tables, e.g.:

| Group | Contents |
|---|---|
| Accounts | identity, phone, protected password, account type |
| Customers & technicians | per-type details and documents |
| Categories & technician specialties | services and technician-to-many-specialties link |
| Requests & assignments | problem description, photos, chosen technician, accept/reject |
| Request statuses & log | current status and history of every change |
| Prices & revisions | preliminary, final price and revisions |
| Conversations & messages | in-app communication per request |
| Payments & refunds | amounts, methods, statuses, gateway reference |
| Ratings & complaints | customer feedback and complaint tracking |
| Notifications | in-app and push |

### 10. Security and privacy
- Passwords never stored in plain text; secure hashing.
- Technician ID image is a private file visible only to authorized admins.
- Each user sees only their own data and requests; admin sees what it needs.
- Important admin operations are logged for review.
- Backups and restore must be provided; files and chats protected.

### 11. Technology and plan
Final technology not chosen yet. Proposed: PostgreSQL; Supabase if it fits existing infrastructure. Before building, Claude should inspect the existing app (frontend, server, login), then present the table/relationship diagram, and after approval implement DB, permissions, integration and tests.

### 12. Proposed implementation details needing approval
- When the price is revised after inspection, the customer approves the new price before it applies.
- ⚠ If the customer doesn't confirm or disputes, the request stays pending for admin review and is not auto-closed. *(Superseded: auto-confirm after X hours unless disputed.)*
- Ratings only for completed, confirmed requests; no duplicate ratings for the same request.
- The actual online payment provider is chosen before implementing payments and refunds.

**Summary:** the design keeps admin in control of technician dispatch and pricing, makes all operations traceable, and allows adding services, technicians and requests later without fundamental DB changes.

---

## Review notes (differences vs `DATABASE_DESIGN.md`)
- Same design at a lower level of detail; no new tables or requirements.
- Adds two things worth keeping: **price revisions must record a reason**, and the status list explicitly includes "new" and "technician rejected" (in the MD these map to `pending_admin_review` and `awaiting_reassignment` + assignment `rejected`).
- Mentions the business-level status meanings "not done / not finished yet / finished" — useful as customer-facing simplified labels over the detailed internal statuses.
- Superseded points are marked ⚠ above.
