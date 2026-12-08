# Scope: SparkyFitness #4045 — Lab Results Changes

Issue: https://github.com/CodeWithCJ/SparkyFitness/issues/4045
Labels: backend, frontend, enhancement · Areas: Web frontend, Database / migrations (mobile is also requested)

The issue asks for three things:

1. **Clean up markers**: merge duplicate lab markers and rename them.
2. **Fasting flag**: mark each result as fasting or not, and show it on the charts.
3. **Filter by date**: pick a date and see every result from that day, on web and mobile.

This scope was written against SparkyFitness `main` as of 2026-12-08. Each part below is independent and can ship as its own PR.

---

## How lab results work today

| Layer | Where | Notes |
|---|---|---|
| DB | `SparkyFitnessServer/db/migrations/20261029120000_create_lab_tables.sql`, `20261031120000_create_lab_reports.sql`, `20261106120000_add_lab_report_client_request_id.sql` | `lab_markers` holds the user's own markers. `lab_results` points at **either** a built-in `marker_key` **or** a `custom_marker_id` (enforced by a CHECK). `lab_reports` groups the results of one import. RLS is `create_checkin_policy` on all three tables. |
| Built-in markers | `shared/src/constants/labMarkers.ts` | About 40 presets. Each has a key, a display name, a unit, a range and `aliases`. They are not stored in the DB. |
| Shared schemas/utils | `shared/src/schemas/api/LabResults.api.zod.ts`, `shared/src/utils/labResults.ts`, `shared/src/utils/labReportImport.ts` | `updateLabResultBodySchema` says: *"The marker of a saved result cannot change"*. `planLabImport` matches scanned rows to a preset, then to an existing custom marker by exact name, and otherwise creates a new marker. |
| Server | `SparkyFitnessServer/routes/v2/labResultRoutes.ts`, `models/labResultRepository.ts`, `services/labReportScanService.ts`, `services/clinicalRecordIngestionService.ts` | Routes: `GET/POST/PUT/DELETE /markers`, `GET /latest`, `GET/POST/PUT/DELETE /entries`, `POST/DELETE /imports`. `GET /entries` already filters by `startDate` and `endDate`. |
| Web | `SparkyFitnessFrontend/src/pages/Labs/{Labs,LabResultDialog,LabImportDialog,LabMarkerChart,labFormat}.tsx`, `hooks/Labs/useLabResults.ts`, `api/Labs/labResultsApi.ts` | The marker list is on the left and the selected marker's chart and history are on the right. The page can delete a marker but cannot rename it. |
| Mobile | `SparkyFitnessMobile/src/screens/{LabResultsScreen,LabResultDetailScreen,LabResultAddScreen,LabReportImportScreen}.tsx`, `components/labs/*`, `hooks/useLabResults.ts`, `services/api/labResultsApi.ts` | Same model as web. |

### Why the duplicates in the issue happen

The import matches names only against the preset `aliases` (for total cholesterol: `cholesterol`, `cholesterol, total`) and then against exact custom-marker names. The name **"F CHOLESTEROL, TOTAL"** matches neither, so the import created a custom marker with that name. A later report printed "Total Cholesterol", which matched the built-in `total_cholesterol`. The result is two markers for the same test.

Merging the markers once is not enough. If the import is not taught the old name, the next report will create the duplicate again (see §1c).

---

## 1. Merge and rename markers

### 1a. Rename

* **Custom markers**: `PUT /markers/:id` with `{ name }` already works, and the unique `(user_id, lower(name))` index blocks name clashes. **This needs UI only.**
  * Web: add a "Rename" item to the selected marker's menu in `Labs.tsx`, with a small dialog. Show the 409/unique-violation error as "a marker with that name exists — merge instead?" and link to merge.
  * Mobile: add a rename action on `LabResultDetailScreen`.
* **Built-in markers**: their names come from the preset or i18n and cannot be changed today. Renaming one would need a per-user override, for example a `lab_marker_overrides(user_id, marker_key, display_name)` table, and every place that displays a name would have to read the override. **Recommendation: defer.** Built-in names are already readable. The unreadable names in the issue are custom markers created by imports.

### 1b. Merge

**API**: `POST /api/v2/lab-results/markers/merge`

```jsonc
{
  "target":  { "marker_key": "total_cholesterol" },          // or { "custom_marker_id": "<uuid>" }
  "sources": [ { "custom_marker_id": "<uuid>" }, ... ],      // 1..N, must not include target
  "dry_run": true                                            // preview only
}
```

The server runs it in one transaction:

