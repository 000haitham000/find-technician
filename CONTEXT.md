# Project context — متعرفش فني (Met3rafsh Fanny)

Living record of decisions and open items. Update it at the end of every working session.
Last updated: 2026-12-30.

## Product
Marketplace connecting customers with home-service technicians (filters, plumbing, electrical, AC, appliance repair), "like Uber for technicians". Egypt/EGP assumed. Arabic-first.
**Selling points:** platform-backed warranty/refund for customers; a way for new/young technicians to get work and build a reputation.

## Source documents
- `docs/DB_DESIGN_V2.md` — **current DB design** (2026-12-30), written fresh from current requirements; its section 5 records the owner's answers. Basis for the migrations.
- `DATABASE_DESIGN.md` — original DB spec (v1.0, 2026-11-13). **Superseded**; owner said not to stick to it. Background only.
- `شرح_قاعدة_البيانات.docx` — Arabic summary of the original design. English translation + review: `docs/DATABASE_DESIGN_AR_translation.md`. Background only.
- Where documents conflict with this file, **this file wins**.

## Architecture & stack (agreed)
- A single backend **API**. Every client authenticates and talks to it: customer mobile app, technician mobile app, admin web panel (admin mobile later). Mobile is the priority.
- Business rules / state transitions are enforced server-side only.
- **Backend: Java + Spring Boot, Maven**, one modular monolith (agreed 2026-12-30). Claude builds it under the owner's supervision; frontend comes after.
- **Database: PostgreSQL**, Flyway migrations.
- **Mobile: Flutter** preferred (one codebase for iOS + Android), still open to alternatives. Admin web panel tech: open (decide later).
- Image hosting: **Cloudinary**. ID/document images private (authenticated delivery + signed URLs).
- Push: FCM. Chat: WebSocket inside the backend, messages stored in Postgres, push when offline (proposed).
- Hosting: owner's **existing DigitalOcean droplet**. Verified 2026-12-30:
  - Ubuntu 24.04, **1 vCPU, 2 GB RAM**, 40 GB free disk; Frankfurt (fra1).
  - **No Docker.** Existing app "Nile Publishing" (Spring Boot 3.5.14 on OpenJDK 21) + a Next.js frontend run as **systemd services behind nginx**.
  - **PostgreSQL 16** installed on the droplet (DB `nile_publishing`).
  - Done 2026-12-30: packages upgraded + rebooted; 2 GB `/swapfile` (swappiness 10); Nile backend memory capped via systemd override `JAVA_TOOL_OPTIONS=-Xms128m -Xmx512m`.

## Decisions — product (agreed 2026-12-07)
1. Start with **admin dispatch** (admin picks technician); designed so broadcast/auto-matching can replace it later.
2. **Location:** structured governorate/area on addresses, technician service areas, optional lat/lng now.
3. **Payments:** platform collects all money (cash/card/mobile wallet); pays the technician **after the customer confirms the job is done**, minus **commission**. Money never goes straight to the technician.
4. **Pricing:** per service, either **fixed price**, or **visit fee + technician quote** the customer accepts (admin can approve/override); quote revisions kept with reason.
5. **Scheduling:** preferred date/time window on the request; confirmed **appointment** record visible to customer, technician, admin.
6. **Timeouts:** pending assignments expire; completion auto-confirms after X hours unless the customer disputes.
7. **Admin** uses a web panel via the same API; mobile admin later.
8. **Off-platform contact** accepted as unpreventable; no masked calling. Warranty/refund and reputation are the retention levers.
9. Notifications store template keys + params (localizable), not final text.
10. **Auth:** phone + OTP (SMS/WhatsApp) for verification and password reset; OTP-only login possible.

**Scope:** skip the PoC; build **Version 1** directly, with the DB prepared for later tiers.

## Decisions — DB design (agreed 2026-12-30; details in `docs/DB_DESIGN_V2.md`)
- **UUID** primary keys (UUIDv7 generated in the app); money in **piasters (bigint)**; `timestamptz` UTC; statuses as text + CHECK.
- **One role per account in V1**; `user_roles` table allows multi-role later.
- **Catalog:** a service can belong to **several categories or none** (`service_category_links`).
- **Technicians:** **specialties** (categories) and **skills** (services) are **independent**, any number of each. A specialty covers all services linked to its category; skills add any other services. Dispatch match = the service is a skill, or belongs to one of the technician's specialties.
- **Request by profession:** each category has a general "<profession> inspection" service (visit fee + quote).
- **Request status machine** as in the design doc, section 3.6 (incl. `unfulfilled`; a rejected quote ends with the visit fee only).
- **Commission:** per-service rule, else a default rule; no per-category rules.
- **"Wallet"** = mobile wallets (Vodafone Cash etc.) through the payment gateway; no in-app customer balance in V1.
- **Double-entry ledger** (`ledger_accounts` / `ledger_transactions` / `ledger_entries`); customer money is held until the job is confirmed, then split between technician and commission.
- Dropped: `current_assignment_id` (replaced by `service_requests.technician_id`), `completion_confirmations`; `contact_events` deferred to later. Kept in V1: `notification_deliveries`. Rating edit history later via a `rating_revisions` table, no change to `ratings`.

### Tiers (for reference)
- **V1:** auth + OTP, profiles, categories/services/specialties/skills, areas, media, requests/assignments/status history, scheduling & appointments, fixed price + visit fee/quote flow, expiry & auto-confirm & disputes, cancellation, chat, push + in-app notifications, ratings, complaints, admin web panel + audit log, online payments (one gateway) + webhooks + refunds, commission + double-entry ledger + payouts, account deletion.
- **Later (DB anticipates):** broadcast/auto-matching, GPS & live tracking, masked calls, two-way ratings, rating history, recurring reminders, promotions/referrals, warranty claims, multi-city, analytics, multi-role accounts, contact_events.

## Next session — start the Spring Boot application
Confirm first (proposed, not yet explicitly agreed):
- Java 21 (already on the droplet) + the latest Spring Boot version still in free support (check at setup; likely 4.x).
- Deploy like Nile: systemd service + nginx reverse proxy on its own subdomain; build the jar locally/CI and copy only the jar.
- Own database + DB user on the droplet's existing Postgres 16, with nightly backups (pg_dump off-server or DO droplet backups).
- Cap the new app's JVM memory too; resize the droplet to 4 GB / 2 vCPU before launch.
- Domain/subdomain to use for the API.
Then: create the project skeleton (modules, config, security, Flyway) and write the first migrations from `docs/DB_DESIGN_V2.md`.

## Open business rules (to be settled later; implemented as settings, not blockers)
1. Commission: default %, per-service rates, **who bears gateway fees**, payout schedule and method (bank / wallet / InstaPay).
2. Warranty/refund policy: default warranty period, claim flow, platform-paid vs technician clawback.
3. Cancellation rules and fees per stage.
4. Payment gateway (Paymob / Fawry / other) and SMS/WhatsApp OTP provider.
5. Pilot city/area and expected numbers.

## Working preferences
- Keep feedback concise; separate must-have vs later.
- Don't treat assumptions as confirmed; propose and ask.
- Owner wants guided, step-by-step instructions for server work (commands + what to check).
