# Refactoring UI

Use when competing elements obscure the next decision.

- Name the fact a person needs first and the action it informs. Give that pair the strongest emphasis; reduce competing accents before enlarging anything.
- Use the project's spacing scale to group related items more tightly than separate groups. Align comparable values on a shared axis. Remove redundant containers only if the grouping remains clear.
- At narrow widths, wrap secondary details below the decision rather than hiding its action. Retain readable contrast and visible focus. In Canvas, reproduce the existing components with inline HTML and CSS, not a UI kit import.

**Example:** On a delivery dashboard, replace three equally prominent summary cards with “4 shipments overdue” beside “Review delays”. Keep delivered and in-transit counts in a quieter row with the same reporting period.

**Check:** Compare wide and narrow views in grayscale. Can you identify the overdue count and its action without relying on red? With a three-digit count, verify that the action stays fully visible and the reporting period still applies unambiguously to all counts.
