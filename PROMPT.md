# Builder prompt — Standard project agent preset (task-graph)

**Goal:** create one upstream Dsh agent preset for project work,
based on the current installed `standard` preset, that proactively
uses a branching task list (`TASKS.md`), git tags for checkpoints,
bounded validation, visual validation, and MVP-first work.

**Prerequisite — do not re-derive this:** invoke and follow the
installed `/preset-authoring` skill before building. If skill
invocation is unavailable, read its current source at
`/mnt/f/ai/plugins/skills/skills/preset-authoring/SKILL.md`.
Runtime inspection and installed package sources outrank older prose
guides, including `presets/preset-authoring-PROMPT.md`. If no current
authoring guide is available, stop and report that rather than
inventing preset mechanics.

This prompt contains only the Standard-based project preset.
Preset-authoring knowledge stays in deliverable 1, the reusable
authoring skill. Do not duplicate that knowledge here or put project
content into it. The sibling Cordis-based project prompt is separate;
do not mix their base-specific rows.

## The preset

**Name:** `project-standard` (kebab-case). If that id is taken on the
PC, report the collision and use `project-task-graph-standard`; do not
silently rename anything else. Use display name `Project (Standard)`.

**Base composition:** a **full composition snapshot** of the installed
upstream `standard` preset, plus only the task-graph changes below.
This is not runtime inheritance, not a minimal-delta declaration, and
not a coordination-hub `base_mode`. Dsh 0.2.2-rc.x and the inspected
0.2.3-alpha line have no upstream preset `extends`/parent merge.

Future search or story presets must likewise take a fresh snapshot of
their selected base and reapply their own intentional changes. Never
claim that they inherit live updates from `standard` or this preset.

**Applies to:** agents working on a project — a project folder under
`/mnt/f/ai`, a git repo, a deliverable that builds over time, or
branches that may need merging. It does not apply to one-off/periodic
search agents or single-task story agents. Routing is by type of work,
not predicted duration: if the session has a project folder, it gets
this preset; if it grows into a project mid-run, it forks into this
preset.

**Workspace (read first, do not redesign):**
`/mnt/f/ai/plugins/SESSION-WORKSPACE.md` — standalone,
independent, not a Dsh plugin, and not part of the hub. If that document
is absent, report the workspace contract as unverified; do not invent a
replacement workspace manager or per-session layout.

The requested contract is: project folder under `/mnt/f/ai` as the
shared workspace; scratch at `/mnt/f/ai/.scratch/<project-key>/`; env
`DSH_WORKSPACE` / `DSH_SCRATCH` / `TMPDIR`; no `.sessions/` or
session-id folders; cleanup is age-based only, never on session
dispose.

## Required Standard synchronization

The generated preset is a snapshot, so synchronization is a deliberate
rebuild/update procedure, not something Dsh does automatically. This
prompt deliberately contains no copied `standard` plugin list: always
inspect the current installed declaration instead of letting this prompt
become another stale snapshot.

### At creation and on every resync

1. Run `dsh --version`. Use live Config inspection and the installed
   `@deepseek-ai/dsh-web-app` `presets/standard.patch.yml` to identify
   the exact base declaration. Check for applicable profile overrides;
   record whether the snapshot uses the shipped declaration or a
   verified active override. If the active base cannot be determined,
   report that instead of claiming synchronization.
2. Restate the complete current `standard` `config.plugins` list in the
   new preset declaration. Preserve every row, nested group, `isolate`,
   `disabled: !!js` expression, config value, comment-needed condition,
   and base-specific tool. Then change the preset identity/display
   fields and apply only the task-graph delta below.
3. Preserve Standard's own skill rows and configuration. Do not import
   `tool-cordis`, Cordis's `customSkillDirs`, or other Cordis-only rows
   merely to make the two project variants alike.
4. Record the base id (`standard`), running Dsh version, exact source
   declaration/package directory, sync date, and a checksum or equivalent
   comparison identifier in patch comments or the completion evidence.
