# Multi-Tenant Design

> Living document — updated as design decisions are made. See the [Architecture](Architecture) page for the current system overview.

## Goal

Evolve the WFH Billing Statement Generator from a single-tenant application into a marketable SaaS platform accessible to multiple funeral homes. Each tenant operates in full isolation with their own data, branding, catalog, and subscription.

## Current State

- Single global catalog and statement data — no tenant boundaries
- Authentication via a shared `X-Api-Key` header
- PDF template hardcoded with Wright Funeral Home branding
- No user accounts, no subscription management

## Target Architecture

- Every table carries `tenant_id` — enforced by Spring Boot query context and Supabase RLS
- Supabase Auth issues JWTs carrying `tenant_id` and `role` claims
- Stripe subscription status gates API access
- Per-tenant branding injected at PDF generation time
- Default starter catalog seeded on tenant signup; custom catalogs supported with user acknowledgment

---

## API Versioning

Introduce a `/v1` URL prefix across all endpoints at the v3.0.0 boundary. This is a deliberate breaking change aligned with the multi-tenant rollout — clients (web app, desktop app) will update at the same time.

**Implementation:** a single `WebMvcConfigurer` that sets the global path prefix. No controller changes needed. When v3.x or v4.0.0 endpoints diverge from v1 behaviour, a `v2` path can be introduced on a per-controller basis.

This is the right moment to version because multi-tenant auth and data isolation already require client updates — bundling URL versioning into the same release avoids a second breaking-change window.

---

## Issue Breakdown

### #34 — Multi-tenant data isolation

Add `tenant_id` to all tables: `saved_statements`, `services`, `merchandise`, `special_charges`, `cash_advances`, `service_packages`.

Two-layer enforcement:
- Spring Boot extracts `tenant_id` from JWT security context and scopes all queries
- Supabase RLS policies enforce isolation at the database level as a fallback

`tenant_id` column is required even with RLS because Spring Boot JDBC queries bypass RLS entirely.

---

### #35 — Authentication and user management

Replace `ApiKeyAuthFilter` with a JWT validation filter. Spring Security's JWT decoder points at Supabase's JWKS endpoint.

**Roles:** staff, tenant admin, platform admin — carried as claims in the JWT.

**Web app:** `@supabase/supabase-js` handles login, session storage, and token refresh. JWT passed as `Authorization: Bearer <token>` on all API calls. Protected routes redirect to login if no session.

**Desktop app:** API key auth maintained as a separate path short-term — no Supabase SDK for JavaFX. To be revisited once the web app is fully validated.

**User management:** Tenant admins invite users up to their purchased seat limit. Users cannot self-associate with a tenant — access is controlled by the admin. Seat count is enforced on invite — exceeding the limit requires a Stripe tier upgrade.

---

### #36 — Admin portal — tenant management

Separate `/admin` route in the web app, accessible only to platform admin role. Used for managing tenants after self-service signup — not for provisioning.

Capabilities: view all tenants and subscription status, suspend or deactivate accounts, view and edit branding.

---

### #37 — Billing and payments

Stripe Billing with tiered seat-based pricing. Stripe hosted checkout — no custom payment UI needed.

**Pricing tiers (indicative):** 1 user, 2–5 users, 6–20 users. Tenant selects their tier at signup. Upgrading a tier is self-service via Stripe's customer portal.

**Webhook events to handle:**
- `customer.subscription.created` → create tenant record, assign `tenant_id`, seed default catalog, activate account
- `invoice.payment_failed` → notify tenant
- `customer.subscription.deleted` → deactivate account, return 401 on API access
- `customer.subscription.updated` → update seat limit when tenant upgrades or downgrades tier

Subscription status and seat limit checked on every authenticated request.

---

### #38 — Custom branding on statements

Add a `tenants` table storing logo URL, name, and address per tenant. `PdfServiceImpl` fetches tenant branding at PDF generation time and injects it into the template header.

