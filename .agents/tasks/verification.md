# Verification note — Departures/Timeline UI changes

First iteration (no `review.json` present). Implemented all four requested changes
per `.agents/tasks/plan.md`. Nothing committed — all changes left in the working tree.

## Commands run (from `budapest-transit-monitor-2/frontend`)

### 1. Type-check + production build

```
npm run build        # runs: tsc -b && vite build
```

Result: PASS. `tsc -b` reported no type errors; `vite build` completed:

```
✓ 134 modules transformed.
dist/assets/index-*.css   30.31 kB
dist/assets/index-*.js   360.16 kB
✓ built in ~1.0s
Exit Code: 0
```

### 2. Test suite (single run, vitest)

```
npm test             # runs: vitest run
```

Result: PASS.

```
Test Files  13 passed (13)
     Tests  82 passed (82)
Exit Code: 0
```

Relevant files:
- `src/components/DeparturesPanel.test.tsx` — 10 tests pass (selection callback +
  toggle-off, `aria-selected` highlight, past rows muted `text-slate-400`, rush =
  `text-yellow-500`, late = `text-red-600`).
- `src/components/ArrivalTimeline.test.tsx` — 12 tests pass (selected departure
  drives the current/head node's time; late→red; rush→yellow; no-selection
  fallback keeps node time + `text-slate-600`).
- `src/components/Dashboard.test.tsx` — 5 tests pass (end-to-end: pick line+stop,
  click a departure, timeline head shows the clicked departure's time colored by
  delay; changing the stop clears the selection and reverts the timeline).
- `src/lib/colors.test.ts` — 6 tests pass (pre-existing; `delayColorClass` is also
  exercised indirectly and gated by the build).

Note: a pre-existing `act(...)` warning is emitted by `ProblematicRoutesList.test.tsx`
during its interval re-poll test. It is unrelated to these changes and the test
passes.

### 3. Lint

```
npm run lint         # runs: eslint .
```

Result: PASS (exit 0). 0 errors, 7 warnings — all `react-refresh/only-export-components`.
These are pre-existing project style warnings (also present on PredictionPanel and
ProblematicRoutesList, which were untouched). DeparturesPanel already exported
module-level helpers before this change; the new `isPast` export follows the same
established pattern. No new error-level findings were introduced.

## Change summary

1. Smaller scrollable departures box — `DeparturesPanel`'s list is now
   `max-h-56 ... overflow-y-auto rounded-md border border-slate-200`.
2. Past departures grayed — `isPast(departure, now)` uses the realtime `expected`
   time vs. injectable `now` (default `Date.now()`); past rows mute clock + delay
   to `text-slate-400`.
3. Selectable departures driving the timeline — selection state lifted to
   `Dashboard` (`selectedDeparture`), passed into `DeparturesPanel`
   (controlled, `role="listbox"`/`option`, `aria-selected`, toggle-off on
   re-click) and `ArrivalTimeline` (colors/relabels the current head node; falls
   back to the next-trip default when nothing is selected). Selection resets when
   the route or stop changes.
4. Delay/rush coloring on the timeline — shared `delayColorClass` in
   `src/lib/colors.ts` (late `>0` → `text-red-600`, rush `<0` → `text-yellow-500`,
   on-time → default). Used by both panels; replaced DeparturesPanel's old private
   emerald `delayTone`.

Backend-limitation note (from the plan): `/api/timeline` cannot be re-anchored on an
arbitrary trip from the frontend and `TimelineNode` carries no trip id/delay, so the
selected departure drives the timeline's **presentation** (head node time + color),
not a re-fetch. Documented here so the reviewer understands why the timeline fetch is
unchanged.
