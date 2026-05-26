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

---

### #36 — Admin portal — tenant management

Separate `/admin` route in the web app, accessible only to platform admin role. Used for managing tenants after self-service signup — not for provisioning.

Capabilities: view all tenants and subscription status, suspend or deactivate accounts, view and edit branding.

---

### #37 — Billing and payments

Stripe Billing with a monthly subscription product. Stripe hosted checkout — no custom payment UI needed.

**Webhook events to handle:**
- `customer.subscription.created` → create tenant record, assign `tenant_id`, seed default catalog, activate account
- `invoice.payment_failed` → notify tenant
- `customer.subscription.deleted` → deactivate account, return 401 on API access

Subscription status checked on every authenticated request.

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

## Tenant Onboarding Flow

Self-service — no manual provisioning by the platform owner.

1. Funeral home lands on signup page — enters home name, contact info, creates admin account (Supabase Auth)
2. Redirected to Stripe hosted checkout for subscription
3. Stripe webhook confirms payment → Spring Boot creates tenant record, assigns `tenant_id`, seeds default catalog, activates account
4. User lands in the app ready to go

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

---

## Open Questions

- What happens to existing Wright Funeral Home data during the migration to multi-tenant? Does it become tenant 1, or is it migrated separately?
- Does the desktop app eventually get migrated to JWT auth, or is it sunsetted in favour of the web app?
- Should tenant admins be able to invite additional staff users, or is signup always individual?