1. Check that every custom marker in the request belongs to the user.
2. Run `UPDATE lab_results SET marker_key = $t_key, custom_marker_id = $t_id, updated_by_user_id = $actor, updated_at = now() WHERE user_id = $u AND (<source predicates>)`.
3. Delete the custom markers that were merged away. A built-in source has no row to delete.
4. Record each source name as an alias of the target (see §1c).
5. Return `{ moved: n, deleted_markers: n, unit_conflicts: [...], same_day_pairs: [...] }`. A dry run returns the same counts and changes nothing.

Rules:

* **Units are not converted**, the same as the import. If a source result's unit differs from the target's usual unit, the preview warns about it. The `unit_differs` warning in `labReportImport.ts` already does this.
* Each result keeps its own reference range and `report_id`. Nothing else about the result changes.
* Two results on the same day after a merge are allowed, because the schema allows several per marker per day. The preview lists those pairs so the user can delete the extra one.
* Merging a built-in marker *into* a custom marker should be allowed. It is how a user would "rename" a built-in today.

**UI**

* Web (`Labs.tsx`): add a "Merge markers…" action that opens a dialog. The user picks the target, ticks one or more sources, and sees the dry-run preview (counts and warnings) before confirming. The merge cannot be undone, so the dialog should say so.
* Mobile: put the same flow on `LabResultsScreen` (a multi-select mode, then "Merge into…"). Alternatively, ship web first and add mobile later.

**Optional**: let the user move a single result to another marker by relaxing the "marker cannot change" rule in `updateLabResultBodySchema`. That covers one misfiled result without merging the whole marker. Nice to have, not needed for the issue.

### 1c. Stop duplicates coming back (recommended)

Add a new table:

```sql
CREATE TABLE public.lab_marker_aliases (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES public."user"(id) ON DELETE CASCADE,
  alias TEXT NOT NULL,
  marker_key TEXT,
  custom_marker_id UUID REFERENCES public.lab_markers(id) ON DELETE CASCADE,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  CHECK ((marker_key IS NOT NULL) <> (custom_marker_id IS NOT NULL))
);
CREATE UNIQUE INDEX ON public.lab_marker_aliases(user_id, lower(alias));
```

* A merge writes one alias row for each source name.
* Matching order for imports (`planLabImport` in shared, `matchLabReportResults` in `labReportScanService.ts`, and the FHIR path in `clinicalRecordIngestionService.ts`): **user alias → preset alias → existing custom name → new marker**. The client needs the aliases, so either add `GET /markers/aliases` or include them in `GET /markers`.
* Add an RLS policy (`create_checkin_policy('lab_marker_aliases')`), add the table to the table list in `rls_policies.sql`, and update `db_schema_backup.sql`.
* Optional: let the user see and delete aliases in a marker's settings.

---

## 2. Fasting flag

### Data

Add a migration:

```sql
ALTER TABLE public.lab_results ADD COLUMN IF NOT EXISTS fasting BOOLEAN;   -- NULL = not recorded
ALTER TABLE public.lab_reports ADD COLUMN IF NOT EXISTS fasting BOOLEAN;   -- report-level default
```

The column is **nullable on purpose**. Every existing result is "not recorded", which is different from "not fasting". If the column defaulted to false, five years of history would be wrong.

### API and shared schemas

* Add `fasting: z.boolean().nullable().optional()` to `createLabResultBodySchema`, `updateLabResultBodySchema` and `labResultResponseSchema`. Add it to `mapRowToResult` and to the INSERT and UPDATE in `labResultRepository.ts`.
* Imports: add a report-level `fasting` to `importLabReportBodySchema`, applied to every result, with an optional per-result override.
* `GET /entries`: add an optional `fasting=true|false|unknown` filter. This is optional, because the client can filter on its own.
* Update the Swagger comments in `labResultRoutes.ts` and the `LabResult` component schema in `config/swagger.ts`.
* AI scan (phase 2): add an optional `fasting` to `labReportExtractionSchema` and the prompt. Many reports print "Fasting: Y/N" or prefix names with "F". The import screen pre-fills the flag from it, and the user confirms.

### UI

* **Input**: the issue asks for a checkbox, but a checkbox cannot show "not recorded". Use a 3-way control (Not recorded / Fasting / Not fasting) in the web `LabResultDialog` and on mobile `LabResultAddScreen`. If a checkbox is preferred, leave the value null until the user touches it.
* **Import**: add one "Taken fasting?" control per report in `LabImportDialog` and on `LabReportImportScreen`.
* **Charts** (`LabMarkerChart.tsx` on web, `LabHistoryChart.tsx` on mobile): **color or shape the points** by fasting state and add a legend. Also add a filter chip row (All · Fasting · Not fasting). **Recommendation:** colored points plus the filter instead of two separate graphs. The filter gives a fasting-only graph without duplicating the chart code. Use the dataviz palette so it is not colour alone; a filled marker vs a hollow marker also works.
* **History lists**: show a small "F" or "Fasting" badge on rows (web history table, mobile detail list).

