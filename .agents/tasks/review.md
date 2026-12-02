# Selectable departures with grayed-past rows and delay/rush-colored timeline

The change makes the departures list a compact scrollable box, grays out past departures so they read as inactive, lets the user pick a departure, and drives the arrival timeline's head node from that selection with delay/rush coloring (late=red, rush/early=yellow). Selection state is lifted into `Dashboard` and threaded into both `DeparturesPanel` (controlled, toggle-off on re-click) and `ArrivalTimeline`. Because `/api/timeline` cannot be re-anchored on an arbitrary trip from the frontend and `TimelineNode` carries no trip id or delay, the selected departure drives only the timeline head node's *presentation* (time label + color), not a re-fetch — a documented, deliberate scope limit for a frontend-only task.

Watch for: nothing blocking. The timeline-presentation-only coupling (confirmed) is a conscious trade-off the plan calls out; the delay/rush palette replaces the old emerald `delayTone` with yellow per the explicit request (confirmed).

**Verdict**: APPROVED

## High-level view

The four requested behaviors all land. The departures list container became `max-h-56 ... overflow-y-auto rounded-md border`, giving the compact scrollable box. Past rows mute clock and delay to `text-slate-400` based on `isPast(departure, now)` where `now` is an injectable prop defaulting to `Date.now()`, computed off the realtime `expected` time, which matches the app's realtime emphasis. Selection is lifted to `Dashboard` as `selectedDeparture`, passed controlled into `DeparturesPanel` (ARIA listbox/option, `aria-selected`, re-click clears to `null`) and into `ArrivalTimeline`, mirroring the app's existing `LocalLinesList` selectable pattern.

The timeline colors the current (head) node's time with a shared `delayColorClass` helper now centralized in `src/lib/colors.ts`: `>0`→red, `<0`→yellow, `0`→default slate. Both panels consume that one helper, so the palette can't drift. The timeline fetch stays keyed on route+stop only; the selected departure overrides the head node's label and color in presentation, which is the correct scope given the backend contract.

Selection is reset whenever the line or stop changes, so a stale trip can never color a different stop's timeline. `handleLineChange` clears it only when the route id actually changes; `handleStopChange` clears it unconditionally. TypeScript types are consistent across the new props (`selectedDeparture: Departure | null`, `onSelectDeparture`, optional `now`, optional `selectedDeparture?` on the timeline). The three test files genuinely exercise the new behavior rather than just rendering it.

<details>
<summary>Issues (0)</summary>

No blocking or actionable findings. The timeline-presentation-only coupling and the emerald→yellow palette swap are both deliberate, plan-documented decisions and are not defects.

</details>

<details>
<summary>Details</summary>

### Scrollable compact departures box

The list container is now `<ol role="listbox" aria-label="Upcoming departures" className="max-h-56 divide-y divide-slate-100 overflow-y-auto rounded-md border border-slate-200">` (confirmed). `max-h-56` is intentionally shorter than `LocalLinesList`'s `max-h-64` to deliver the "smaller box" the request asked for, and `overflow-y-auto` makes it scroll once the content exceeds that height. This satisfies the first requirement directly.

### Past departures as inactive gray

`isPast(departure, now)` compares `new Date(departure.expected).getTime()` against `now`, treating an unparseable timestamp as not-past so a bad row stays interactive rather than silently disappearing from reach (confirmed). Using `expected` (realtime-adjusted) rather than `scheduled` keeps the past/future boundary consistent with the delay the rest of the UI already shows. A past row forces both the clock and the delay text to `text-slate-400`, overriding the semantic delay color so the whole row reads as inactive and is visually distinct from upcoming rows. `now` defaults to `Date.now()` and is injectable, which is what lets the tests pin the boundary deterministically.

### Selection lifted to Dashboard, controlled panel

Selection state lives in `Dashboard` as `selectedDeparture` and flows down to `DeparturesPanel` (`selectedDeparture` + `onSelectDeparture`) and `ArrivalTimeline` (`selectedDeparture`), mirroring the established `LocalLinesList` pattern (confirmed). The row is a `<li role="option" aria-selected={isSelected}>` wrapping a `<button>` whose click calls `onSelect(isSelected ? null : departure)`, so clicking the selected row toggles it off. The selected row adds `bg-slate-100 font-semibold` for a clear highlight.

