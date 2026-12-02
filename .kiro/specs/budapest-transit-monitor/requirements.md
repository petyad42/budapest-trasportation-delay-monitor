# Requirements Document

## Introduction

The Budapest Public Transport Delay Monitor is a web application that tracks and visualizes real-time delays across Budapest's public transit network (buses, trams, trolleybuses, and metro). It ingests BKK GTFS (static schedule) and GTFS-Realtime (live vehicle/trip updates) data, processes it with pandas, and uses a scikit-learn model to predict expected travel times adjusted for current weather (via Open-Meteo) and observed delays.

The system consists of a Python backend (data ingestion, processing, ML, REST API) and a React frontend styled with Tailwind CSS. It relies exclusively on free, non-paid data sources. When live data is unavailable, the system falls back to mock data and clearly signals this state to the user.

### Goals
- Give commuters an at-a-glance view of current delays across Budapest.
- Surface the most problematic routes right now.
- Let users pick a line and stop and see a weather- and delay-adjusted travel-time prediction with a per-stop arrival timeline.

### Non-Goals
- Trip planning / multi-leg routing.
- Historical trend analytics beyond what the model needs.
- User accounts, authentication, or personalization.
- Native mobile apps.

## Stack & Constraints

- **Backend:** Python. `pandas` for GTFS and GTFS-RT processing. REST API (e.g., FastAPI or Flask) exposing JSON endpoints.
- **Machine Learning:** `scikit-learn` model predicting expected travel time from transit + Open-Meteo weather features.
- **Frontend:** React with Tailwind CSS. Map rendering via a free/open library (e.g., Leaflet + OpenStreetMap tiles).
- **Data sources (all free, no paid APIs):**
  - BKK GTFS static feed.
  - BKK GTFS-Realtime feed.
  - Open-Meteo weather API (no key required).
- **Constraint:** No paid external APIs anywhere in the system.
- **Fallback:** When a live feed is unreachable or stale, use mock data and expose a data-status indicator.

## Glossary

- **Route_Selector**: The frontend/backend subsystem that handles line, direction, and stop selection (Requirement 4), including the stop search bars and the direction controls.
- **Direction**: One of the two travel orientations of a line, corresponding to the GTFS `trips.direction_id` value (0 or 1). Each Direction has its own ordered sequence of stops from a start terminus to an end terminus.
- **Terminus**: An end-station of a Direction; a Direction has a start Terminus (its first stop) and an end Terminus (its last stop) in schedule order.
- **Direction_Flip_Control**: The clickable arrow control shown between the start Terminus and end Terminus names that switches the active Direction to the opposite Direction.
- **Departure_Service**: The backend service that assembles the list of departures for a selected stop over the active Service_Day (Requirement 5).
- **Service_Day**: The active GTFS service day in the Europe/Budapest timezone, as determined by the GTFS calendar. "Today's departures" refers to departures scheduled within this active Service_Day.

## Requirements

### Requirement 1: Real-time delay dashboard

**User Story:** As a Budapest commuter, I want a dashboard showing real-time delays across the network, so that I can understand current transit conditions at a glance.

#### Acceptance Criteria
1. WHEN the user opens the dashboard THEN the system SHALL display current delays derived from the most recent GTFS-RT data.
2. WHEN GTFS-RT data is available and fresh THEN the system SHALL show a green data-status indicator labeled as real-time data.
3. WHEN GTFS-RT data is unavailable or stale THEN the system SHALL fall back to mock data AND show an orange data-status indicator labeled as mock data.
4. WHEN delay data is displayed THEN the system SHALL indicate delay per affected route/vehicle in a human-readable format (e.g., minutes late).
5. WHEN the dashboard is open THEN the system SHALL refresh delay data periodically without requiring a full page reload.

### Requirement 2: Local lines info with interactive map

**User Story:** As a user, I want to see local transit lines on a map near my location, so that I can visually understand which lines serve my area.

#### Acceptance Criteria
1. WHEN the dashboard loads THEN the system SHALL display a map showing the user's location and nearby stops.
2. WHEN stops and lines are rendered on the map THEN the system SHALL color-code them by mode: light blue for buses, yellow for trams, red for trolleybuses, and the metro line's own official color for metro lines.
3. WHEN the map is shown THEN the system SHALL display a list of local lines beneath or beside it.
4. WHEN the user clicks a line in the local lines list THEN the system SHALL dynamically highlight that line's route and stops on the map.
5. IF the user's location is unavailable THEN the system SHALL fall back to a default Budapest-centered view.

### Requirement 3: Top 5 most problematic routes

**User Story:** As a user, I want to see the top 5 most problematic routes currently, so that I know which routes to avoid.

#### Acceptance Criteria
1. WHEN delay data is processed THEN the system SHALL rank routes by a problem score derived from current delays.
2. WHEN the problematic-routes view is displayed THEN the system SHALL show the top 5 routes ranked by problem score.
3. WHEN a problematic route is listed THEN the system SHALL display its route identifier, mode, and current delay metric.
4. WHEN underlying delay data refreshes THEN the system SHALL update the top 5 ranking accordingly.
5. IF fewer than 5 routes have measurable delays THEN the system SHALL display only those with delays.

