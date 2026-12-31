# Project context — متعرفش فني (Met3rafsh Fanny)

Living record of decisions and open items. Update it at the end of every working session.
Last updated: 2026-12-30.

## Product
Marketplace connecting customers with home-service technicians (filters, plumbing, electrical, AC, appliance repair), "like Uber for technicians". Egypt/EGP assumed. Arabic-first.
**Selling points:** platform-backed warranty/refund for customers; a way for new/young technicians to get work and build a reputation.

## Source documents
- `DATABASE_DESIGN.md` — original detailed DB spec (v1.0, 2026-11-13). **Superseded as a basis**; owner wants a fresh design from current requirements.
- `docs/DB_DESIGN_V2.md` — new DB design proposal (2026-12-30), under review.
- `شرح_قاعدة_البيانات.docx` — Arabic management summary of the same design. English translation + review: `docs/DATABASE_DESIGN_AR_translation.md`.
- Where those documents conflict with this file, **this file wins**.

## Architecture (agreed)
- A single backend **API**. Every client authenticates and talks to it: customer mobile app, technician mobile app, admin web panel (admin mobile later). Mobile is the priority.
- Business rules / state transitions are enforced server-side only.
- Database: PostgreSQL (confirmed with stack choice 2026-12-30). Managed DO Postgres vs on the existing droplet: open.
- Image hosting: **Cloudinary** (owner has used it successfully) unless a better option is agreed. Note: ID images must be private (Cloudinary `authenticated`/`private` delivery + signed URLs).
- Hosting: **DigitalOcean**, on the owner's **existing droplet** (already hosts other apps). Verified 2026-12-30:
  - Ubuntu 24.04, **1 vCPU, 2 GB RAM (~1 GB free), no swap**, 40 GB free disk; Frankfurt (fra1).
  - **No Docker.** Existing app "Nile Publishing" (Spring Boot 3.5.14 on OpenJDK 21) + a Next.js frontend run as **systemd services behind nginx**.
  - **PostgreSQL 16** installed on the droplet (one cluster; DB `nile_publishing`).
  - Done 2026-12-30: packages upgraded + rebooted; 2 GB `/swapfile` (swappiness 10); Nile backend capped via systemd override `JAVA_TOOL_OPTIONS=-Xms128m -Xmx512m`.
- Build tool: **Maven** (agreed 2026-12-30).
- Backend: **Java + Spring Boot** (agreed 2026-12-30), one modular monolith. Claude builds it under the owner's supervision; frontend comes after.
- Mobile: **Flutter** preferred (one codebase for iOS + Android), still open to alternatives. Admin web panel tech: open.

## Decisions (agreed 2026-12-07)
1. Start with **admin dispatch** (admin picks technician), but design so it can later be replaced by broadcast/auto-matching.
2. **Location:** structured governorate/area on addresses, technician service areas, optional lat/lng now.
3. **Payments:** platform collects all money (cash/card/wallet); pays out to technician **after customer confirms job done**; platform **deducts commission**. Money never goes straight to the technician. → need commission rules, technician balance ledger, payouts/settlements.
4. **Pricing:** both models needed per service — **fixed price** services, and **visit/inspection fee + technician-proposed quote** that customer accepts (admin can approve/override). Keep revision history with reason.
5. **Scheduling:** requests carry preferred date/time window; once confirmed, an **appointment** record is stored and retrievable from customer, technician and admin views.
6. **Timeouts:** pending assignments expire (`expires_at`); completion auto-confirms after X hours unless customer disputes.
7. **Admin** uses a web panel (via the same API), not the mobile app — mobile admin later.
8. **Off-platform contact** is accepted as unpreventable; no masked calling for now. Value proposition (warranty/refund, reputation) is the retention lever.
9. Simplifications:
   - a. Drop `completion_confirmations` (covered by request fields + status events). ✅
   - b. Drop circular `service_requests.current_assignment_id` — **owner asked for clarification** (see open items).
   - c. Ratings needed in v1; rating edit history not needed in v1 but **make room in the DB** for it now. Owner asked for a reminder of what `contact_events` and `notification_deliveries` are.
   - d. Notifications store template keys + params (localizable), not final text. ✅
10. **Auth:** phone-based with OTP (SMS/WhatsApp) for verification + password reset; consider OTP-only login.

**Scope:** skip the PoC; build **Version 1 (usable initial product)** directly, with DB support designed in for later tiers.

### Tiers (for reference)
- **V1:** auth + OTP, profiles, categories/specialties, areas, media, requests/assignments/status history, scheduling & appointments, fixed price + visit fee/quote flow, expiry & auto-confirm & disputes, cancellation, chat, push + in-app notifications, ratings, complaints, admin web panel + audit log, online payments (one gateway, e.g. Paymob/Fawry) + webhooks + refunds, commission + technician ledger + payouts, account deletion.
- **Later (DB should anticipate):** broadcast/auto-matching, GPS & live tracking, masked calls, two-way ratings, rating history, fixed-price service catalog, recurring reminders (e.g. filter replacement), promotions/referrals, warranty claims, multi-city, analytics, multi-role accounts.

## Open items / agenda for next session
1. Proposed after the droplet check (awaiting owner's OK): deploy the same way as Nile (systemd + nginx, no Docker); Java 21 (already installed) + latest supported Spring Boot (likely 4.x, to verify); own database + DB user on the existing Postgres 16 with nightly backups; swap + JVM cap done; resize the droplet to 4 GB before launch. Also: Postgres managed vs on droplet (droplet RAM/CPU?); chat via in-app WebSocket + FCM push; DB-backed scheduled jobs; Flyway migrations. Confirm Flutter for mobile; choose admin panel tech.
2. DB design v2 — answered 2026-12-30: UUID PKs ✅; technician **specialties (categories) and skills (services) independent** of each other ✅, services in many/no categories ✅; specialty covers its category's services ✅; request-by-profession via a general inspection service per category ✅; commission per service + default (no per-category) ✅; wallet = mobile wallets via gateway ✅; status machine ✅; one role per account in V1 ✅. **Double-entry ledger** ✅ (accounts / transactions / entries, see design doc 3.8). Earlier note: **Review `docs/DB_DESIGN_V2.md`** — fresh DB design (owner said 2026-12-30: don't stick to the original spec; redesign freely). Answer its section 5 questions (UUIDs, specialty granularity, ledger type, meaning of "wallet", status machine, one role per account). It also covers former items 9b/contact_events/notification_deliveries/rating history.
5. Commission model details: % vs fixed, per category?, who bears gateway fees, payout schedule & method (bank/wallet), how cash collected by the technician is reconciled (technician owes platform commission).
6. Warranty/refund policy (it's the selling point): warranty period, claim flow, who pays (platform vs technician clawback).
7. Cancellation rules per stage and any cancellation fees.
8. Payment gateway choice (Paymob / Fawry / other) and SMS/WhatsApp OTP provider.
9. Pilot city/area and expected numbers.
10. Revised ER design + migrations once the stack is chosen.

## Working preferences
- Keep feedback concise; separate must-have vs later.
- Don't treat assumptions as confirmed; propose and ask.
