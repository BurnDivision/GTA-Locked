# D2PS2 work from this repository's cloud sessions

The Diablo II PS2 port (D2PS2) is developed on the user's PC **PowerStorm** (Desktop Commander device
`6b440ab5-a4ef-48aa-afce-2eb94c6b0ef8`), tree `D:\D2PS2\tree`. Its own `CLAUDE.md`, `AGENTS.md` and
`integration-logs/act1/HANDOFF.md` are the project's rules and resume point: read them first.

## Official project names (user, 2026-11-26; PS2 name changed 2026-11-28)
- PlayStation 2 port (D2PS2): **Diablo II: Obsidian Calling** (formerly "Obsidian Rune Edition")
- Original Xbox port: **Diablo II: Viridian Gate** (renamed by the user 2026-11-28; formerly "Emerald Jewel Edition")
Use them in user-facing text; internal code names and paths stay.

## STANDING DIRECTIVE (user, 2026-11-26)

The primary objective is the **autonomous Act I completion directive**: a complete, faithful Act I
(the original PC game is the reference), researched, implemented, tested, audited and corrected until
Act I is genuinely complete.

- Any other user request is a temporary interruption: handle it, then return to Act I work automatically,
  unless the user explicitly changes or suspends the objective.
- On every resume: recover the state from the persistent records on PowerStorm, check the agents (Codebox,
  Cursor, local LLMs; Codex CLI is an authorized standard resource (user, 2026-11-29) but may refuse some D2
  tasks: do those yourself), resume or reassign interrupted tasks, and start on the highest-priority gameplay
  deficiency.
- Distribute work to other agents and local LLMs to conserve premium usage (Codebox: light tasks only).
- Do not stop after one fix, build, test pass or milestone; when blocked, try another approach or another task.
- Limits: no destructive operations, no proprietary assets published, no new paid charges or permission
  changes without approval; the D2PS2 tree is committed locally and not pushed; never OneDrive; no keypresses
  on PowerStorm's desktop; never format memory cards; real-PS2 behaviour only from the user's reports.

## QUALITY STANDARD (user, 2026-11-29, relayed by the coordinator session)
"The objective is comprehensive functional completeness, behavioral fidelity, and release-quality reliability
across the Diablo II console ports. Do not settle for superficial implementations, partial functionality,
placeholders, temporary workarounds, or features that merely appear to work. Every gameplay mechanic, subsystem,
interface, and interaction must be thoroughly implemented, integrated, tested, and validated against the original
PC version, accounting for necessary platform-specific adaptations. Investigate not only whether individual
features work, but whether they work correctly together under normal gameplay, prolonged gameplay, unusual
circumstances, and edge cases. Passing existing tests, compiling successfully, booting into the game, or reaching
a playable state does not constitute completion. Continuously identify, investigate, correct, and independently
verify functional deficiencies, behavioral discrepancies, regressions, performance bottlenecks, stability issues,
and incomplete implementations. The ultimate standard is a faithful, fully functional, stable, polished, and
hardware-validated console port that can be played from beginning to end as intended."
- Act I: soak autopilots (30+ min across areas, saves, panels, loads: heap growth, leaks, stalls); combined
  feature and edge-case tests (quests with save/reload, death/respawn, full inventory, vendor edge cases);
  nothing is marked complete without PC-1.10 verification and the user's real-hardware check; keep the
  known-gaps lists in HANDOFF and PS2_HW_TEST_CARD.md honest.
- Parity (user): functionality, fidelity (PC 1.10), completeness and performance (60 fps) equal on PS2 and
  Xbox, except console labels and controls. Flag every PS2 gain the Xbox needs (and new .c files: add
  "NEW SOURCE: <path>" to the version's handoff note).

## PERFORMANCE, TIMING AND GAMEPLAY FIDELITY DIRECTIVE (user, 2026-12-01; BINDING)
Full text: D:\D2PS2\tree\docs\PERF_FIDELITY_DIRECTIVE.md (canonical D:\D2Xbox\docs\). 60 fps primary target;
fixed 25 Hz simulation with interpolated rendering; render rate never changes game speed (multi-rate determinism
test); never trade fidelity/content for fps; instrumentation, heavy-scene benchmarks, endurance; independent
verification; per-section audit (docs/DIRECTIVE_AUDIT_PS2.md).

## BUILD DELIVERY (user, 2026-11-30)
- No uploads to file hosts (gofile etc.); older gofile links in notes are superseded.
- Builds go to the PS2's MX4SIO by FTP only on the user's go, while the PS2 is running: MD5 integrity check,
  keep a rollback copy of the previous ELF.

## DEFERRED - AWAITING EXPLICIT AUTHORIZATION (user, 2026-11-29)
- Cross-platform multiplayer server on Mudbox (PS2 + Xbox ports); see D:\D2PS2\tree\docs\DEFERRED_MULTIPLAYER.md
  (canonical: D:\D2Xbox\docs\DEFERRED_MULTIPLAYER.md). Do not implement, prototype, refactor for or deploy it
  until the user authorizes it. Current objectives (Act I, Xbox/PS2 parity, 60 fps) are unchanged.

<!-- BEGIN global autonomous development directive (user, 2026-11-26) -->
# Global Autonomous Development and Repository Management Directive

Applies to every project and session. Project-specific instructions (a project's own CLAUDE.md,
AGENTS.md, handoff docs) take precedence where they are stricter or more specific: for example a
project rule "commit locally, push nothing unless asked" or a harness rule "no pull request unless
asked" stays in force, and these global rules never replace a project's established objective.

## Repository management
- Manage commits, branches, checkpoints, pull requests and merges autonomously where authorized.
- Before changing anything, verify the project directory, repository, remote and branch. Never commit
  project files to an unrelated repository.
- Commit meaningful changes at verified milestones; keep recoverable checkpoints; verify repository integrity.
- Create, review and merge pull requests when appropriate and authorized; respect branch protections,
  permissions and the project's existing workflow. Routine repository management needs no manual step.
- Never force-push, destructively rewrite history or overwrite another agent's work without explicit
  authorization.
- Never commit credentials, proprietary assets, copyrighted game data or unrelated files (build outputs included).

## Autonomous development
- Keep each project's primary development objective. Intervening requests, troubleshooting and
  administrative tasks are temporary interruptions unless the user explicitly changes or suspends the
  objective; resume the objective automatically afterwards.
- Do not stop because a commit, pull request, build, test or milestone succeeded; continue while
  productive, authorized work remains.
- When blocked, try alternative approaches or give independent outstanding tasks to other agents.
- Ask the user only when genuinely necessary.

## Agents and resources
- Distribute work among Claude Code, Codex, DeepSeek, Cursor, subagents and local LLMs; delegate suitable
  tasks to cheaper models to conserve premium allowances; keep local LLMs busy when useful work exists.
- Coordinate concurrent agents (file ownership, no duplicated work); respect hardware limits, memory,
  service usage limits and stability.
- Verify delegated work with independent audits and automated tests.

## Persistence and recovery
- Keep per-project persistent records: objective, progress, outstanding tasks, known defects, recovery steps.
- Read them when a session starts or resumes; resume interrupted work after crashes, reboots, context
  resets or service interruptions.
<!-- END global autonomous development directive -->
