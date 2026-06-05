# Roadmap

> Commercial launch target: August 2026 (v3.0.0).

## Milestones

| Milestone | Description | Target |
|-----------|-------------|--------|
| Beta | Bug fixes and settings page — validate before prod | May 2026 |
| v2.0.0 | Production release — single tenant, portfolio-ready | June 2026 |
| v3.0.0 | Multi-tenant SaaS — core infrastructure, desktop auth, session security, self-service onboarding | August 2026 |
| v3.x | Multi-location support, statement and catalog enhancements, FTC GPL generation | Q4 2026 |
| v4.0.0 | Reporting, UX, and audit features | Q1 2027 |
| v4.x | FTC Funeral Rule compliance tooling | Q2 2027 |
| v5.0.0 | Accounts receivable and family portal | 2027 |
| Mobile | Mobile app — future consideration | TBD |

**Commercial launch at end of v3.0.0.** v3.x and beyond are active development while customers are already paying.

---

## Gantt

See the [Roadmap view on GitHub Projects](https://github.com/users/RyPalm04/projects/2/views/3) for the live interactive Gantt chart.

```mermaid
gantt
      title Eternatel Release Timeline
      dateFormat  YYYY-MM-DD
      axisFormat  %b %Y

      section Beta / v2.0.0
      Fix #42 salesTaxRate NPE              :done, 2026-05-27, 2026-05-30
      Fix #46 cold start latency            :done, 2026-05-27, 2026-05-30
      #33 Sortable statement list           :done, 2026-05-27, 2026-06-01
      #56 Code cleanup (Refactoring Work)   :done, 2026-05-27, 2026-06-01
      #44 Settings page                     :done, 2026-05-27, 2026-06-30
      Beta validation                       :done, 2026-06-15, 2026-06-30
      v2.0.0 prod release                   :milestone, 2026-06-30, 1d

      section v3.0.0 — Multi-tenant
      #35 Auth and user management          :done, 2026-06-01, 2026-06-03
      #34 Data isolation                    :done, 2026-06-03, 2026-06-10
      #37 Billing and payments              :done, 2026-06-10, 2026-07-08
      #40 License key validation            :done, 2026-06-24, 2026-07-08
      #77 Session security                  :2026-07-08, 2026-07-18
      #79 Password reset                    :2026-07-08, 2026-07-18
      #36 Admin portal                      :2026-07-18, 2026-08-05
      #38 Custom branding                   :2026-07-15, 2026-08-01
      #43 Sales tax rate per tenant         :2026-08-01, 2026-08-10
      #71 Settings — per tenant             :2026-08-01, 2026-08-10
      #41 Tenant catalog + PDF              :2026-08-01, 2026-08-10
      v3.0.0 release                        :milestone, 2026-08-15, 1d

      section v3.x — Enhancements
      #45 Multi-location support            :2026-08-16, 2026-09-15
      #47 Statement templates               :2026-08-16, 2026-09-01
      #48 Statement duplication             :2026-08-16, 2026-09-01
      #49 Internal notes                    :2026-09-01, 2026-09-15
      #50 Reorder catalog items             :2026-09-01, 2026-09-30
      #51 Enable/disable catalog items      :2026-09-01, 2026-09-30
      GPL generation                        :2026-09-01, 2026-10-15
      v3.x release                          :milestone, 2026-10-15, 1d

      section v4.0.0 — Reporting and UX
      #52 Reporting dashboard               :2026-10-16, 2026-11-15
      #53 Email PDF from app                :2026-10-16, 2026-11-15
      #54 Statement status tracking         :2026-11-15, 2026-12-15
      #55 Audit log                         :2026-11-15, 2026-12-15
      v4.0.0 release                        :milestone, 2027-01-15, 1d

      section v4.x — Compliance
      FTC itemization validation            :2027-01-16, 2027-02-15
      Disclosure acknowledgment             :2027-01-16, 2027-02-28
      FTC audit trail                       :2027-02-15, 2027-03-15
      v4.x release                          :milestone, 2027-03-15, 1d

      section v5.0.0 — AR and Family Portal
      Accounts receivable                   :2027-03-16, 2027-06-01
      Family portal                         :2027-05-01, 2027-08-01
      v5.0.0 release                        :milestone, 2027-08-01, 1d
```

---

## Version Details

### Beta / v2.0.0 — June 2026
- #42 Fix salesTaxRate NPE (API)
- #44 Web app settings page — sales tax rate
- #46 Cold start latency fix
- #33 Sortable statement list
- Code cleanup — see [Refactoring Work](Refactoring-Work)
- Promote beta → master, swap README demo URL

### v3.0.0 — August 2026
Multi-tenant SaaS core. See [Multi-Tenant Design](Multi-Tenant-Design) for full details.
- #34 Multi-tenant data isolation
- #35 Authentication and user management (Supabase JWT)
- #36 Admin portal — tenant management
- #37 Billing and payments (Stripe)
- #38 Custom branding on statements
- #40 License key / access validation (desktop app auth)
- #41 Tenant-managed catalog with dynamic PDF support
- #43 Configurable sales tax rate per tenant
- #71 Settings extended to per-tenant scope
- #77 Session security — inactivity timeout, persistent session opt-in
- #79 Password reset — Supabase resetPasswordForEmail + /reset-password page
- API URL versioning — `/v1` prefix via `WebMvcConfigurer`
- Eternatel rebrand across all clients

**Commercial launch at v3.0.0.**

### v3.x — Q4 2026
Multi-location support and statement/catalog enhancements, plus FTC General Price List generation.
- #45 Multi-location support
- #47 Statement templates
- #48 Statement duplication
- #49 Internal notes on statements
- #50 Reorder catalog items
- #51 Enable/disable catalog items
- GPL generation — export a compliant FTC General Price List from the tenant's catalog

### v4.0.0 — Q1 2027
Reporting, UX, and audit features.
- #52 Revenue and statement reporting dashboard
- #53 Email PDF directly from the app
- #54 Statement status tracking
- #55 Audit log — statement activity

### v4.x — Q2 2027
FTC Funeral Rule compliance tooling, building on the audit log from v4.0.0.
- FTC itemization validation — flag statements that don't meet required itemization rules
- Disclosure acknowledgment tracking
- FTC audit trail — exportable compliance report per statement

### v5.0.0 — 2027
Accounts receivable and family-facing portal.
- Accounts receivable — payment tracking, partial payments, payment plans, outstanding balance views
- Family portal — read-only statement access, approval workflow, and online payment via Stripe

### Mobile — TBD
Mobile app (PWA or native) for creating and reviewing statements on-site during arrangements. Scope and approach TBD.
