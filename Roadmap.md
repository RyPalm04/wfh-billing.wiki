# Roadmap

> Target: commercially available by April 2027.

## Milestones

| Milestone | Description | Target |
|-----------|-------------|--------|
| Beta | Bug fixes and settings page — validate before prod | May 2026 |
| v1.0.0 | Production release — single tenant, portfolio-ready | June 2026 |
| v2.0.0 | Multi-tenant SaaS — core infrastructure and self-service onboarding | November 2026 |
| v2.x | Statement and catalog management enhancements | January 2027 |
| v3.0.0 | Reporting, UX, and audit features | March 2027 |

**Commercial launch at end of v2.0.0.** v2.x and v3.0.0 are active development while customers are already paying.

---

## Gantt

```mermaid
gantt
    title WFH Billing Release Timeline
    dateFormat  YYYY-MM-DD
    axisFormat  %b %Y

    section Beta / v1.0.0
    Fix #42 salesTaxRate NPE         :done, 2026-05-27, 2026-05-30
    Fix #46 cold start latency       :done, 2026-05-27, 2026-05-30
    Build #44 settings page          :active, 2026-05-27, 2026-05-30
    Beta validation                  :2026-05-29, 2026-05-30
    Code cleanup (Refactoring Work)  :2026-06-01, 2026-06-30
    v1.0.0 prod release              :milestone, 2026-06-30, 1d

    section v2.0.0 — Multi-tenant
    #35 Auth and user management     :2026-06-01, 2026-07-15
    #34 Data isolation               :2026-07-01, 2026-08-15
    #37 Billing and payments         :2026-08-01, 2026-09-15
    #40 License key validation       :2026-09-01, 2026-09-30
    #36 Admin portal                 :2026-09-15, 2026-10-31
    #38 Custom branding              :2026-10-01, 2026-10-31
    #44 Settings — per tenant        :2026-10-15, 2026-11-15
    #41 Tenant catalog + PDF         :2026-10-15, 2026-11-15
    v2.0.0 release                   :milestone, 2026-11-15, 1d

    section v2.x — Enhancements
    #47 Statement templates          :2026-11-16, 2026-12-15
    #48 Statement duplication        :2026-11-16, 2026-12-01
    #49 Internal notes               :2026-12-01, 2026-12-15
    #50 Reorder catalog items        :2026-12-15, 2027-01-15
    #51 Enable/disable catalog items :2026-12-15, 2027-01-15
    v2.x release                     :milestone, 2027-01-15, 1d

    section v3.0.0 — Reporting and UX
    #52 Reporting dashboard          :2027-01-16, 2027-02-28
    #53 Email PDF from app           :2027-02-01, 2027-02-28
    #54 Statement status tracking    :2027-02-15, 2027-03-15
    #55 Audit log                    :2027-03-01, 2027-03-31
    v3.0.0 release                   :milestone, 2027-03-31, 1d

    section Commercial target
    Commercially available           :milestone, 2026-11-15, 1d
    April 2027 target                :milestone, 2027-04-01, 1d
```

---

## Version Details

### Beta / v1.0.0 — June 2026
- #42 Fix salesTaxRate NPE (API)
- #44 Web app settings page — sales tax rate
- #46 Cold start latency fix
- #33 Sortable statement list (nice to have before prod)
- Code cleanup — see [Refactoring Work](Refactoring-Work) (API, web, desktop)
- Promote beta → master, swap README demo URL

### v2.0.0 — November 2026
Multi-tenant SaaS core. See [Multi-Tenant Design](Multi-Tenant-Design) for full details.
- #34 Multi-tenant data isolation
- #35 Authentication and user management
- #36 Admin portal — tenant management
- #37 Billing and payments (Stripe)
- #38 Custom branding on statements
- #40 License key / access validation
- #41 Tenant-managed catalog with dynamic PDF support
- #43 Configurable sales tax rate per tenant
- #44 Settings extended to per-tenant scope
- #45 Multi-location support (backlog — evaluate before finalizing data model)

**Commercial launch at v2.0.0.**

### v2.x — January 2027
Statement and catalog management — quality-of-life features on top of the live multi-tenant platform.
- #47 Statement templates
- #48 Statement duplication
- #49 Internal notes on statements
- #50 Reorder catalog items
- #51 Enable/disable catalog items

### v3.0.0 — March 2027
Reporting, UX, and audit features.
- #52 Revenue and statement reporting dashboard
- #53 Email PDF directly from the app
- #54 Statement status tracking
- #55 Audit log — statement activity
