# Requirements Document

## Introduction

The Prediction panel currently shows a single-segment micro-estimate (for example
"2.2 min / Scheduled 2 min / +0.2 min slower than scheduled") that is too granular and
abstract for a rider deciding whether to leave now. This feature redesigns
`PredictionPanel` into three stacked, rider-oriented blocks:

1. **Next ride** — leads with the next departure for the selected line and stop, showing
   time-until-departure and the live delay.
2. **Journey estimate** — shows the expected journey duration from the selected stop to a
   user-chosen downstream destination stop on the active direction.
3. **Reliability** — reframes the weather- and delay-adjusted prediction in plain language
   with a data-source trust indicator.

All data is read through the existing backend API (GTFS schedule, realtime delays, weather).
The default implementation is frontend-only. Any backend change is gated behind an explicit
user-approval step (Requirement 6). The redesign preserves every existing graceful state and
must not disturb the in-progress `arrival-timeline-selection-update` spec or the running
backend.

User decisions already finalized for this spec:
- The journey estimate targets a **user-picked destination stop** downstream of the selected stop.
- The design phase decides the frontend/backend split by impact, **defaulting to frontend-only**,
  flagging any backend change for approval first.
- The panel **leads with the next ride and its live delay**.

## Glossary

- **PredictionPanel**: The React/TypeScript component (`frontend/src/components/PredictionPanel.tsx`)
  rendered in the Dashboard's "Choose a route" section that this feature redesigns.
- **Dashboard**: The top-level layout component (`frontend/src/components/Dashboard.tsx`) that owns
  lifted selection state (`selectedLine`, `selectedStop`, `selectedDeparture`) and passes it to panels.
- **Selected_Line**: The line (`route_id`) currently chosen in the RouteSelector.
- **Selected_Stop**: The stop (`stop_id`) currently chosen in the RouteSelector, scoped to the active direction.
- **Selected_Destination**: A downstream destination stop (`stop_id`) the user picks for the journey estimate;
  null when no destination is chosen.
- **Active_Direction**: The RouteSelector's currently active travel direction, whose ordered stop list
  (start to end, deduplicated) scopes both the stop selector and the destination selector.
- **Next_Ride_Block**: The first stacked block of PredictionPanel, showing the next upcoming departure's
  time-until and live delay.
- **Journey_Estimate_Block**: The second stacked block, showing the current-to-destination journey duration.
- **Reliability_Block**: The third stacked block, showing the plain-language reliability verdict.
- **Destination_Selector**: The control that lets the user pick Selected_Destination from downstream stops.
- **PredictionText**: A new pure (non-React) helper module (`frontend/src/lib/predictionText.ts`) providing
  deterministic plain-language formatting and verdict functions.
- **Data_Status**: The `{ source, fetched_at, stale }` object the API client exposes as `.status` on every
  response, where `source` is `"realtime"` or `"mock"`.
- **Data_Status_Badge**: The existing `DataStatusBadge` component and its vocabulary — realtime = "Real-time data"
  (green), mock = "Mock data" (orange), unavailable/null = "Data unavailable" (slate), with "(stale)" appended
  when stale.
- **Departure**: An `/api/departures` item `{ trip_id, scheduled, delay_min, expected }`.
- **Timeline_Node**: An `/api/timeline` item `{ stop_id, name, stop_sequence, expected_arrival, is_current }`,
  returned with the current stop first (is_current true) then downstream by increasing stop_sequence.
- **Prediction**: An `/api/predict` payload `{ expected_travel_min, scheduled_travel_min, adjustment_min,
  weather_used, available }` for the single segment selected-stop to next-stop.
- **Upcoming_Departure**: The first Departure in backend order whose realtime-adjusted `expected` time is not
  in the past relative to "now".

## Requirements

### Requirement 1: Lead with the next ride

**User Story:** As a rider, I want the panel to lead with the next ride and its live delay, so that I can
immediately see when the next vehicle leaves and whether it is running late.

#### Acceptance Criteria

1. WHEN a Selected_Line and a Selected_Stop are both chosen, THE PredictionPanel SHALL render the Next_Ride_Block
   as the first block, showing the Upcoming_Departure's time-until-departure and its live delay.
2. WHERE departures are available for the Selected_Line and Selected_Stop, THE Next_Ride_Block SHALL identify the
   Upcoming_Departure as the first departure in backend order whose realtime-adjusted expected time is not in the past.
3. THE Next_Ride_Block SHALL color the live delay using the existing delay color mapping where a positive delay is
   red, a negative delay is yellow, and a zero delay is slate.
4. IF no upcoming departure exists for the Selected_Line and Selected_Stop, THEN THE Next_Ride_Block SHALL show a
   "no upcoming departures" state instead of a departure.

### Requirement 2: Journey estimate to a chosen destination

**User Story:** As a rider, I want to pick a destination stop and see the expected journey duration, so that I can
estimate my total trip time, not just the next segment.

#### Acceptance Criteria

1. WHILE a Selected_Line and a Selected_Stop are chosen, THE Destination_Selector SHALL offer only stops that are
   downstream of the Selected_Stop on the Active_Direction, excluding the Selected_Stop and all stops before it.
