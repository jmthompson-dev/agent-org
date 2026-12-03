# Phase 11: spec split, job record and handoff (v0.3.0)

v0.2.4 is the current release. This phase builds the first half of `docs/v0.3-handoff-plan.md`, in this order:
1. **B3:** subagent reports, plus dispatch slices (S13)
2. **B4:** quiet build and test output
3. **A:** spec split
4. **Job record:** approvals and scope
5. **B1:** handoff file and handoff skill

The plan's decisions S1–S13 are settled. Don't reopen them. If one turns out to be impossible, stop and say why.

**Goal:**
- Approved work survives `/clear` and a new session.
- Scope stays guarded after approval, for subagents too.
- Build and test output stays out of context.
- Every job has a handoff that a script, not the model, says is valid.

Nothing else. Refresh, compaction, token hooks and lessons are Phases 12 and 13.

Work in four parts and **stop after each** so I can commit:
1. Inspect: the current flow, the OpenSpec facts and the PreToolUse facts, then the proposed design
2. Generate: B3 → B4 → A → job record → B1, each with tests
3. Validate: cost-gated live runs
4. Release checklist: interactive, I run it

Read first:
- `docs/v0.3-handoff-plan.md`, all of it
- `docs/decisions.md` D1–D6, D26–D28, D31, D34–D36
- `prompts/02-generate.md`: `guard.mjs`, `record.mjs`, `claim-check.mjs`, `session-start.mjs`, `lib/state.mjs`, `lib/repo.mjs`, `lib/audit.mjs`, the `deliver` and `pm` skills, the PM and persona agents
- `reports/10-validate-level-2026-11-11.md`, for how headless validation was run and costed

## Hard constraints
- **Plugin-only.** The user runs plain `claude` and only installs the plugin:
  - no launcher or wrapper process
  - no keystroke injection
  - no killing Claude
  - no editing transcripts
  - no settings written into repos
- **Runtime:** every hook, gate and wrapper script is Node, like the existing hooks. No new runtime dependencies. It must work in bash and in Windows PowerShell.
- **Mirror every plugin change in `prompts/02-generate.md`,** then confirm the code matches the spec. A change only in `plugin/` is a defect.
- **New decisions start at D37.** Add notes to D1, D2, D26 and D28 where this phase changes them.
- Develop and test with `claude --plugin-dir ./plugin`. Don't install, update or uninstall the plugin.
- **No commits, pushes, tags or marketplace changes. I commit after each part.** Repo files you may write:
  - `prompts/02-generate.md`
  - `plugin/**`
  - `tests/**`
  - `docs/decisions.md`
  - `docs/release-checklist.md` (Part 4)
  - `docs/v0.3-handoff-plan.md` (status notes only)
  - the reports named below
- **Scratch repos and a scratch home only.** Never touch real data under `~/.agent-org`.
- **Live runs:** every live part shows a plan and a cost estimate first, then waits for my go-ahead. Hard cap per part: $10.
- **Evidence over narration:** every claim cites a run, a test or `file:line`.
- **D17:** generic mechanisms only, no employer-specific content in code, docs or reports.
- Tests live in `tests/` and run with `node tests/run.mjs`, alongside the existing suites.

## Part 1: Inspect (read-only, plus small probes)

### 1a. Current flow
From the code, summarize the path from the first loose request through the level check, `deliver`, intent, approval and execution to VERIFIED, with `file:line` for each step. Mark each rule as **enforced** (a hook or a state check) or **instruction only**. Confirm or correct these two findings from the plan:
- approvals are session-scoped (`lib/state.mjs`)
- `guard.mjs` returns before any scope check once `approvalFor()` is true, and checks the main thread only

### 1b. OpenSpec
- The installed version and CLI, how it installs, and whether it runs on Windows.
- The real change-folder layout: `proposal.md`, `tasks.md`, optional `design.md`, `specs/<capability>/spec.md` deltas.
- The exact `validate` and `archive` commands, their exit codes, and what `archive` does to the change folder and to `openspec/specs/`.
- Which sections `proposal.md` actually has. Say where risk level and non-goals go (a proposal section, or the job record).
- How to detect that the CLI is missing, for the fail-closed message.
- Run it in a scratch repo. Don't assume any of it.

### 1c. PreToolUse and SubagentStop facts
- Can PreToolUse rewrite `tool_input` (`updatedInput`), or only allow, ask and deny? Docs URL plus a probe. This decides whether B4 rewrites or denies.
- Does the Bash/PowerShell `tool_input` give the full command string on both shells?
- What does SubagentStop receive for the report text (the existing A2 path)? Can it block a report that is over the cap?
- What does the payload carry that tells subagent edits from main-thread edits (`agent_type`, `agent_id`)? The job-folder guard rules depend on it.
- **Reads (S13):** does PreToolUse fire on `Read` (and Grep/Glob) for subagents, with `agent_id`, so the guard can map a read to its dispatch record? What does adding `Read` to the matcher cost in latency per call?

### 1d. Proposed design
For each of B3, B4, A, the job record and B1, give:
- the files you will add or change
- the record.mjs commands (names and arguments)
- the guard rules
- the tests

