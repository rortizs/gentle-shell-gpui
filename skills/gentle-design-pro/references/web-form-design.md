# Web Form Design

Use when deciding what to ask, when to validate or how to recover from a failed submission.

- For each field, name the immediate decision that needs it. Defer optional profile questions unless they affect this step. State requirements before entry.
- Use persistent labels, native controls and appropriate autocomplete values. Keep the reading and tab order aligned. Reuse project field, focus and error tokens.
- Avoid errors mid-entry. On rejected submission, focus the first invalid field, set `aria-invalid` and link the correction with `aria-describedby`. Preserve valid answers and clear stale errors after correction.
- In Canvas, use dummy values and inline validation only. Prevent real submissions; never persist credentials.

**Example:** For email registration, defer the avatar. If the address is “alex@”, show “Enter the domain after @, for example alex@example.org” below Email. Leave the chosen workspace name intact.

**Check:** Submit that address by keyboard. Verify focus returns to Email, the correction is in its accessible description and the workspace value remains. Correct the address and resubmit: the invalid state disappears and the simulated next step opens once.