### Requirement 4: Route selection (line, direction, and stop)

**User Story:** As a user, I want to choose a specific line, pick which direction of travel to view, and then a stop on that line, so that I can get targeted departure and prediction info without the two directions being mixed together.

#### Acceptance Criteria
1. WHEN the user focuses the line search bar THEN the Route_Selector SHALL display a searchable list of available lines filtered by case-insensitive substring match against the typed text, updating the displayed matches within 300 milliseconds of each keystroke.
2. WHEN the user types in the line search bar AND no available line matches the typed text THEN the Route_Selector SHALL display a no-matching-lines indicator and keep the line selection empty.
3. WHEN a line is selected THEN the Route_Selector SHALL populate the stop search bar with the stops of the active Direction only, ordered from the start Terminus (first stop in schedule order) to the end Terminus (last stop in schedule order), containing each stop at most once.
4. WHEN a line is selected THEN the Route_Selector SHALL set the active Direction to the Direction whose GTFS direction_id equals 0, or to the single available Direction when only one exists.
5. WHEN a line is selected THEN the Route_Selector SHALL display the start Terminus name and the end Terminus name of the active Direction, with a clickable Direction_Flip_Control positioned between them.
6. WHEN the user activates the Direction_Flip_Control THEN the Route_Selector SHALL switch the active Direction to the opposite Direction, display the opposite Direction's start Terminus name in the start position and its end Terminus name in the end position, and repopulate the stop search bar with the opposite Direction's stops ordered from its start Terminus to its end Terminus, completing within 300 milliseconds of activation.
7. WHEN the user activates the Direction_Flip_Control AND the currently selected stop maps to a stop whose GTFS stop_id exists in the opposite Direction's stop sequence THEN the Route_Selector SHALL keep that stop selected.
8. IF the user activates the Direction_Flip_Control AND the currently selected stop maps to no stop whose GTFS stop_id exists in the opposite Direction's stop sequence THEN the Route_Selector SHALL clear the stop selection and leave the stop search bar empty and awaiting input.
9. WHEN the user types in the stop search bar THEN the Route_Selector SHALL display only stops belonging to the selected line's active Direction that match the typed text by case-insensitive substring, updating the displayed matches within 300 milliseconds of each keystroke.
10. WHERE a selected line serves exactly one Direction, THE Route_Selector SHALL display that single Direction's stops AND render the Direction_Flip_Control in a disabled state that ignores activation.
11. WHEN a line, an active Direction, and a stop are all selected THEN the Route_Selector SHALL enable the departures view and the prediction view for that line-Direction-stop selection.
12. IF no line is selected THEN the Route_Selector SHALL keep the stop search bar disabled and empty, and keep the departures view and prediction view disabled.

### Requirement 5: Departures and predictions view (with weather-adjusted prediction)

**User Story:** As a user, I want to see all of today's departures alongside weather- and delay-adjusted predictions for my selected stop, so that I can compare scheduled and expected times for both past and upcoming departures across the whole service day.

#### Acceptance Criteria
1. WHEN a line and stop are selected THEN the system SHALL display departure information in one column and predictions in a second column, rendering exactly two columns, within 2 seconds of the selection being confirmed.
2. WHEN departures are shown THEN the Departure_Service SHALL list all departures for the selected stop on the active Service_Day, including both past and upcoming departures, each labeled with its scheduled time (HH:MM:SS, Europe/Budapest) and its current delay expressed in whole seconds (positive for late, negative for early, 0 for on-time).
3. WHEN departures are listed THEN the Departure_Service SHALL order them in ascending scheduled time across the whole active Service_Day, and WHERE two or more departures share the same scheduled time THE Departure_Service SHALL break the tie by ascending trip identifier so that ordering is deterministic.
4. WHERE a departure's scheduled time is before the current time, THE Departure_Service SHALL still include that departure, showing its scheduled time and, IF an actual/expected time is known, its actual/expected time.
5. WHERE realtime delay data not older than 120 seconds is available for a departure, THE Departure_Service SHALL apply the delay so that expected time equals scheduled time plus delay; otherwise THE Departure_Service SHALL show the scheduled time with a delay of 0 seconds.
6. WHEN a prediction is requested for the selected route/stop THEN the system SHALL use the scikit-learn model (see Requirement 6) to predict the expected travel time, incorporating current weather (not older than 1800 seconds) AND current delays (not older than 120 seconds) as model inputs when each input is present, and SHALL return the prediction within 3 seconds of the request.
7. WHEN the model produces a prediction THEN the system SHALL display, in the prediction column, the predicted expected travel time and the resulting predicted arrival time, together with the difference in whole seconds between the predicted arrival time and the scheduled time.
8. IF current weather is unavailable THEN the system SHALL still compute and display a prediction using the available transit/delay features, without blocking or hiding the prediction, AND SHALL display an indication that the weather input was missing.
9. IF the transit input required for a prediction cannot be computed THEN the system SHALL display, in the prediction column for the affected departure, an indication that a prediction is unavailable, while continuing to display that departure's scheduled time and delay from the departures column.
10. IF the active Service_Day contains no departures for the selected stop THEN the Departure_Service SHALL return an empty departure list and the system SHALL display an indication that no departures exist for the selected stop on the active Service_Day.