Fallback for missing branding fields to avoid broken PDFs.

---

### #40 — License key / access validation

Stripe subscription status is the license. No separate key infrastructure needed.

Active subscription → access granted. Lapsed or cancelled → 401 with clear messaging in the web app.

---

### #41 — Tenant-managed catalog with dynamic PDF support

New tenants receive a seeded starter catalog on signup. The default JRXML template maps to this catalog exactly — no setup needed.

If a tenant customizes their catalog, they acknowledge the PDF layout may change.

**PDF migration:** When dynamic catalog support is needed, migrate `PdfServiceImpl` from JasperReports to OpenHTMLtoPDF + Thymeleaf. HTML/CSS templates handle variable item counts naturally. Migration is entirely server-side — no client changes required.

JasperReports stays in place until this feature is actively needed.

---

### #45 — Multi-location support — funeral home groups (backlog)

Some operators run multiple locations under a single business entity. This introduces a third organizational tier: **group → location → user**. A dedicated "campus" plan priced per location is more appropriate than a high seat-count tier.

**Design questions to resolve before building:**
- Does each location have its own branding and catalog, or do they inherit from the group?
- Can a group admin view across all locations?
- Does billing roll up to the parent or per location?

Has implications for #34, #36, #38, and #41 — should be considered before the multi-tenant data model is finalized.

---

## Control Number Architecture

Control numbers are sequential, per-tenant document identifiers visible on printed statements. They must be gapless within a tenant, isolated across tenants, and safe under concurrent saves from multiple employees.

### Data model

Store the prefix and the sequential counter as separate columns — never as a single concatenated string. String manipulation queries against a growing table are a performance trap.

| Column | Type | Example (Tenant A) | Example (Tenant B) |
|--------|------|-------------------|-------------------|
| `tenant_prefix` | `VARCHAR(6)` | `PLMR` | `BRKR` |
| `control_number` | `BIGINT` | `1001` | `1001` |

A composite unique constraint enforces per-tenant uniqueness:

```sql
UNIQUE (tenant_id, control_number)
```

The display string (`PLMR-1001`) is assembled in the API DTO — not stored.

### Tenant prefix

Auto-derived from the funeral home name on signup (e.g. "Palmer Funeral Home" → `PLMR`). Customisable in tenant settings. Stored on the `tenants` table.

### Assignment strategy — late binding

The control number is assigned at the moment the statement is saved, not when the employee opens the form. This eliminates abandoned reservations and requires no lock table.

On save, the service layer fetches `MAX(control_number)` for the tenant, increments it, and writes the statement in a single transaction.

### Concurrency — optimistic retry

Rather than pessimistic locking, a unique constraint violation is used as the concurrency signal. Two employees saving simultaneously is rare; the second write retries once with a fresh `MAX()` query:

```java
@Transactional
public Statement saveStatement(Statement statement, String tenantPrefix) {
    statement.setTenantPrefix(tenantPrefix);
    statement.setControlNumber(
        statementRepository.findMaxControlNumberByTenant(tenantId) + 1);
    try {
        return statementRepository.save(statement);
    } catch (DataIntegrityViolationException e) {
        statement.setControlNumber(
            statementRepository.findMaxControlNumberByTenant(tenantId) + 1);
        return statementRepository.save(statement);
    }
}
```

### Offline desktop behaviour

While offline, the desktop app displays a local placeholder (`PLMR-DRAFT-01`). When the outbox queue syncs, the backend applies late binding, stamps the real control number, and returns it to the desktop cache.

---

## Desktop Offline Sync Architecture

The JavaFX desktop app targets funeral homes with unreliable internet. The app must remain fully functional offline — network state should never block the UI.

### Pattern: Write-behind cache with outbox

```
[JavaFX UI] ──▶ [Local Embedded DB] ──▶ [Outbox Table]
                                               │
                                       Background sync thread
                                               │  (polls health check)
                                               ▼
                                        [Spring Boot API]
```

