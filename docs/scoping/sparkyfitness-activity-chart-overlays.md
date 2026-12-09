# Scope: Garmin-style chart overlays on SparkyFitness activities

Related: Jerrys-modz/SparkyFitness-jm PR #480 (custom charts on mobile: create/edit/view saved custom reports, pin them to the Dashboard, smoothing, reorder).
Areas: Mobile (main), Web (parity), Shared utils. No backend or DB change is needed for the core feature.

**The ask:** when looking at a run, let the user lay one metric over another on the same chart, the way Garmin Connect does. For example, heart rate over pace, or elevation behind pace. Press and hold on the chart to read every value at that moment.

This scope was written against PR #480's head (`f85bca2`), which is based on SparkyFitness `main` after #4019, as of 2026-12-09.

---

## What Garmin Connect does (the target)

From the Garmin Connect activity "Stats → Charts" view:

1. Each metric has its own chart: pace, heart rate, elevation, cadence, power, and others.
2. Each chart has an **overlay** picker. Picking a second metric draws it on the same time axis with its own scale on the right, in a second colour.
3. **The x axis is time or distance**, chosen once for the whole page.
4. **Scrubbing** (press and drag) shows a crosshair. The values at that point show for every chart, and a dot moves along the route map.
5. Pace is drawn with **faster at the top**.

Items 1–3 are the core ask. Items 4–5 are what make it feel like Garmin. They are listed separately below so they can ship later.

---

## What SparkyFitness has today

### The data is already there

Each workout's track is stored as one row in `exercise_entry_gps_points` (one JSON array per workout). Each point can carry:

| Field | Meaning | Filled by |
|---|---|---|
| `t` | ISO instant | all sources |
| `lat`, `lon` | position | outdoor sessions |
| `alt` | metres | Garmin (`directElevation`), FIT import, HealthKit / Health Connect, Zepp, in-app recording |
| `speed` | m/s | Garmin, FIT, HealthKit / Health Connect, Zepp, in-app |
| `hr` | bpm | Garmin, FIT, HealthKit / Health Connect, Zepp, watch |
| `cad` | cadence | Garmin (`directRunCadence` / `cadence`), FIT, Zepp, HealthKit / Health Connect |
| `power` | watts | Garmin, FIT, Zepp, HealthKit / Health Connect (when present) |
| `dist` | cumulative metres | most sources |

Mobile reads it through `useWorkoutRoute` → `GET /api/generic-health/workout-gps/:id` (`WorkoutGpsPoint` in `SparkyFitnessMobile/src/types/healthRecords.ts`).

Fallbacks already exist for sessions with no track: heart rate from the day's stored samples (`buildWorkoutHeartRateSeries`) and pace from `GET /api/exercise-entries/:id/distance-series`.

Strava: `stravaTelemetryExtractors.ts` stores summaries and laps, and its comments say that streams (`/activities/{id}/streams`) are not fetched. Strava activities will therefore only get overlays once streams are imported. That is **out of scope** here; see "Later".

### Mobile (`SparkyFitnessMobile`)

* `screens/CardioSessionScreen.tsx` is the run detail screen. It shows stats, a route map (`RouteMap` → `RouteTileMap` / `RouteLine`), `PaceChart`, `HeartRateChart`, `HeartRateZones` and `SplitsTable`.
* `hooks/useCardioSessionDetail.ts` loads the track, the distance series, the HR fallback and the zones.
* `components/exerciseStats/HeartRateChart.tsx` and `PaceChart.tsx` are separate, single-series `victory-native` `CartesianChart`s. Each is downsampled to 600 points, with x in minutes.
* **Elevation, cadence and power are not charted on mobile at all**, even though the track carries them.
* There is no time/distance toggle and no press-and-hold readout on these charts.

### What PR #480 adds that this can reuse