5. Diff the generated declaration against the selected base. The only
   permitted differences are the new preset id/name/description/order,
   the conditional task-graph core prompt line, and explicitly justified
   task-graph skill wiring. Any other difference is an error to fix or a
   conflict to report, not an unnoticed improvement.
6. Validate in a fresh test profile and a new session as required below.
   Existing Agents keep their original composition; new Agents use the
   updated declaration.

### When Dsh or `standard` changes

Repeat the entire procedure from the newly installed base; do not carry
forward old rows from memory or blindly patch individual stale rows.
Bump the workspace bundle version, retain the prior bundle/commit for
rollback, and validate a new session. A base change does **not** flow
into existing `project-standard` declarations automatically. Say this
explicitly in the completion report. Do not modify the builtin
`standard` declaration, add a runtime sync plugin, or claim live
inheritance to simulate synchronization.

## Delta — the only intentional changes over the Standard snapshot

1. **Skill: `task-graph`.** Location per the authoring guide (project
   `.dsh/skills/task-graph/SKILL.md` or global
   `~/.dsh/skills/task-graph/SKILL.md` — decide from the installed
   layout and say which). Frontmatter `description` must be
   action-oriented so the catalog re-digest surfaces it:
   *"Use first, on any task in a project with TASKS.md — read it before
   doing work, update it before you finish."* Body is short (~10 lines):
   read `TASKS.md`, work the MVP branch, validate, commit + tag on a
   validated checkpoint, update `NOW`, and pick the next node from the
   `Ready frontier` table (highest priority first). The graph
   itself lives in `TASKS.md`, never in the skill.
2. **Core prompt line (always-on, conditional).** Add to the existing
   persona/core contribution without discarding Standard's persona, so
   it survives compaction and is recompiled at spawn/resume:
   > If `TASKS.md` exists in your workspace, read it first and follow
   > it. Update it before you finish. After compaction or resume,
   > re-read `TASKS.md` and trust the file over your summary.

   Because it is conditional on the file existing, it is a no-op for
   agents without `TASKS.md`. Keep the whole core layer under 800 tokens
   when that budget applies.
3. **`TASKS.md` template.** In the workspace manager's templates: a new
   project gets a blank `TASKS.md` with a <200-word `NOW` section at the
   top (goal, selected root, next node, last checkpoint tag), then the
   FLAT task list (never nested) below, preceded by a `Ready frontier` table the agent must choose from. Each task entry records objective, priority, parent, depends-on,
   contributes-to-parent, status, branch (git branch if any), done
   criteria defined before starting, validation result, git tag,
   release-candidate flag, and fix/retry rounds. `validate.mjs` beside
   the skill checks the file before the agent finishes.
   The template must not contain project-specific tasks.
4. **Tools allowed (intentional delta only):** the `task-graph` skill,
   git (commit, tag, branch, merge), file read/write in
   `$DSH_WORKSPACE`/`$DSH_SCRATCH` only, and the visual-validation
   subagent (`bonzai-rtx-img` — verify the exact route/model name on the
   PC; the shipped subagent-pool routes are
   `arc / qwen3.8-27b-k4_xl-thinking` cap 0 and
   `bonzai-rtx / rtx-bonzi` cap 1, spelling "bonzai" — do not invent a
   different name). Everything else is preserved from the current
   Standard snapshot; do not add Cordis-only tools as part of this delta.
5. **Process rules (in the skill + `TASKS.md` template, not as extra
   preset machinery):**
   - Branching task list: a todo graph; tasks may be added and results
     may need merging. Each graph branch maps to a git branch; merge to
     main only when its validation passes.
   - Git tags: checkpoint only after end-to-end validation passes from a
     user's perspective. Use immutable annotated tags,
     `ckpt/<task-slug>-<n>`; release candidates use `rc/<milestone>`.
     Never move a tag once made.
   - Validation: every task has a validation step, even if it is just
     "validate this is correct". Use at most 2 fix-and-retry rounds,
     then mark the task blocked and move to another branch. No infinite
     validation loops.
   - Visual validation: the `bonzai-rtx-img` subagent actually looks at
     the screenshot and reports what it sees versus what it should show;
     a clean log is not a pass.
   - MVP first: order the tree by the MVP-critical path and work it
     depth-first. Checkpoint when something is usable end-to-end, then
     return to that path.
   - Write state after every step: update `TASKS.md` `NOW` before moving
     on, sleeping, or waiting. If the agent crashes, the next run must
     lose at most one step.
   - Resume checklist: read `TASKS.md` `NOW`, then
     `git log --oneline -10`, `git tag --sort=-v:refname`, and check
     that the files exist.

