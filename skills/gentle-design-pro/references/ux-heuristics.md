# UX heuristics — control and recovery

Use for a task walkthrough, especially where a submission can stall or fail.

- Match labels to user intent and distinguish preview from commitment. Show the current selection and consequences next to the action.
- During a pending request, show progress where the action began and prevent duplicate submission. Distinguish no results from a failed load.
- On failure, state what changed, preserve safe input and offer a specific next step. If the outcome is unknown, check status before encouraging another attempt. On success, show a durable confirmation.

**Example:** If a pickup slot expires, keep the chosen store and date, mark the slot unavailable and offer “Choose another time”. A timeout alone does not prove the slot expired.

**Test:** In an isolated prototype, submit twice during a delay, then simulate expiry. Verify one pending reservation, an announced error, keyboard access to alternatives and the original store and date after recovery. Mark any unsimulated behavior unverified.
