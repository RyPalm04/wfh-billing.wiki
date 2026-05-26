  ## Overview
  
  WFH Billing is a multi-repo SaaS billing statement generator for funeral homes. A shared REST API serves both a React web app and a JavaFX desktop app. PDF generation is fully
   server-side.
   
  ## Infrastructure
  
  | Layer | Technology |
  |-------|------------|
  | API | Spring Boot 3.5 — Google Cloud Run |
  | Web | React 19 + Vite — Vercel |
  | Desktop | JavaFX — distributed via jpackage |
  | Database | PostgreSQL — Supabase | 
  | Auth | Supabase Auth (JWTs) |
  | Payments | Stripe |
  | PDF | JasperReports (migration to OpenHTMLtoPDF + Thymeleaf planned for multi-tenant catalog support) |
  
  ## Repositories
  
  | Repo | Purpose |
  |------|---------|
  | [wfh-billing-api](https://github.com/RyPalm04/wfh-billing-api) | Spring Boot REST API |
  | [wfh-billing-web](https://github.com/RyPalm04/wfh-billing-web) | React web frontend | 
  | [wfh-billing-desktop](https://github.com/RyPalm04/wfh-billing-desktop) | JavaFX desktop app |
  | [wfh-billing](https://github.com/RyPalm04/wfh-billing) | Umbrella — issues and documentation |
  
  ## Data Model
  
  Statement line items are stored as JSONB snapshots in the `data` column of `saved_statements`. Name and price are captured at save time — changes to the catalog do not affect
  existing statements. 
  
  The `servicePackage` object is also stored as a full snapshot rather than a foreign key reference, for the same reason.
  
  For multi-tenant, every table (`saved_statements`, `services`, `merchandise`, `special_charges`, `cash_advances`, `service_packages`) carries a `tenant_id` column. Supabase
  Row Level Security policies enforce isolation at the database level as a second layer.
  
  ## Authentication
  
  **Web app:** Supabase Auth issues JWTs on login. The JWT carries `tenant_id` and `role` claims. The Spring Boot API validates the JWT against Supabase's JWKS endpoint on every
   request and places tenant context in the security context.
   
  **Desktop app:** API key auth (`X-Api-Key` header) maintained as a separate path for the JavaFX client — no Supabase SDK available for JavaFX. To be revisited.
  
  **Roles:** staff, tenant admin, platform admin.
  
  ## Tenant Onboarding Flow
  
  Signup is fully self-service:
  
  1. Funeral home creates an account — name, contact info, admin credentials (Supabase Auth)
  2. Redirected to Stripe hosted checkout for subscription 
  3. Stripe webhook confirms payment — Spring Boot creates tenant record, assigns `tenant_id`, activates account
  4. User lands in the app ready to go 
  
  Subscription status is checked on every authenticated request. Lapsed subscription returns 401.
  
  ## PDF Generation
  
  PDF generation is entirely server-side in `PdfServiceImpl`. The `GET /statements/{id}/pdf` endpoint returns `byte[]` — clients receive PDF bytes regardless of the underlying
  renderer.
  
  **Current:** JasperReports with a fixed JRXML template. Catalog items map positionally to hardcoded field names — works well for a fixed catalog.
  
  **Planned:** Migrate to OpenHTMLtoPDF + Thymeleaf when dynamic tenant catalogs are needed (see #41). HTML/CSS templates handle variable item counts naturally. Migration is
  transparent to all clients.
  
  ## Branching Strategy
  
  feature branches → develop → beta → master

  ## Key Decisions

  - **JSONB snapshots over foreign keys for line items** — statement history is immutable regardless of catalog changes
  - **Server-side PDF** — renderer can be swapped without touching any client
  - **Stripe subscription status as license** — no separate license key infrastructure needed
  - **Self-service tenant onboarding** — Stripe checkout gates activation, no manual provisioning
  - **API key preserved for desktop** — pragmatic short-term decision while web app is the primary client