1. Every user action writes to the local embedded database first. The UI responds immediately — no network round-trip in the critical path.
2. Each local write appends a record to an `outbox` table: `(action, entity_type, local_id, sync_status)`.
3. A background thread periodically pings the API health endpoint. On a live connection it drains the queue in order, marking rows `SYNCED`. On failure it sleeps and retries.

### Embedded database

SQLite or H2 embedded in the JavaFX app. ACID compliance protects against mid-write corruption if the machine loses power. Querying by `sync_status` is trivial with SQL; raw JSON/CSV files are not considered.

### ID strategy — composite keys

The API uses auto-incrementing `Long` primary keys. The desktop cannot know the real ID before syncing. Adding a second column resolves this without changing the web app's logic:

| Column | Purpose |
|--------|---------|
| `id` (Long) | Real database PK — assigned by the backend on first sync |
| `offline_sync_id` (UUID) | Client-generated on the desktop; used as the idempotency key during sync |

**Web app:** unaffected — always online, always uses `id`.

**Desktop sync endpoint:** `POST /v1/statements/sync` accepts `offline_sync_id`. The backend checks whether that UUID has already been saved (idempotency); if so it returns `200 OK` with the existing record. If not, it saves the statement, applies late-binding control number assignment, and returns the real `id` and `control_number` to the desktop, which updates its local cache.

### Spotty connection handling

- The background thread uses exponential back-off rather than a fixed interval.
- Partial sync is safe because each outbox record is processed and acknowledged individually.
- The user is never blocked or shown a timeout dialog — the queue simply grows until connectivity resumes.

---

## Tenant Onboarding Flow

Self-service — no manual provisioning by the platform owner.

1. Funeral home lands on signup page — enters home name, contact info, creates admin account (Supabase Auth)
2. Redirected to Stripe hosted checkout for subscription
3. Stripe webhook confirms payment → Spring Boot creates tenant record, assigns `tenant_id`, seeds default catalog, activates account
4. User lands in the app ready to go

---

## Phasing — Commercial vs. Multi-Tenant

Commercial revenue and multi-tenant infrastructure are related but separable. The recommended phasing:

**Phase 1 — Commercial beta (manual onboarding)**
Build #34 (tenant_id isolation) as a standalone step. This allows a second paying customer to be onboarded manually — their data is isolated from tenant 0, but there is no self-service signup, auth, or billing yet. Revenue can flow before the full SaaS stack is built.

