# Architecture

## Overview

WFH Billing is a multi-repo billing statement generator for funeral homes. A shared REST API serves both a React web app and a JavaFX desktop app. PDF generation is fully server-side.

## Planned

The following features are in design and not yet implemented. See the [Multi-Tenant Design](Multi-Tenant-Design) page for full details.

- Multi-tenant data isolation (#34)
- Authentication and user management (#35)
- Admin portal — tenant management (#36)
- Billing and payments via Stripe (#37)
- Custom branding on statements (#38)
- License key / access validation (#40)
- Tenant-managed catalog with dynamic PDF support (#41)

---

## Infrastructure

| Layer | Technology |
|-------|------------|
| API | Spring Boot 3.5 — Google Cloud Run |
| Web | React 19 + Vite — Vercel |
| Desktop | JavaFX — distributed via jpackage |
| Database | PostgreSQL — Supabase |
| PDF | JasperReports |

## Repositories

| Repo | Purpose |
|------|---------|
| [wfh-billing-api](https://github.com/RyPalm04/wfh-billing-api) | Spring Boot REST API |
| [wfh-billing-web](https://github.com/RyPalm04/wfh-billing-web) | React web frontend |
| [wfh-billing-desktop](https://github.com/RyPalm04/wfh-billing-desktop) | JavaFX desktop app |
| [wfh-billing](https://github.com/RyPalm04/wfh-billing) | Umbrella — issues and documentation |

## Authentication

API key auth via `X-Api-Key` header. All clients (web app and desktop) include this header on every request. OPTIONS requests pass through for CORS.

## Data Model

Statement line items are stored as JSONB snapshots in the `data` column of `saved_statements`. Name and price are captured at save time — changes to the catalog do not affect existing statements.

The `servicePackage` object is stored as a full snapshot rather than a foreign key reference, for the same reason.

## PDF Generation

PDF generation is entirely server-side in `PdfServiceImpl`. The `GET /statements/{id}/pdf` endpoint returns `byte[]` — clients receive PDF bytes regardless of the underlying renderer.

**Current:** JasperReports with a fixed JRXML template. Catalog items map positionally to hardcoded field names.

**Planned:** Migrate to OpenHTMLtoPDF + Thymeleaf when dynamic tenant catalogs are needed (see #41). Migration is transparent to all clients.

## Branching Strategy

feature branches → develop → beta → master

## Key Decisions

- **JSONB snapshots over foreign keys for line items** — statement history is immutable regardless of catalog changes
- **Server-side PDF** — renderer can be swapped without touching any client
- **API key auth** — simple and sufficient for single-tenant; will be replaced by JWT auth when multi-tenant is implemented
