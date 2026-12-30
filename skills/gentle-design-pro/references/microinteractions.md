# Microinteractions

Use when an action leaves people unsure what changed, whether to wait, or how to recover.

- Trace one activation through pending, success and failure. Show the response beside the control; announce status changes without moving focus. Never signal success before confirmation.
- While pending, guard against repeated activation by keyboard or pointer. On confirmed failure, preserve safe input and offer a retry. If the result is unknown, check status first. Offer undo only if the action can actually be reversed.
- Use project motion tokens only when movement explains a change. Under `prefers-reduced-motion: reduce`, keep the state text and skip movement. In Canvas, simulate outcomes with inline JS and CSS only.

**Example:** Pin a report. Keep the button in place during “Pinning…”. On confirmation, set its pressed state; on failure, leave it unpressed and show “Report not pinned. Try again.”

**Check:** With reduced motion enabled, press Space twice before the first attempt finishes. Expect one attempt, visible focus and no animation. Simulate failure, then retry successfully: the error clears and the report appears once in Pinned.