Also cover:
- the job-folder layout from S12, the branch-name sanitizing, and how `approvalFor()` falls back to session approvals for older jobs
- how a Level 1 job lands on Fast Track and a Level 2+ job on Standard (S3), and where you decide it
- what can't be enforced and stays instruction-only, with a reason for each

**Report:** write `reports/11-inspect-spec-handoff-<YYYY-MM-DD>.md`. **Stop and wait for my approval of the design.**

## Part 2: Generate (after I approve the design)

Build in this order. After each item, run `node tests/run.mjs` and stop if it fails.

### 2.1 B3: subagent reports
- **Format** in every persona and in the PM's dispatch instructions: Did / Changed (paths) / Evidence / Remaining / Risks.
- **Cap:** 50 lines. Anything longer goes to a file under the job's log directory, and the report points to it.
- **Evidence = pointers:** the exact command, its exit code, and log or report paths. Extend the A2 SubagentStop check to reject:
  - a missing section
  - "tests pass" or a similar claim with no pointer
  - a report over the cap
- **The PM** spot-checks at least one evidence pointer per report before accepting it.
- **Tests:** fixture reports that are valid, over the cap, missing a section, and that claim a pass with no pointer.
- **Dispatch slices (S13):**
  - Every PM dispatch names task ids, scenario names, owned paths and a `Context:` list of planning docs, stored in the dispatch record by `record.mjs`.
  - **Defaults:** `design.md` only for architecture-touching agents, threat models only for InfoSec, the full `tasks.md` only for the PM and QA.
  - **Guard:** a subagent Read of a planning doc not on its list is denied with "not in your dispatch slice; ask the PM". Code and tests stay unrestricted. A config flag turns enforcement off (for the Part 3 baseline only).
  - **Tests:** an in-slice read is allowed, an out-of-slice read is denied, InfoSec gets the threat model, a code read is unaffected, and the main thread is exempt.

### 2.2 B4: quiet build and test output
Build it as specified in the plan's B4 section, in Node:
- **Enforcement:** a PreToolUse rewrite or deny, per 1c. Raw `mvn`, `gradle`/`gradlew`, `npm`/`npx test`, `jest`, `tsc` and `pytest` go through the wrapper. Commands already going through it pass.
- **Summary order:**
  1. PASS/FAIL, counts and duration
  2. Up to N failures in run order (default 5)
  3. Warning count, with deprecation and flaky counted separately
  4. "X failed, showing first N, full log: `<path>`"
- **Parsers:**
  - **Java (Maven, Gradle):** test, exception line, deepest "Caused by". For compile errors, only the first.
  - **pytest:** the last traceback line plus the deepest frame in repo code.
  - **Jest:** test, assertion, first frame outside `node_modules`.
  - **tsc:** the first error per file, at most N files.
  - **Fallback:** 40 lines from the first error/failed/exception line, plus the last 20 lines.
- **The real exit code always passes through.** A parser error falls back to the generic summary. A summary never reads cleaner than the exit code.
- **Tests:** fixture logs for each toolchain:
  - 300 failures
  - a compile cascade
  - a nested Caused-by
  - a pytest traceback ending in library code
  - a flaky retry
  - unparseable output

  Assert on the summary text and the exit-code passthrough.

### 2.3 A: spec split
- **Standard (Level 2+):** OpenSpec only (S1).
  - **Gate 1:** `proposal.md`, holding the why, scope, non-goals and risk level.
  - **Gate 2:** spec deltas, `tasks.md`, and `design.md` only when the change touches architecture.
  - `openspec validate` must pass before Gate 2 and before the PR.
  - No code edits until both gates are recorded.
- **Fast Track (Level 1, S2 and S3):** a scratch `INTENT.md` in the job folder holding problem, scope, non-goals, risk level and a short Acceptance Criteria section. One approval. You can't take a Level 2+ job down to Fast Track.
- **Missing CLI:** Standard fails closed with an install message. It never falls back to Fast Track.
- **Verification:** QA and regression personas verify against the scenarios (Standard) or the acceptance criteria (Fast Track). Each one maps to a test or an evidence pointer.
- **Update** the `deliver` and `pm` skills, the PM agent and the templates. The old INTENT template is retired for Standard.

### 2.4 Job record
- **Location:** `~/.agent-org/jobs/<keyDir>/<safe-branch>/job.json`, holding:
  - job id
  - path (`fast` or `standard`)
  - spec change or INTENT path
  - handoff path
  - approvals `{gate1, gate2, specHash}`
  - Owns globs
  - phase
- **Writer:** only `record.mjs`, through explicit commands.
- **Guard:**
  - `job.json`: Edit/Write is always denied.
  - `HANDOFF.md` and `INTENT.md`: the main thread may write them, and subagents are denied.
