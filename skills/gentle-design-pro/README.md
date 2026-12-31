# Gentle Design Pro · local trial

This is one Pi skill with original local guides, not eight plugins or a fork of Canvas. It complements `gentle-design` and `gentle-ui-design`. It does not patch the built-in skills, intercept ordinary prompts or start a server. Automatic selection depends on the agent; name the skill explicitly for a repeatable trial.

## Try it

Open a new Gentle Shell session or run `/reload`. Type the command manually if Lean Start hides it from autocomplete. Start with a read-only request, using a screenshot you can share with the reviewer:

```text
/skill:gentle-design-pro Audit the attached mobile registration screenshot. Do not edit anything. Report evidence and anything you cannot verify.
```

For a new design in a disposable project:

```text
/skill:gentle-design-pro Design a registration form for an event. Include an invalid email and a duplicate registration state. Show the alternatives in Canvas.
```

The first request should select heuristics and Laws of UX; the second should select form design and Laws of UX. Both require independent review. A screenshot cannot prove keyboard behavior or a successful submission. If no reviewer or visual evidence is available, expect an explicit limitation, not a pass.

To check selection without creating a design, ask the skill to name the guides only for a landing page, dashboard, animation and product hypothesis. Expect visual + type, visual + heuristics, microinteractions and Lean UX respectively. Ask about a confusing control mapping to exercise the optional everyday-things guide.

For an authorized design change, expect the designer to address confirmed findings and request independent review with fresh evidence, up to two correction cycles. Expect fewer if there is nothing actionable or evidence is unavailable. An audit alone never changes a file.

## Local scope

Pi discovers the skill through the user skills directory. Keep the linked worktree mounted. To remove it, unlink only your `~/.agents/skills/gentle-design-pro` symlink after checking its target, then reload. For a single session without a permanent link, run `gentle-shell --skill /absolute/path/to/skills/gentle-design-pro`.

The topics came from [wondelai](https://github.com/wondelai/skills), [kayaman](https://github.com/kayaman/skills) and [ui-ux-fixer](https://github.com/nerdstalker/ui-ux-fixer). No upstream code, book text, remote prompts or MCP configuration is bundled.
