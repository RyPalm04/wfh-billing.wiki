# Refactoring Work

> Living document — tracks refactoring candidates across all repos, decisions on what to address and what to skip, and rationale.

---

## API (wfh-billing-api)

### High Priority

**StreamSupport Iterable-to-List conversion**
`PdfServiceImpl.java` lines 85–88 — four identical `StreamSupport.stream(...spliterator(), false).toList()` calls for each repository. Extract to a static utility method `IterableUtils.toList(Iterable<T>)`.

**Lombok `@Slf4j`**
Logger declared manually in `StatementController`, `CatalogController`, `PdfServiceImpl`, `SavedStatementServiceImpl`. Replace with Lombok `@Slf4j` annotation to eliminate the boilerplate declaration on each class.

**BigDecimal rounding in `StatementCalculator`**
`.setScale(2, RoundingMode.HALF_UP)` repeated 6 times across lines 25–65. Extract to a private static `scale(BigDecimal)` helper method within the class.

**Catalog models → Java records**
`Service`, `Merchandise`, `SpecialCharge`, `ServicePackage`, `CashAdvance` are all data-only classes with manual getters. Convert to Java records to eliminate boilerplate.

### Medium Priority

**JSON exception handling**
`SavedStatementRowMapper.java` and `SavedStatementServiceImpl.java` both have try-catch blocks wrapping `objectMapper.readValue` / `writeValueAsString` with inconsistent exception wrapping. Consolidate into a `JsonUtils` utility with consistent error handling.

**`validateStatementExists` helper**
`SavedStatementServiceImpl.java` checks row count and throws `IllegalStateException` in two places (lines 131–136 and 191–194). Extract to a private helper method.

### Low Priority / Consider Skipping

**AOP for debug logging** — would eliminate repetitive `LOGGER.debug("method called")` statements but adds significant complexity for a project this size. Likely not worth it.

**Field array mapping loops in `PdfServiceImpl`** — the parallel field name arrays and `Math.min` loop pattern is repeated across services, merchandise, special charges, and cash advances. A refactor here risks introducing bugs in the PDF output. Tackle only if the PDF layer is being rewritten (see #41).

**`Objects.requireNonNullElse` / null check ternaries** — idiomatic Java, not worth abstracting.

---

## Web App (wfh-billing-web)

### High Priority

**`useFetchData` custom hook**
`NewStatement.jsx`, `EditStatement.jsx`, `StatementDetail.jsx`, and `StatementList.jsx` all initialize `loading` / `error` state identically and have the same conditional render pattern. Extract to a `useFetchData` hook.

**Toggle functions**
`toggleService`, `toggleMerchandise`, `toggleSpecialCharge`, `toggleCashAdvance` are defined nearly identically in both `NewStatement.jsx` (lines 153–215) and `EditStatement.jsx` (lines 75–133). Extract to a shared utility or custom hook.

**Update handler functions**
Seven update handler functions (`updateMerchandiseQuantity`, `updateMerchandisePrice`, `updateMerchandiseDescription`, etc.) are duplicated across `NewStatement.jsx` and `EditStatement.jsx`. Extract to a shared utility.

**`<PriceInput>` component**
Every price input has the same `onChange` / `onBlur` pattern calling `sanitizePrice` and `formatPrice`. Extract to a reusable `<PriceInput>` component.

### Medium Priority

**`<DetailRow>` component**
`StatementDetail.jsx` has 19+ repeated `detail-row` div structures. A simple `<DetailRow label={} value={} />` component reduces the repetition significantly.

**`handlePackageChange` logic**
Nearly identical in `NewStatement.jsx` (lines 265–290) and `EditStatement.jsx` (lines 183–208). Extract to a shared utility function or custom hook `usePackageSelection`.

**Date formatting utility**
`StatementList.jsx` line 74 uses `new Date(...).toLocaleString()` inline. Extract to a `formatDate` utility in `/utils/date.js` for consistency as more date formatting is added.

### Low Priority / Consider Skipping

**`useKeyboardShortcuts` hook** — `App.jsx` and `StatementDetail.jsx` both use keyboard event listeners with similar structure. Worth doing if more shortcuts are added, but not critical now.

**Catalog section JSX components** — merchandise, special charges, and cash advance section markup is repeated between `NewStatement` and `EditStatement`. Significant refactor but could meaningfully reduce duplication.

---

## Desktop App (wfh-billing-desktop)

### High Priority

**Shared `ObjectMapper`**
`CatalogClient.java` (lines 25–27) and `StatementClient.java` (lines 34–36) both instantiate identical `ObjectMapper` configurations. Extract to a shared constant in `ApiConfig` or a dedicated `JsonMapperProvider` class.

**`loadServices` / `loadMerchandise` / `loadSpecialCharges` / `loadCashAdvances`**
Four private static methods in `StatementClient.java` (lines 249–305) follow an identical pattern — build an ID map, reset selection, iterate JSON nodes, set fields. Worth consolidating but the field mapping differences between types make a fully generic solution complex. Evaluate on a case-by-case basis.

### Medium Priority

**Client instantiation**
`StatementClient` and `CatalogClient` are instantiated in multiple places (`PdfGenerator`, `StatementContext`, `MainView`, `ServicesController`). Extract to a singleton or simple `ClientFactory` to avoid multiple instances.

### Low Priority / Consider Skipping

**Logger declarations** — standard Java boilerplate, not worth addressing without Lombok.

**Generic `JsonListParser`** — the catalog parsing methods in `CatalogClient` differ enough in constructor args that a truly generic parser would be awkward. Not worth the abstraction.

---

## Decision Log

| Item | Repo | Decision | Rationale |
|------|------|----------|-----------|
| | | | |

---

## Skipped

| Item | Repo | Reason |
|------|------|--------|
| AOP for debug logging | API | Adds complexity disproportionate to project size |
| Field array loops in PdfServiceImpl | API | Risk of PDF regression; revisit if PDF layer is rewritten (#41) |
| Generic JsonListParser | Desktop | Constructor differences make a clean abstraction awkward |
| Logger declarations (desktop) | Desktop | Standard boilerplate; not worth addressing without Lombok |