2. WHEN a Selected_Destination is chosen, THE Journey_Estimate_Block SHALL compute the journey duration as the
   difference between the destination Timeline_Node's expected_arrival and the origin Timeline_Node's expected_arrival,
   using the two-argument timeline call `api.timeline(routeId, stopId)`.
3. WHEN the Journey_Estimate_Block computes a journey duration, THE Journey_Estimate_Block SHALL present the duration
   rounded to whole minutes.
4. IF no Selected_Destination is chosen, THEN THE Journey_Estimate_Block SHALL show a prompt inviting the rider to pick
   a destination rather than a duration.
5. IF the Selected_Destination is not present among the timeline nodes for the current trip, THEN THE
   Journey_Estimate_Block SHALL show a graceful note that the destination is not on this trip rather than a duration.

### Requirement 3: Plain-language reliability

**User Story:** As a rider, I want delay and weather information in plain language, so that I can judge reliability
without interpreting raw sub-minute numbers.

#### Acceptance Criteria

1. THE PredictionText module SHALL express a delay verdict as "Running about on time" when the absolute delay is under
   one minute, "Running ~N min behind" when the delay is one minute or more, and "Running ~N min ahead" when the delay
   is one minute or more early.
2. THE PredictionText module SHALL express a schedule-adjustment verdict as "About as scheduled" when the absolute
   adjustment is under one minute, "~N min slower than scheduled" when the adjustment is one minute or more, and
   "~N min faster than scheduled" when the adjustment is one minute or more faster.
3. THE PredictionText module SHALL round sub-minute delay noise so that any delay under one minute in magnitude is
   reported as on time rather than a signed fractional value.
4. THE PredictionText module SHALL never render a negative-zero value in any formatted string.
5. WHEN a target timestamp is in the past or equal to "now", THE PredictionText time-until function SHALL return "due".
6. IF a timestamp passed to a PredictionText function is an invalid ISO value, THEN THE PredictionText function SHALL
   return a placeholder dash ("—" for time-until) rather than a numeric result.

### Requirement 4: Data-source trust indicator

**User Story:** As a rider, I want a clear live-versus-estimated indicator, so that I know whether the numbers come from
real-time data or a fallback.

#### Acceptance Criteria

1. THE PredictionPanel SHALL display a data-source indicator derived from the response Data_Status, reusing the
   Data_Status_Badge vocabulary.
2. WHERE Data_Status.source is "realtime", THE data-source indicator SHALL read "Real-time data" with the realtime
   (green) appearance.
3. WHERE Data_Status.source is "mock", THE data-source indicator SHALL read "Mock data" with the mock (orange) appearance.
4. IF the Data_Status is null, THEN THE data-source indicator SHALL read "Data unavailable" with the unavailable (slate)
   appearance.
5. WHERE Data_Status.stale is true, THE data-source indicator SHALL append a "(stale)" marker.
6. THE PredictionPanel SHALL NOT introduce new "live" or "estimated" wording beyond the Data_Status_Badge vocabulary.

### Requirement 5: Preserve graceful states

**User Story:** As a rider, I want the panel to degrade gracefully, so that I always see a sensible state instead of a
blank or broken panel.

#### Acceptance Criteria

1. WHILE no Selected_Line or no Selected_Stop is chosen, THE PredictionPanel SHALL show a prompt to select a line and
   stop instead of fetching or rendering blocks.
2. WHILE a prediction request is loading, THE PredictionPanel SHALL show a loading state.
3. IF a prediction request errors, THEN THE Reliability_Block SHALL show an error state indicating the prediction is
   currently unavailable.
4. IF the Prediction payload has available equal to false, THEN THE Reliability_Block SHALL show a prediction-unavailable
   state.
5. IF the Prediction payload has weather_used equal to false, THEN THE Reliability_Block SHALL still show the reliability
   verdict and note only that weather input was missing, and SHALL NOT hide the prediction.
6. THE PredictionPanel SHALL hide the reliability verdict only when available is false, and SHALL NOT hide it solely
   because weather_used is false.

### Requirement 6: Backend-change policy and approval gate

**User Story:** As the project maintainer, I want backend changes gated behind explicit approval, so that the redesign
stays frontend-only by default and the running backend is protected.

#### Acceptance Criteria

1. THE design SHALL record an explicit decision on whether to add an additive, weather-adjusted journey-estimate backend
   change, defaulting to no backend change (frontend-only, timeline-derived journey estimate).
2. IF the design recommends a backend change, THEN the workflow SHALL pause and request explicit user approval, restating
   the exact additive change, before any backend code is written.
3. WHERE a backend change is approved and implemented, THE change SHALL remain backward-compatible and non-breaking, such
   that the response envelope degrades rather than fails when the new data is unavailable.
4. THE implementation workflow SHALL NOT create a git commit; all changes SHALL remain in the working tree for user review.
5. THE implementation workflow SHALL keep the FastAPI backend running on port 8000 and SHALL NOT kill or restart it.
6. THE implementation workflow SHALL NOT revert or disturb the in-progress `arrival-timeline-selection-update` spec's
   working-tree changes.
7. WHERE a backend change is approved and implemented, THE backend test suite SHALL remain green with added coverage for
   the change.