### Requirement 6: Prediction model (weather-adjusted, not weather-dependent)

**User Story:** As a system, I want a scikit-learn model that predicts expected travel time from transit and weather features, so that the predictions in the R5 view are realistic and remain available even when weather data is missing.

#### Acceptance Criteria
1. WHEN a prediction is requested for a selected route/stop THEN the system SHALL query Open-Meteo for current weather at the relevant location.
2. WHEN weather and transit features are available THEN the system SHALL use the scikit-learn model to predict expected travel time using both.
3. WHEN the model produces a prediction THEN the system SHALL return the expected travel time and the current-vs-scheduled adjustment to the R5 prediction view.
4. IF weather data is unavailable THEN the model SHALL still produce a prediction from the available transit/delay features (weather treated as optional/imputed) AND the system SHALL NOT suppress the prediction; it MAY flag reduced confidence or missing weather input.
5. WHEN the model is trained THEN the system SHALL use only free data sources (GTFS, GTFS-RT, Open-Meteo).

### Requirement 7: Vertical arrival timeline

**User Story:** As a user, I want a vertical timeline of expected arrivals starting at my current stop, so that I can see downstream stops and their expected timings.

#### Acceptance Criteria
1. WHEN a line and stop are selected THEN the system SHALL display a vertical timeline whose first node is the expected arrival at the selected (current) stop.
2. WHEN the timeline is rendered THEN the system SHALL show subsequent stops as ordered nodes following the current stop.
3. WHEN each node is displayed THEN the system SHALL show the expected arrival time for that stop, adjusted for current conditions.
4. WHEN there are no downstream stops THEN the system SHALL show only the current stop node.

### Requirement 8: Current temperature and weather display

**User Story:** As a user, I want to see the current temperature and weather, so that I can interpret the transit conditions in context.

#### Acceptance Criteria
1. WHEN the dashboard loads THEN the system SHALL fetch current temperature and weather conditions from Open-Meteo for Budapest (or the user's location).
2. WHEN weather data is retrieved THEN the system SHALL display current temperature and a weather condition summary in a dedicated widget.
3. IF weather data is unavailable THEN the system SHALL display a graceful fallback state in the widget.

### Requirement 9: Data ingestion and processing pipeline

**User Story:** As a system, I want to reliably ingest and process BKK GTFS and GTFS-RT data, so that the dashboard, rankings, and predictions have accurate inputs.

#### Acceptance Criteria
1. WHEN the backend starts THEN the system SHALL load the BKK GTFS static feed and parse it with pandas.
2. WHEN GTFS-RT is polled THEN the system SHALL parse trip/vehicle updates and compute per-trip delays against the static schedule.
3. WHEN a feed request fails THEN the system SHALL log the failure and switch the relevant data source to mock mode without crashing.
4. WHEN data is served to the frontend THEN the system SHALL expose it via documented JSON REST endpoints.
5. WHEN feeds are polled THEN the system SHALL respect free-tier usage and avoid any paid API calls.

### Requirement 10: Data status and resilience

**User Story:** As a user, I want to always know whether I'm looking at real-time or mock data, so that I can trust the information appropriately.

#### Acceptance Criteria
1. WHEN any view is displayed THEN the system SHALL surface a global data-status indicator (green = real-time from API, orange = mock data).
2. WHEN a data source transitions between real-time and mock THEN the system SHALL update the indicator accordingly.
3. WHEN the backend is unreachable THEN the frontend SHALL display an error/degraded state rather than blank content.

## UI Layout Reference (from wireframe)

- **Top-left:** Data status indicator (green = real-time API data, orange = mock data).
- **Top-right:** Current temperature and weather widget.
- **Left column ("Local lines info"):**
  - Map of the user's location and stops, color-coded by mode (buses = light blue, trams = yellow, trolleybuses = red, metro = official line colors).
  - Below the map, side by side:
    - List of local lines; clicking a line highlights its route and stops on the map above.
    - List of problematic routes (Top 5).
- **Right column ("Choose a route"):**
  - Line search bar.
  - Direction row: start Terminus name and end Terminus name with a clickable arrow (Direction_Flip_Control) between them that flips the active Direction.
  - Stop search bar (scoped to the selected line's active Direction stops only, ordered start terminus → end terminus, no duplicates).
  - Two-column area: departure info in one column, predictions in the other. The departures list covers all of the active Service_Day (past and upcoming departures), ordered by scheduled time.
  - Vertical timeline: expected arrival at the current stop, followed by nodes for subsequent stops.