- **`approvalFor()`:** reads the job record first, then falls back to session approvals.
- **Scope after approval:**
  - **Every edit,** main thread and subagents, is checked against Owns. Exempt: the handoff, the job log directory, `tasks.md`.
  - **Out of scope:** deny, set gate2 to null, write an audit event, and say "amend Owns and re-approve". Later edits are denied until re-approval.
  - **Spec hash** covers `proposal.md`, `specs/**` and `design.md` (not `tasks.md`). It is rechecked at the PR gate and at each handoff run. On a mismatch, gate2 is set to null.
- **Cleanup:**
  - **On VERIFIED:** once the acceptance criteria (Fast Track) or a spec link (Standard) is in the commit or PR description, delete the job folder.
  - **At SessionStart:**
    - delete job folders whose branch no longer exists locally
    - delete folders with no `job.json` that are older than 14 days
    - for a branch merged into its base, run `openspec archive`, then delete
- **Audit events** (ids and booleans only): `job_created`, `gate_approved`, `scope_violation`, `spec_hash_mismatch`, `job_cleaned`.

### 2.5 B1: handoff
- **Template:** status, evidence pointers, decisions with a reason for each, a reuse map with paths, blockers, and the single next step.
- **Links, not copies:** it links to the spec or INTENT and never copies the goal, the done criteria or the plan. Links to repo files are repo-relative.
- **Skill:** a `handoff` skill fills the template, then runs a bundled Node validator. **The validator decides validity.** It:
  - checks that required fields are present
  - checks that links resolve
  - stamps the last-updated time
  - **rejects a re-stamp of a stale handoff:** if a commit, a subagent report or a phase change happened since the last stamp, the status or next step must have changed, and the evidence must point at something newer than the stamp
- **The PM runs it** at every phase boundary and after each subagent report.
- **Persona subagents** preload their required skills through frontmatter, if 1c or the docs confirm the field exists. If not, report it and keep it instruction-only.
- **Tests:**
  - a valid handoff
  - a missing field
  - a broken link
  - a stale re-stamp
  - a subagent edit denied
  - a fresh-session resume from the handoff alone (fixture)

### 2.6 Wrap-up
- **Decisions:** D37 onward, one per S-decision that changes behavior.
- **Version:** bump `plugin.json` to `0.3.0`.
- **Checks:**
  - `node tests/run.mjs` passes
  - `claude plugin validate ./plugin` passes
  - `sync-personas --check` reports 14 × OK
- **Worked examples:** one Standard job and one Fast Track job, under `docs/examples/`, generic content.
- **README section:** the Standard/Fast Track split, the job folder and the handoff.
- **Report:** `reports/02-generate-v0.3.0-<YYYY-MM-DD>.md`. **Stop.**

## Part 3: Validate (cost-gated, ≤ $10)
Run headless in scratch repos. Each check reports pass/fail, with evidence:
1. **Standard end to end:** a Level 2 prompt → proposal → Gate 1 → specs and tasks → `openspec validate` → Gate 2 → implementation → QA against scenarios → VERIFIED → job folder cleaned up.
2. **Fast Track:** a Level 1 prompt → INTENT → approval → fix → QA against the acceptance criteria → the criteria land in the commit message → cleanup.
3. **No downgrade:** you ask for Fast Track on a Level 2 job, and it is refused.
4. **Survives /clear:** approve, `/clear`, then an edit inside Owns is allowed with no re-approval.
5. **Scope:** an out-of-scope edit by a subagent is denied and gate2 flips off. A spec text edit flips it at the next handoff run. Ticking a task does not.
6. **B4:** a failing Maven or npm run in the fixture shows only the summary in context, with the exact count and the log path.
7. **B3:** a report claiming a pass with no pointer is rejected.
8. **Handoff:** a stale re-stamp fails the validator, and a subagent's handoff edit is denied.
9. **Missing OpenSpec:** Standard stops with the install message.
10. **Dispatch slices (S13):** a generic Standard fixture with `proposal.md`, `design.md`, a threat model and `tasks.md` split across three specialists (one InfoSec). Run it twice, once with slice enforcement off and once on. Report per specialist: planning docs read, and context at the first edit. **Pass:**
    - with enforcement on, each specialist reads only its slice
    - every out-of-slice attempt is denied
    - first-edit context drops against the off run
    - the job still reaches VERIFIED
11. **Regression:** `node tests/run.mjs` passes, plus the Phase 10 level checks on two prompts.

Don't tune fixtures to make a check pass.

**Report:** `reports/11-validate-spec-handoff-<YYYY-MM-DD>.md`, with results, cost and cleanup. **Stop.**

## Part 4: Release checklist (I run it)
- Add permanent steps to `docs/release-checklist.md` for checks 1, 4, 5 and 6, plus a **Windows section**: hooks fire, the guard works, the wrapper runs under PowerShell, paths resolve, and the job folder writes. Use `pwsh` on the Mac as a stand-in, then I run it on the Windows machine.
- Print the interactive script, wait for my notes, then write `reports/release-checklist-v0.3.0-<YYYY-MM-DD>.md` ending in **GO or NO-GO for tagging v0.3.0**.
- Add a status note to `docs/v0.3-handoff-plan.md`.
- **Stop.** Tagging and the release are mine.

## Stop
After each part, print a summary of five bullets at most, and stop.