## What to demonstrate (evidence bundle)

Test only in a fresh dev profile, on a per-session port 3081–3099,
never 3080. Leave the dev profile up for Chris to inspect. Assert the
3080 PID is unchanged at the end. Return, per test, screenshots plus
vision verdicts (what the screenshot shows versus what it should show):

- **D1 — First read:** a new session in `project-standard`, on a project
  with `TASKS.md`, reads `TASKS.md` first before other work. Show the
  first actions/skill invocation.
- **D2 — Checkpoint:** a task completes, validates end-to-end, and is
  checkpointed. `git log` + `git tag` show the `ckpt/…` tag, `TASKS.md`
  `NOW` is updated, and the tag points at the validated commit.
- **D3 — Visual validation:** the `bonzai-rtx-img` subagent is invoked,
  returns a verdict based on the screenshot, and the task is marked
  accordingly.
- **D4 — Bounded failure:** failing validation stops after 2 retries;
  the task is marked blocked, the agent moves to another branch, and it
  does not loop.
- **D5 — No project:** a session without `TASKS.md` does not load the
  task-graph skill and creates no checkpoint tag. The conditional core
  line is a no-op there.
- **D6 — Standard synchronization:** show the exact base version/source
  and a diff proving only the intentional task-graph changes. Show the
  declaration is a complete snapshot, not a minimal delta. Demonstrate
  or state precisely that later `standard` changes do not flow through
  automatically, and provide the resync diff/evidence after refreshing
  from a changed base when such a change is available.
- **D7 — Resume:** start a session, do one checkpointed task,
  compact/restart it, and show it resumes from `TASKS.md` + git tags
  without redoing the completed task.

## What NOT to do

- Do not build a new plugin to implement this. This is a preset bundle,
  a skill, and a template, not plugin code or a runtime synchronizer.
- Do not rebuild preset-authoring knowledge here or put this project
  content into the reusable authoring skill.
- Do not claim `extends`, live inheritance, or a minimal delta. Do not
  use a remembered or stale Standard row list; take the full snapshot
  from the current installed base on every build/resync.
- Do not copy Cordis-specific rows into this Standard variant.
- Do not put the workspace in the hub server, a plugin card, or
  per-session folders. No `.sessions/` or session-id folders.
- Do not touch main Dsh (`web` profile, port 3080). Never stop, restart,
  kill, or `pkill dsh` it; never edit `~/.dsh/profiles/web`; never
  install into `web` from this workflow.
- Do not invent model routes, tool names, env vars, ports, or preset ids.
  Verify every one on the PC.
- Do not claim a demo passed from logs alone. No screenshot + vision
  verdict means not demonstrated.
- Do not tear down the dev profile. Delete only when Chris asks.

## Conflicts to resolve or report (do not silently pick a side)

- **Base drift or overrides.** Report the exact Standard declaration
  used and any live override that could not be reconciled. Never call a
  stale snapshot synchronized.
- **Model routes.** The shipped subagent-pool routes (arc cap 0,
  bonzai-rtx cap 1) may not match routes available to a preset. Report
  the verified routes and the visual-validation route actually used.
- **Skill location.** Project `.dsh/skills/` versus global
  `~/.dsh/skills/`: report which was used and why, and whether a second
  project sees the skill.
- **Workspace contract.** If `SESSION-WORKSPACE.md` is missing or
  conflicts with this prompt, report the conflict; do not silently
  redesign the workspace.