* `components/reports/CustomReportChart.tsx` already draws **several series on one axis with a left and a right scale**, as line, smoothed line, area, bars or dots, with press-and-hold through `ChartTouchOverlay`.
* `utils/customReportChart.ts` (`buildCustomReportChartPlan`) splits series between the left and right axes and works out each axis's scale.
* `constants/customReportPalette.ts` has an 8-colour palette that reads on light and dark themes and matches the web.
* There is smoothing (the report editor's smoothing option) and `appPreferencesStore` is used for pinned charts.

CustomReportChart is built for **date buckets** (days/weeks), not seconds within a session, so it cannot be dropped in as is. However, its dual-axis plan, its palette and its touch overlay are exactly what an overlay chart needs. The plan is to **extract those parts and share them**, not copy them.

### Web (`SparkyFitnessFrontend`)

* `pages/Reports/ActivityReportVisualizer.tsx` already has a **Time of day / Duration / Distance** x-axis toggle and separate Pace, Heart rate, Cadence, Elevation and HR-zone charts (`components/ExerciseCharts/Activity*Chart.tsx`, Recharts, each inside `ZoomableChart`).
* `utils/activityReportUtil.ts` turns the track (`processGpsPointsToChartData`) or Garmin's `activityDetailMetrics` (`processChartData`) into one `ChartDataPoint[]` with `timestamp, activityDuration, distance, speed, pace, heartRate, runCadence, elevation`. It has no power field.
* There is no overlay and no shared crosshair.

So web is ahead on chart types and the x-axis toggle. Mobile is ahead on nothing here. **Mobile is where the work is.**

---

## Proposed design

### 1. One aligned stream model (shared)

Add `shared/src/utils/activityStreams.ts`:

```ts
export type ActivityStreamMetric =
  | 'pace' | 'speed' | 'heartRate' | 'elevation' | 'cadence' | 'power';

export interface ActivityStreamPoint {
  elapsedSeconds: number;      // from the first point; pauses removed (see below)
  distanceMeters: number | null;
  pace: number | null;         // seconds per km (unit applied at draw time)
  speed: number | null;        // m/s
  heartRate: number | null;
  elevation: number | null;    // metres
  cadence: number | null;      // steps or revolutions per minute
  power: number | null;        // watts
}

export function buildActivityStreams(points, opts): {
  points: ActivityStreamPoint[];
  available: ActivityStreamMetric[];   // metrics with enough non-null values to chart
};
```

Why shared: web's `processGpsPointsToChartData` and mobile's `paceSeriesFromTrack` / `gpsHeartRateSeries` each do part of this today. One function means both apps show the same numbers, and it is easy to unit test.

Rules it must follow:

* **Gaps, not zeros.** A missing value is `null`, so the line breaks instead of dropping to 0. (PR #480 follows the same rule for buckets.)
* **Pauses.** Any gap between points longer than ~10 s, or a run of zero speed, is treated as a pause: elapsed time does not advance, and the line breaks.
* **Pace noise.** Derive pace from `speed` when present, otherwise from `dist`/time over a short rolling window. Clamp absurd values (e.g. slower than 30 min/km = standing still, shown as a gap). Reuse `filterGpsTrackOutliers` from shared.
* **Cadence units.** The FIT importer already doubles one-leg cadence to steps/min for running, walking and hiking (`DOUBLED_CADENCE_SPORTS` in `fitActivityTransform.ts`). The Garmin extractor prefers `directDoubleCadence`. Zepp and HealthKit / Health Connect have not been checked. Confirm that each source stores total steps/min for running and rpm for cycling, and normalise any source that does not.
* **Downsampling** to ~600 points (as `HeartRateChart` does now), keeping min and max in each bucket so peaks survive (largest-triangle or min/max decimation, not every n-th point).
* **Fallbacks:** when there is no track, build what is possible from the HR samples and the distance series, so indoor sessions still get HR + pace overlay.

### 2. Mobile: one `ActivityMetricChart` with an overlay

New `components/exerciseStats/ActivityMetricChart.tsx`:

* Props: `streams`, `primary: ActivityStreamMetric`, `overlay: ActivityStreamMetric | null`, `xAxis: 'time' | 'distance'`, plus the shared crosshair (see §3).
* Draws the primary metric as an area or line on the left axis in its own colour and the overlay as a line on the right axis in a contrasting colour, with a two-item legend above the chart.
* Header row: the metric name with its average / max, and an **"Overlay" chip** that opens a small sheet listing every other metric in `streams.available`, plus "None".
* **Pace axis inverted** (faster = higher) on whichever side it sits.
* Elevation is drawn as a filled area so that, when it is the overlay, it reads as a backdrop behind pace or heart rate, as on Garmin.
* Reuse: the left/right axis split and nice-scale logic extracted from `utils/customReportChart.ts`, `ChartTouchOverlay`, `chartFormatting` (fonts, tick formatting), `LineSeriesMark`, and the PR #480 palette. Each metric gets a fixed colour: heart rate keeps `--color-heart-rate`, pace keeps the current `PaceChart` colour, and the others come from the palette.

Then on `CardioSessionScreen`:

* Replace `PaceChart` and `HeartRateChart` with one `ActivityMetricChart` per available metric: **Pace, Heart rate, Elevation, Cadence, Power**. A metric that the session lacks is not shown at all (no empty cards).
* Add a **Time | Distance** segmented control above the charts (distance only when the session has distance).
* Default overlays: none, so the screen looks like today plus the new charts. The user's overlay choice per primary metric is remembered in `appPreferencesStore` (e.g. `activityChartOverlays: { pace: 'heartRate', … }`), so set "heart rate over pace" once and every run shows it.
* `RunSummaryScreen` (after recording a run) uses `PaceChart` too. Switch it to the new chart in the same PR, or leave it for a follow-up.
* Keep `PaceChart` / `HeartRateChart` exported until nothing uses them, then delete them.

### 3. Scrub-sync and map dot (the Garmin feel)

* A small `ActivityScrubContext` on `CardioSessionScreen` holds the scrubbed `elapsedSeconds` (or null).
* Press and drag on any chart sets it. Every chart draws a vertical line at that x and shows its value(s) in its header in place of the average. Letting go clears it.
* `RouteTileMap` gets an optional `highlight?: { lat, lon }` prop and draws a dot there. (It already draws start/end markers through `markers`.) `RouteLine`, the fallback without tiles, does the same on its SVG.
* Performance: update the scrub value through a Reanimated shared value or throttle to one update per animation frame. Re-rendering five Skia charts and a map on every touch move will stutter on older Android phones.
* Charts sit in a `ScrollView`. The long-press activation that `ChartTouchOverlay` already uses keeps vertical scrolling working, so scrubbing starts only after a short hold.

### 4. Web parity

Lower priority, because web already has the separate charts and the x-axis toggle.

* Move `processGpsPointsToChartData` onto `buildActivityStreams` (adds power, consistent pauses and pace smoothing).
* Add the same "Overlay" select to each `Activity*Chart` header: a second `<YAxis yAxisId="right" orientation="right">` and a second `<Line>`/`<Area>` in Recharts. The overlay choice is stored in user preferences or `localStorage`.
* Shared crosshair: Recharts supports `syncId` on charts, which syncs tooltips across charts with one prop. A map dot on `ActivityReportMap` is optional.

### 5. Relationship to custom reports (PR #480)

Custom reports chart **daily or weekly totals** across weeks or months (e.g. weekly distance vs resting HR). Overlays are **seconds within one session**. They are different features, and this one should not be bolted into the custom report editor.

They share three things, and the first PR should extract them so both use one copy:

1. The dual-axis plan and scale (`buildCustomReportChartPlan` → a generic `buildDualAxisPlan`).
2. The palette.
3. The press-and-hold overlay (already shared in `ChartTouchOverlay`).

**This should land after PR #480 merges**, because it builds on those files. If #480 is still open when work starts, branch from it.

A natural follow-up that does connect them: a custom report metric such as "average HR at a given pace" across runs. That is out of scope here.

---

## Work breakdown and estimates

Rough estimates in developer-days, including tests and i18n keys. One conventional commit per PR (release-please).

| PR | Contents | Shared | Mobile | Web | Est. |
|---|---|---|---|---|---|
| **A. Streams + new metric charts** | §1, and on mobile the Elevation, Cadence and Power charts plus the Time/Distance toggle (no overlay yet). Extract the dual-axis plan from #480. | 1–1.5 (incl. cadence units, pause and pace-noise rules, tests) | 1.5–2 | — | **3–3.5 d** |
| **B. Overlay** | §2: the overlay chip and sheet, the right axis, inverted pace, remembered choice | — | 1.5–2 | — | **1.5–2 d** |
| **C. Scrub-sync + map dot** | §3 | — | 2–2.5 (the touch performance work is most of it) | — | **2–2.5 d** |
| **D. Web parity** | §4: streams util, overlay select, `syncId` | 0.5 | — | 1.5–2 | **2–2.5 d** |
| E. (later) | Strava streams import; lap/split shading behind charts; HR-zone colouring of the HR line; more metrics (ground contact time, vertical oscillation, stride length, grade, temperature), which need new fields on the track | — | — | — | 3–5 d |

Suggested order: **A → B → C → D**. A alone is already visible value (mobile gets three charts it lacks). B is the feature that was asked for. C is what makes it feel like Garmin. D is parity.

### Tests to add or extend

* Shared: `buildActivityStreams`: gaps stay null; pauses do not advance time; pace from speed vs from distance; outlier clamp; cadence normalisation per source; decimation keeps peaks; the `available` list; the no-track fallback.
* Mobile:
  * `__tests__/components/ActivityMetricChart.test.tsx`: overlay sheet lists only available metrics; picking one adds a right axis and a legend item; pace axis inverted.
  * `__tests__/screens/CardioSessionScreen.test.tsx`: charts for missing metrics are hidden; the time/distance toggle hides distance when there is none; the remembered overlay is applied.
  * `__tests__/utils/customReportChart.test.ts` keeps passing after the axis-plan extraction.
* Web: `tests/pages/Reports/ActivityReportVisualizer*.test.tsx` (overlay select, power chart) and the `activityReportUtil` tests moved onto the shared util.

### Risks

* **Cadence units** for Zepp and HealthKit / Health Connect have not been checked (see §1). If they are wrong, the chart shows half or double cadence.
* **Touch performance** of the scrub on long runs with five charts and a map (§3).
* **Old rows**: tracks stored before `cad`/`power` were captured will simply not show those charts. A Garmin re-sync or backfill fills them. No migration is needed.

### Open questions

1. Is per-metric charts plus one overlay each enough, or should a single chart take 3+ metrics? Garmin allows one overlay per chart; this scope assumes the same.
2. Should the overlay choice be remembered per sport (run vs ride: pace vs speed, power is more useful for rides)? This scope assumes per primary metric only; per sport is a small add.
3. Should the x axis default to time or distance for runs? Garmin defaults to time; this scope does the same.
4. Is Strava streams import (E) wanted soon? Without it, Strava-only users will see no new charts.
