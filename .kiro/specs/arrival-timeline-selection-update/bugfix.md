# Bugfix Requirements Document

## Introduction

The arrival timeline on the dashboard is meant to show, for a chosen route and stop, the expected arrival times at the current stop and the downstream stops along the line. The departures panel lets the user pick a specific departure (a specific trip) and highlights that selection correctly.

The bug: when the user selects a departure — or switches from one selected departure to another — the arrival timeline's times do not visibly change in a way that reflects that specific departure. At most, only the single current (head) node's time and color update; every downstream node continues to show the same fixed times regardless of which departure is selected. The timeline is also not re-fetched or re-derived for the chosen trip. To the user, the timeline "doesn't update" when the selected departure changes.

Impact: the timeline misleads users into believing all departures of a line arrive downstream at identical times, defeating the purpose of per-departure selection and hiding the delay/early condition of the chosen trip beyond its first stop.

This document captures the bug in terms of observable, user-facing behavior and acceptance criteria. It intentionally does not prescribe a fix approach; both a frontend-only derivation and a backend-aware per-trip timeline remain valid design options.

## Bug Analysis

### Current Behavior (Defect)

What currently happens when a user interacts with the departures list while viewing the arrival timeline:

1.1 WHEN a departure is selected in the departures list THEN the system updates the time and color of only the current (head) timeline node and leaves every downstream node's arrival time unchanged

1.2 WHEN the selected departure is changed to a different departure for the same route and stop THEN the system does not re-fetch or re-derive the timeline for the newly selected trip, so the downstream node times remain identical to before

1.3 WHEN departures with different delay or early conditions are selected one after another THEN the system shows the same downstream arrival times for all of them, so the timeline appears not to respond to the selection

### Expected Behavior (Correct)

What should happen instead:

2.1 WHEN a departure is selected in the departures list THEN the system SHALL update the arrival timeline so the displayed arrival times along the timeline reflect that specific departure, not only the current (head) node

2.2 WHEN the selected departure is changed to a different departure for the same route and stop THEN the system SHALL update the arrival timeline again to reflect the newly selected departure's arrival times

2.3 WHEN a departure that is running late (delay greater than zero) is selected THEN the system SHALL display that departure's affected arrival times using the late/red indication consistent with the existing delay coloring

2.4 WHEN a departure that is early / ahead of schedule (delay less than zero) is selected THEN the system SHALL display that departure's affected arrival times using the early/yellow indication consistent with the existing coloring

2.5 WHEN the selected departure is cleared (toggled off), or WHEN the selected line or stop changes (which clears the selection) THEN the system SHALL fall back to the default timeline for the current route and stop so the timeline is never empty

### Unchanged Behavior (Regression Prevention)

Existing behavior that must be preserved:

3.1 WHEN no departure is selected THEN the system SHALL CONTINUE TO show the default arrival timeline for the selected route and stop, with the current stop first followed by downstream stops in `stop_sequence` order

3.2 WHEN neither a line nor a stop is selected THEN the system SHALL CONTINUE TO show the "Select a line and stop" prompt instead of fetching a timeline

3.3 WHEN the timeline data is loading, errors, or has no upcoming arrivals THEN the system SHALL CONTINUE TO show the respective loading, error, and empty-state messages

3.4 WHEN a departure is selected in the departures list THEN the system SHALL CONTINUE TO highlight that departure correctly in the departures panel

3.5 WHEN a departure is on time (delay equal to zero) THEN the system SHALL CONTINUE TO render its arrival time with the default (non-colored) styling

3.6 WHEN the fix is complete THEN the system SHALL CONTINUE TO pass the existing frontend test suite (including `ArrivalTimeline.test.tsx`, `DeparturesPanel.test.tsx`, and `Dashboard.test.tsx`), with added coverage for the corrected per-departure timeline behavior

## Bug Condition and Properties

The following structured definitions make the bug condition explicit for the design and verification phases. They describe observable behavior and do not commit to a specific implementation.

**Key Definitions**

- **F**: The original (unfixed) timeline rendering/derivation — the behavior before the fix.
- **F'**: The fixed timeline rendering/derivation — the behavior after the fix.
- **X**: The user-facing input to the timeline: the selected route, selected stop, and the selected departure (or no selection).

**Bug Condition** — identifies inputs that trigger the bug:

```pascal
FUNCTION isBugCondition(X)
  INPUT: X with fields { routeId, stopId, selectedDeparture }
  OUTPUT: boolean

  // The bug manifests when a route and stop are chosen AND a specific
  // departure is selected: the timeline then fails to reflect that
  // departure beyond the single current (head) node.
  RETURN X.routeId <> null
     AND X.stopId <> null
     AND X.selectedDeparture <> null
END FUNCTION
```

**Property: Fix Checking** — desired behavior for buggy inputs:

```pascal
// For every input where a departure is selected, the rendered timeline
// must reflect that specific departure's arrival times (not only the head
// node), and the late/early coloring must match the departure's delay.
FOR ALL X WHERE isBugCondition(X) DO
  timeline <- F'(X)
  ASSERT timeline reflects X.selectedDeparture across the affected nodes
  ASSERT coloring(timeline) is consistent with delay sign of X.selectedDeparture
  ASSERT selecting a different departure for the same route/stop yields a
         timeline that differs accordingly
END FOR
```

**Property: Preservation Checking** — behavior that must be unchanged for non-buggy inputs:

```pascal
// For every input where no departure is selected (or no route/stop chosen),
// the fixed timeline must behave identically to the original.
FOR ALL X WHERE NOT isBugCondition(X) DO
  ASSERT F(X) = F'(X)
END FOR
```
