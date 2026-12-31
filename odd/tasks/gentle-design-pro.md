# Gentle Design Pro — private on-demand design skill and independent audit
Branch feat/gentle-design-pro · ask-on-risk · local only · forecast ~210 lines
Checks: Pi skill discovery, sample briefs and visual evidence; cargo fmt, cargo clippy --workspace --all-targets --locked -- -D warnings, cargo test before commit.

## Specs
S1. “Perfecto me parece bien” — accepted: “incorporar las seis primeras como especialistas bajo demanda, mantener las otras dos disponibles para casos específicos y añadir nuestra propia auditoría visual independiente”. Primary: Refactoring UI, Web Typography, UX Heuristics, Laws of UX, Microinteractions, Web Form Design. Optional: The Design of Everyday Things, Lean UX. Keep existing Gentle Design + gentle-ui-design and Canvas; private, reusable, no always-on MCP. Check selected references for landing, dashboard, registration, motion, audit and product validation; audit with evidence, not a self-review.
S2. “como estamos creando las cards memory y tambien pickup  ahi nos queda bien esta otra fase. Haz el plan y luego si es posible trabaja en worktree en paralalelo todo hasta terminarlo y avisa cuando este listo en local para probarlo” — verify isolated worktree, local discovery and trial instructions.
S3. “si crea el Issue y haz el fixed y si los test pasan haz commit + PR + merge al Main” — bounded correction loop (at most two cycles, audits stay read-only), dashboard trial and its four remaining low-harm defects. Issue rortizs/gentle-shell-gpui#3.

## Tasks
T1 [S1,S2] done · parallel specialists + audit workers; parent integrated skill routing · 9/9 references · commit C1
T2 [S1,S2] done · parent local activation, independent trial and verification · commit C1
T3 [S3] done · parent · correction loop in SKILL.md, references/audit.md and README.md · commit C2
T4 [S3] done · worker cycle 1, parent cycle 2 and final fixes · design/lacontabilidad/04-resumen.html · commit C2

## Log
L1 Perfecto me parece bien, como estamos creando las cards memory y tambien pickup  ahi nos queda bien esta otra fase. Haz el plan y luego si es posible trabaja en worktree en paralalelo todo hasta terminarlo y avisa cuando este listo en local para probarlo
L2 Base 70d3a7cc, sibling worktree gentle-shell-gpui-design-pro. Use original local Markdown references under skills/gentle-design-pro/references, not external executable integrations. Instruction-only content has no deterministic UI RED; verify discovery before/after and exercise the actual skill.
L3 Parallel workers completed original local guides; parent checked remaining public headings and license (kayaman CC0-1.0; others MIT per worker). No upstream import. Preflight missing skill; RPC explicit path registered exactly once. 179 skill lines. Default Rust 1.85.1 too old; used installed 1.100.0.
L4 User symlink to skill verified from a different worktree. RPC registered all three design skills; Lean Start checked over 191 RPC paths for two turns, hidden in prompt and found by name, UX audit and form design. Dry runs 7/7. Independent history-16.png review identified unclear action; passing resolved paths fixed missing built-in (4/4 available). No live Canvas generation tested.
L5 fmt and clippy passed. First suite run (9m36 including build) hit a server start timeout at local.rs:317, before opening the terminal. No Rust changes. The isolated case passed; parallel startup later timed out in another terminal test.
L6 Five server hello failures persisted with two threads. A short private TMPDIR fixed the Unix socket issue (6/6 focused tests). Combined with RUST_TEST_THREADS=2 and Rust 1.100.0, cargo test passed in 19m50s: 4971 passed, 5 ignored, 0 failed. No test changes.
L7 C1 = feat(design): add on-demand Gentle Design Pro guides and independent audit (the commit introducing this file on feat/gentle-design-pro). Local only; 179 skill lines plus this plan.
L8 Trial: 01-03 kept unchanged; 04 combines results, cash and overdue invoices with loading, error and empty states. Two correction cycles, each with a different independent reviewer; the final one found nothing blocking and four low-harm defects.
L9 S3 authorized one extra round for those four. A headless Chrome check failed 12/12 before (four defects at 1440, 390 and 320) and passed 12/12 after; an independent reviewer found no new defects. Not tested: screen reader output, 200% zoom, other browsers, widths between 390 and 1440.
L10 Chrome headless ignores very narrow --window-size values; use Emulation.setDeviceMetricsOverride for mobile captures.
L11 fmt, clippy and cargo test --workspace --locked passed in 19m12s (Rust 1.100.0, RUST_TEST_THREADS=2, short TMPDIR), 5 ignored. The one FAILED line in the log is the deliberate child-process panic inside ownership_covers_notify_writer_after_shutdown, which itself passes.
L12 C2 = feat(design): add bounded audit correction loop and dashboard trial. Delivery goes to the main branch of the rortizs fork; upstream access is read-only.