**Phase 2 — Self-service SaaS**
Build the remaining epic issues (#35, #37, #40, #36, #38, #41) to replace manual onboarding with a fully automated self-service flow. This is what makes the platform scalable.

The distinction matters because Phase 1 is achievable with a single migration and minimal API changes, while Phase 2 is a significant engineering effort. Taking on a paying customer in Phase 1 validates the market before committing to Phase 2.

---

## Build Order

Dependencies drive this sequence — auth and data isolation are the foundation everything else sits on.

1. **#35** Authentication and user management
2. **#34** Multi-tenant data isolation
3. **#37** Billing and payments (completes the onboarding flow)
4. **#40** License key / access validation
5. **#36** Admin portal — tenant management
6. **#38** Custom branding on statements
7. **#41** Tenant-managed catalog with dynamic PDF support

---

## Deployment and Rollout Strategy

Once there are paying customers on shared infrastructure, a bad deploy affects all tenants simultaneously. A phased rollout strategy mitigates this risk.

### Feature Flags

Feature flags allow new functionality to be enabled per tenant before rolling out to everyone. This is the primary tool for phased rollouts in a multi-tenant SaaS.

- A `tenant_features` table (or a JSONB column on `tenants`) stores enabled flags per tenant
- New features ship behind a flag and are enabled for tenant 0 (internal) first
- Validated on tenant 0 → enabled for one or two pilot tenants → rolled out to all

### Rollout Order

1. **Tenant 0 (internal)** — always first; catches obvious breakage with no customer impact
2. **Pilot tenants** — one or two early customers who have opted in to early access
3. **General availability** — flag removed, feature enabled for all tenants by default

### Considerations for v3.0.0

- Keep the feature flag table simple at first — a JSONB column on `tenants` avoids a separate table and schema migration for every new flag
- Platform admin portal (#36) should expose a UI for toggling flags per tenant
- A lapsed or cancelled subscription should not be used as a pilot tenant — only active paying customers

---

## Observability and User Feedback

### Web app — Hotjar

Hotjar is added to the React web app at v3.0.0 for session recordings and heatmaps. Free tier (35 sessions/day) is sufficient for the initial paying customer base.

- Initialised in production only — never in development or staging
- Session recordings provide video replay of user interactions, eliminating the need to ask testers for reproduction steps
- Heatmaps surface UI friction (misleading elements, rage-clicks indicating slow API responses)
- Hotjar automatically masks keystrokes (`***`) — statement content is not captured in recordings

### Feedback modal → GitHub Issues + session replay

The web app feedback modal already routes submissions through the Spring Boot API to create GitHub Issues. At v3.0.0 this is extended to attach the Hotjar session replay URL automatically.

On submit, the modal calls the Hotjar client API to retrieve the current recording URL before firing the request:

```javascript
if (window.hj) {
  window.hj('value', (api) => {
    recordingUrl = api.getRecording()?.url ?? null;
  });
}
```

The URL is included in the API payload and appended to the GitHub Issue body. If the daily session limit has been reached, `recordingUrl` is `null` and the issue is still created without it — no user-facing failure.

### Desktop app

Hotjar only operates in browser environments and cannot instrument the JavaFX desktop app. The existing in-app feedback dialog (routes to the same Spring Boot endpoint) remains the telemetry path for desktop users.

---

## Desktop App — 2.x Polish

Items deferred from v2.0.0 to avoid scope creep, but worth addressing before commercial launch or a major 2.x release.

### Windows 11 title bar theming

JavaFX uses native Win32 window decorations but does not implement the Windows 11 DWM APIs that control Mica material, acrylic effects, and accent color on the title bar. The app inherits dark/light mode correctly but ignores custom accent colours and the Mica/acrylic look.

**What is needed:**
- Add JNA dependency to call `DwmSetWindowAttribute` from `dwmapi.dll`
- Extract the native HWND from the JavaFX Stage via `com.sun.glass.ui.Window` (requires `--add-opens` JVM flag in jpackage args)
- Apply `DWMWA_USE_IMMERSIVE_DARK_MODE`, `DWMWA_CAPTION_COLOR`, and `DWMWA_SYSTEMBACKDROP_TYPE` (Mica) where supported
- Guard behind a Windows 11 22H2+ version check — Windows 10 installs must not be affected

**Effort:** approximately one day. Main risk is HWND extraction from JavaFX internals under Java 21 module encapsulation.

---

## Decision Log

| Decision | Rationale |
|----------|-----------|
| Supabase Auth for user management | Handles JWTs, session management, and user storage out of the box — avoids building auth from scratch |
| Stripe subscription status as license | No separate key infrastructure needed; subscription state is already the source of truth for access |
| Self-service tenant onboarding | Manual provisioning doesn't scale; Stripe checkout gates activation automatically |
| `tenant_id` columns alongside RLS | Spring Boot JDBC bypasses RLS — explicit column is required as the primary enforcement layer |
| API key preserved for desktop short-term | No Supabase SDK for JavaFX; pragmatic until web app is the primary client |
| JasperReports until dynamic catalogs needed | No point migrating the PDF layer before multi-tenant catalog support is actually required |
| OpenHTMLtoPDF + Thymeleaf for dynamic PDF | DynamicReports is not actively maintained; HTML/CSS templates are more maintainable and dynamic content is trivial |
| Existing WFH data becomes tenant 0 | Preserves data intact and keeps a permanent test tenant in place; tenant 0 excluded from subscription/billing checks |
| Seat-based pricing tiers | Natural fit for funeral home team sizes; Stripe handles tier upgrades self-service via customer portal |
| Invite-based user management | Tenant admin controls access; prevents unauthorized self-association with a tenant |
| Desktop app as optional paid add-on | Offline capability is a real differentiator for rural funeral homes with unreliable internet; positions desktop as a premium tier rather than a maintenance burden |
| `tenant_settings` table from day one | Named for its eventual multi-tenant purpose so no rename migration is needed — adding `tenant_id` is sufficient when porting to multi-tenant |
| Sales tax rate auto-suggest from location | Tax rate lookup APIs (e.g. TaxJar) can pre-populate the rate during onboarding based on address, but admin must confirm — funeral service taxability varies by state and a generic API won't reflect jurisdiction-specific exemptions |
| Commercial before full multi-tenant | #34 (tenant_id isolation) can be built standalone to enable manual onboarding of a paying customer before the full self-service SaaS stack is ready — validates the market with less upfront engineering |
| Control number split columns over alphanumeric string | Storing `tenant_prefix` and `control_number` separately avoids string manipulation in `MAX()` queries at scale; display string assembled in the DTO layer |
| Late binding for control number assignment | Number assigned at save time, not when the form opens — eliminates abandoned reservations and lock tables entirely |
| Optimistic concurrency for control numbers | Unique constraint + single retry on `DataIntegrityViolationException`; concurrent saves are rare and a retry is cheaper than pessimistic locking |
| Tenant prefix auto-derived from name | Generates a sensible default on signup without requiring manual input; customisable in settings for tenants who want a specific code |
| Composite ID strategy for desktop offline | Keeps numeric `Long` PKs unchanged for the web app; `offline_sync_id` UUID isolates desktop-generated records until sync — no UUID migration needed across the whole schema |
| Write-behind outbox for offline desktop sync | UI writes to local embedded DB first — network state never blocks the user; outbox queue drains in background when connectivity resumes |
| Embedded DB (SQLite/H2) for desktop cache | ACID compliance prevents mid-write corruption on power loss; SQL queries on `sync_status` are trivial compared to manual JSON/CSV diffing |

---

## Open Questions

**Pricing**
- What are the exact seat tier price points?
- Does the desktop add-on require its own Stripe product/price, or is it a line item on the existing subscription?
- Is there a free trial period before requiring payment? If so, how long, and does it affect the onboarding flow?
- What does a campus/group plan look like — flat rate per location, per-location seat tiers, or something else?

**Access and subscriptions**
- When a tenant downgrades their seat tier below their current user count, what happens to the excess users?
- Is there a grace period when a subscription lapses before access is revoked, or is it immediate?
- What is the data retention policy when a tenant cancels — soft delete, hard delete, or archival?

**Multi-location (#45)**
- Does each location have its own branding and catalog, or do they inherit from the group?
- Can a group admin view statements across all locations?
- Does billing roll up to the parent account or is each location billed separately?

**Desktop**
- Offline sync architecture is decided — see [Desktop Offline Sync Architecture](#desktop-offline-sync-architecture). New statement creation while offline is handled via outbox + late-binding control number assignment on sync.
- What is the conflict resolution strategy if an existing statement is **edited** both offline (desktop) and online (web app) before sync? Last-write-wins is simplest but risks silent data loss; a merge/conflict UI is safer but complex.
- Does the desktop app eventually get migrated to JWT auth, or is it sunsetted in favour of the web app?

**Settings**
- What other settings beyond sales tax rate belong in `tenant_settings`? (e.g. default payment terms, statement footer text)
- What email provider handles transactional emails (invites, payment notifications)? SendGrid is the likely candidate but not decided.

**Infrastructure**
- Should tenant 0 (Wright Funeral Home) have a separate environment flag to prevent it from appearing in any platform-level reporting or billing dashboards?
