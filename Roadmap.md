# Roadmap

> Target: commercially available by April 2027.

## Milestones

| Milestone | Description | Target |
|-----------|-------------|--------|
| Beta | Bug fixes and settings page — validate before prod | May 2026 |
| v2.0.0 | Production release — single tenant, portfolio-ready | June 2026 |
| v3.0.0 | Multi-tenant SaaS — core infrastructure and self-service onboarding | August 2026 |
| v3.x | Statement and catalog management enhancements + FTC GPL generation | October 2026 |
| v4.0.0 | Reporting, UX, and audit features | December 2026 |
| v4.x | FTC Funeral Rule compliance tooling | February 2027 |
| v5.0.0 | Accounts receivable and family portal | July 2027 |
| Mobile | Mobile app — future consideration | TBD |

**Commercial launch at end of v3.0.0.** v3.x and beyond are active development while customers are already paying.

---

## Gantt

See the [Roadmap view on GitHub Projects](https://github.com/users/RyPalm04/projects/2/views/3) for the live interactive Gantt chart.

```mermaid
gantt
      title WFH Billing Release Timeline
      dateFormat  YYYY-MM-DD
      axisFormat  %b %Y

      section Beta / v2.0.0
      Fix #42 salesTaxRate NPE              :done, 2026-05-27, 2026-05-30
      Fix #46 cold start latency            :done, 2026-05-27, 2026-05-30
      #33 Sortable statement list           :done, 2026-05-27, 2026-06-01
      #56 Code cleanup (Refactoring Work)   :done, 2026-05-27, 2026-06-01
      Build #44 settings page               :active, 2026-05-27, 2026-06-30
      Beta validation                       :2026-06-15, 2026-06-30
      v2.0.0 prod release                   :milestone, 2026-06-30, 1d

      section v3.0.0 — Multi-tenant
      #35 Auth and user management     :done, 2026-06-01, 2026-06-03
      #34 Data isolation               :2026-06-03, 2026-06-10
      #37 Billing and payments         :2026-06-10, 2026-07-08
      #40 License key validation       :2026-06-24, 2026-07-08
      #36 Admin portal                 :2026-07-08, 2026-08-05
      #38 Custom branding              :2026-07-15, 2026-08-01
      #43 Sales tax rate per tenant    :2026-08-01, 2026-08-15
      #71 Settings — per tenant        :2026-08-01, 2026-08-15
      #41 Tenant catalog + PDF         :2026-08-01, 2026-08-15
      v3.0.0 release                   :milestone, 2026-08-15, 1d

      section v3.x — Enhancements
      #47 Statement templates          :2026-08-16, 2026-09-01
      #48 Statement duplication        :2026-08-16, 2026-09-01
      #49 Internal notes               :2026-09-01, 2026-09-15
      #50 Reorder catalog items        :2026-09-01, 2026-09-30
      #51 Enable/disable catalog items :2026-09-01, 2026-09-30
      GPL generation                   :2026-09-01, 2026-10-01
      v3.x release                     :milestone, 2026-10-01, 1d

      section v4.0.0 — Reporting and UX
      #52 Reporting dashboard          :2026-10-01, 2026-11-01
      #53 Email PDF from app           :2026-10-15, 2026-11-01
      #54 Statement status tracking    :2026-11-01, 2026-11-21
      #55 Audit log                    :2026-11-15, 2026-12-15
      v4.0.0 release                   :milestone, 2026-12-15, 1d

      section v4.x — Compliance
      FTC itemization validation       :2026-12-16, 2027-01-15
      Disclosure acknowledgment        :2026-12-16, 2027-01-31
      FTC audit trail                  :2027-01-15, 2027-02-15
      v4.x release                     :milestone, 2027-02-15, 1d

      section v5.0.0 — AR and Family Portal
      Accounts receivable              :2027-02-16, 2027-05-01
      Family portal                    :2027-04-01, 2027-07-01
      v5.0.0 release                   :milestone, 2027-07-01, 1d

      section Commercial target
      Commercially available           :milestone, 2026-08-15, 1d
      April 2027 target                :milestone, 2027-04-01, 1d
```

---

## Version Details

### Beta / v2.0.0 — June 2026
- #42 Fix salesTaxRate NPE (API)
- #44 Web app settings page — sales tax rate
- #46 Cold start latency fix
- #33 Sortable statement list (nice to have before prod)
- Code cleanup — see [Refactoring Work](Refactoring-Work) (API, web, desktop)
- Promote beta → master, swap README demo URL

### v3.0.0 — November 2026
Multi-tenant SaaS core. See [Multi-Tenant Design](Multi-Tenant-Design) for full details.
- API URL versioning — introduce `/v1` prefix globally via `WebMvcConfigurer` (breaking change, aligned with multi-tenant rollout)
- Control number architecture — per-tenant `tenant_prefix` + sequential `control_number` split columns, late binding on save, optimistic concurrency retry
- Desktop offline sync — write-behind outbox pattern, embedded DB cache, composite ID strategy (`offline_sync_id` UUID + numeric PK)
- Hotjar integration (web app, production-only, free tier) — session recordings and heatmaps for beta observability
- Extend feedback modal to capture and attach Hotjar session replay URL to GitHub Issues automatically
- #34 Multi-tenant data isolation
- #35 Authentication and user management
- #36 Admin portal — tenant management
- #37 Billing and payments (Stripe)
- #38 Custom branding on statements
- #40 License key / access validation
- #41 Tenant-managed catalog with dynamic PDF support
- #43 Configurable sales tax rate per tenant
- #71 Settings extended to per-tenant scope (see #44 for single-tenant foundation)
- #45 Multi-location support (backlog — evaluate before finalizing data model)

**Commercial launch at v3.0.0.**

### v3.x — January 2027
Statement and catalog management enhancements, plus FTC General Price List generation.
- #47 Statement templates
- #48 Statement duplication
- #49 Internal notes on statements
- #50 Reorder catalog items
- #51 Enable/disable catalog items
- GPL generation — export a compliant FTC General Price List document from the tenant's catalog

### v4.0.0 — March 2027
Reporting, UX, and audit features.
- #52 Revenue and statement reporting dashboard
- #53 Email PDF directly from the app
- #54 Statement status tracking
- #55 Audit log — statement activity

### v4.x — June 2027
FTC Funeral Rule compliance tooling, building on the audit log from v4.0.0.
- FTC itemization validation — flag statements that don't meet required itemization rules
- Disclosure acknowledgment tracking — record when families have received and acknowledged required disclosures
- FTC audit trail — exportable compliance report per statement

### v5.0.0 — December 2027
Accounts receivable and family-facing portal.
- Accounts receivable — payment tracking, partial payments, payment plans, outstanding balance views
- Family portal — read-only statement access, approval workflow, and online payment via Stripe

### Mobile — TBD
Mobile app (PWA or native) for creating and reviewing statements on-site during arrangements. Scope and approach TBD.