### Note

The built-in `fasting_glucose` marker has `glucose` among its aliases, so a non-fasting glucose result imports as "Fasting Glucose". With a per-result flag, the cleaner model is a neutral `glucose` marker plus the flag. Changing that means renaming or migrating a built-in key, so it is **out of scope**. It is a follow-up for the maintainers to decide.

---

## 3. Filter by date

### Backend

None is required. `GET /entries?startDate=D&endDate=D` already returns every result for a day.

Optional: add `GET /api/v2/lab-results/dates`, which returns `[{ entry_date, count, lab_names[] }]` so the date picker can mark the days that have results without fetching every entry. One indexed query on `idx_lab_results_user_date`.

### Web (`Labs.tsx`)

* Add a "By marker | By date" toggle at the top of the page.
* The "By date" view has a date picker that highlights days with results (or a simple list of dates, newest first). Below it is a table of every result for the selected day: marker name, value, unit, reference range, status badge (`labResultStatus`), the fasting badge if §2 has shipped, and the lab name.
* Clicking a row opens the existing `LabResultDialog` to edit the result. A "View trend" link jumps to that marker in the "By marker" view.

### Mobile

* Add a date selector on `LabResultsScreen` (a chip row of dates that have results, plus a calendar), or add a `LabResultsByDateScreen` and register it in `navigation/types` and `safeScreens`.
* Show the same row content as web, reusing `LabStatusBadge` and `LabRangeBar`.

---

## Work breakdown and estimates

Rough estimates in developer-days, including tests and i18n keys. Each PR goes in its own conventional commit (release-please).

| PR | Contents | Backend | Web | Mobile | Est. |
|---|---|---|---|---|---|
| **A. Filter by date** | §3, optionally with `/dates` | 0–0.5 | 1 | 1–1.5 | **2–3 d** |
| **B. Fasting flag** | §2 without the AI scan | 1 (migration, schemas, repo, swagger, tests) | 1.5 (dialog, import, chart, badge) | 1.5 | **4 d** |
| **C. Rename custom + merge + aliases** | §1a (custom), §1b, §1c | 2–2.5 (merge transaction, dry run, alias table + RLS, matching in 3 places) | 1.5 (rename + merge dialog with preview) | 1–1.5 (rename; merge can follow later) | **5–6 d** |
| D. (later) | Built-in rename overrides, moving a single result, AI fasting extraction, glucose marker cleanup | — | — | — | 2–4 d |

Suggested order: **A → C → B**. A is the smallest and unblocks mobile use. C fixes the data the other views depend on. B adds a new dimension on top of clean data.

### Tests to add or extend

* Server: `tests/labResultRoutes.test.ts`, `tests/labResultSchemas.test.ts`, `tests/labReportImport.integration.test.ts` (an alias match during import), `tests/rlsPermissionMatrix.integration.test.ts` (the new aliases table), and a new `labMarkerMerge.integration.test.ts`. The merge tests should cover: moving built-in and custom sources, deleting the merged markers, a rollback when a marker belongs to someone else, the dry run changing nothing, and unit conflicts being reported.
* Shared: the `planLabImport` alias order, and the `fasting` field passing through the create, update and import schemas.
* Web: `tests/pages/Labs/Labs.test.tsx` (the date view, rename, merge dialog) and `LabImportDialog.test.tsx` (the fasting control).
* Mobile: `__tests__/screens/LabResultsScreen.test.tsx`, `LabResultAddScreen.test.tsx`, `LabReportImportScreen.test.tsx`, and `__tests__/utils/labResults.test.ts`.

### Open questions for the maintainer or the issue author

1. Is renaming built-in markers needed, or are rename for custom markers plus merge enough? (This scope assumes the latter.)
2. Should a merge be undoable? A merge log table would be needed to undo one; this scope assumes it cannot be undone and the dialog asks for confirmation.
3. Should the fasting flag be set per report, per result, or both? (This scope assumes both: the report sets a default and each result can override it.)
4. Is `fasting_glucose` vs a neutral `glucose` marker worth fixing alongside the flag?
5. The author offered a test user with mock data. Ask for an export that has the "F CHOLESTEROL, TOTAL" / "Total Cholesterol" duplicate, to use as a merge fixture.