Reset handling is the subtle part and it is handled correctly. `handleLineChange` clears the departure only when `line?.route_id !== selectedLine?.route_id`, and `handleStopChange` clears it on every stop change. Because `RouteSelector`'s stop list calls `onSelect(stop)` on click without its own toggle, re-clicking the same stop still routes through `handleStopChange` and clears the selection — which is exactly what the Dashboard "clears selection when the stop changes" test relies on.

### Timeline head driven by selection, with next-trip fallback

```
no selection:   head node time = node.expected_arrival,     color = text-slate-600
with selection: head node time = selectedDeparture.expected, color = delayColorClass(delay_min)
non-head nodes: always node.expected_arrival / text-slate-600
```

`TimelineRow` computes `usesSelection = node.is_current && selectedDeparture != null` and swaps both the time source and the color class only for the current node (confirmed). When nothing is selected it keeps the original next-trip behavior unchanged. The route+stop timeline query is untouched, so this is a presentation override, not a re-fetch — the documented consequence of the backend contract (`/api/timeline` has no trip parameter; `TimelineNode` has no trip id or delay). This is the right call for a frontend-only task and is clearly flagged in both the plan and the verification note.

### Shared delay/rush palette

`delayColorClass(delayMin)` returns `text-red-600` for `>0` (late), `text-yellow-500` for `<0` (rush/early), and `text-slate-500` for on-time, and now lives in `src/lib/colors.ts` as the single source consumed by both panels (confirmed). This replaces `DeparturesPanel`'s old private emerald `delayTone`; the emerald→yellow change for rush is the explicit user request, not a regression. Centralizing it means the departures list and the timeline cannot diverge on what "late" or "rush" looks like.

### Test coverage

`DeparturesPanel.test.tsx` drives selection via `userEvent.click` and asserts the callback fires with the `Departure` and then with `null` on re-click, asserts `aria-selected` on the right option, asserts a past row's `+2 min` carries `text-slate-400` while a future row's carries `text-red-600`, and asserts rush=`text-yellow-500` / late=`text-red-600`. `ArrivalTimeline.test.tsx` asserts the selected departure's time replaces the head node's time, that late→red and rush→yellow apply to the head time element, and that the no-selection path keeps the node's own time in `text-slate-600`. `Dashboard.test.tsx` runs the end-to-end flow: select line+stop, click a departure, assert the timeline head shows the clicked departure's time colored red, and assert re-selecting the stop reverts the head to the node's own time in the default color. The coverage maps to each behavioral claim rather than only rendering the components.

Not tested: an explicit assertion that the head node's time is colored `text-slate-500` for an exactly-on-time selected departure (`delay_min === 0`) on the timeline. The branch is exercised indirectly (the no-selection fallback and the departures-list on-time path), and the build gates the type correctness, so this is a minor gap, not a blocker.

### Verification evidence

The verification note records `npm run build` (tsc -b + vite build) passing with exit 0, `npm test` passing 82/82 across 13 files with exit 0, and `npm run lint` passing with 0 errors and 7 pre-existing `react-refresh/only-export-components` warnings unrelated to this change. The evidence is specific (per-file test counts, the exact assertion classes) and credible; per task instructions the suites were not re-run. No spot-check was warranted — the evidence leaves no specific articulable doubt.

</details>

<details>
<summary>File map</summary>

- `src/lib/colors.ts` — added shared `delayColorClass` semantic helper (late=red, rush=yellow, on-time=slate).
- `src/components/DeparturesPanel.tsx` — scrollable `max-h-56` listbox, controlled selectable rows with `aria-selected` + toggle-off, `isPast` graying, uses `delayColorClass`.
- `src/components/ArrivalTimeline.tsx` — optional `selectedDeparture` prop drives the current node's time + delay/rush color; fallback unchanged.
- `src/components/Dashboard.tsx` — lifted `selectedDeparture` state; resets on line/stop change; wires both panels.
- `src/components/DeparturesPanel.test.tsx` / `ArrivalTimeline.test.tsx` / `Dashboard.test.tsx` — tests for selection, past-graying, delay/rush color, and the end-to-end flow.

No committed baseline exists (fresh repo, no commits), so there is no `git diff`; the review is against the working-tree files and the plan's confirmed base facts.

</details>
