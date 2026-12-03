# Phase 12: hands-free refresh (v0.3.1)

v0.3.0 is tagged: spec split, job record, handoff (Phase 11). This phase builds B2 from `docs/v0.3-handoff-plan.md`.

**Compaction is the refresh.** The handoff is brought up to date before compaction, and reloaded right after it and on every new session.

**Goal:**
- A long job runs with no human babysitting: threshold → handoff → compaction → resume at the right next step.
- The same reload works after `/clear` and on a fresh `claude` the next morning.
- Three audit events show the context % at each step, so the 45/60 numbers can be tuned with data.

Nothing else: no token accounting (S10), no cost per change, no launchers or restarts.

Work in four parts and **stop after each** so I can commit:
1. Inspect: verify every hook and settings fact this design depends on, then the proposed design
2. Generate
3. Validate: low-threshold tests, then one live run
4. Release checklist: interactive, includes Windows

Read first:
- `docs/v0.3-handoff-plan.md`: B2, S7–S10, S12 and the step 3 verification list
- `reports/11-inspect-spec-handoff-*.md` and `reports/11-validate-spec-handoff-*.md`
- `prompts/02-generate.md`: `claim-check.mjs`, `session-start.mjs`, `record.mjs`, `lib/transcript.mjs`, `lib/audit.mjs`, the handoff skill and validator

## Hard constraints
All of Phase 11's hard constraints apply. In addition:
- **The only file written outside the plugin and `~/.agent-org` is the global `~/.claude/settings.json`, and only its `env` block.**
  - Merge it, never overwrite it, and back it up before the first write.
  - Never write settings into a repo.
- **The scratch home applies to settings too.** Tests use a fake `HOME`, never your real `~/.claude`.

## Part 1: Inspect

### 1a. Verify (mark each VERIFIED or UNVERIFIED, with a docs URL or probe evidence)
1. The auto-compact threshold env var: its exact name (expected `CLAUDE_AUTOCOMPACT_PCT_OVERRIDE`, but one source spells it differently), its range, and what the percent is relative to. Whether a plugin can carry an `env` block itself; if it can, that beats writing the global settings.
2. **PostToolUse:** can it return `additionalContext` that the model sees before its next step? Which matcher fires on all tools?
3. **PreCompact:** its inputs (trigger auto/manual, `transcript_path`). Can it add or change compaction instructions?
4. **Custom compaction instructions:** how to tell auto-compaction what to keep (a CLAUDE.md section, a hook output, a setting). Which of these a plugin can provide without touching a repo.
5. **SessionStart:** the `source` values and matchers (`startup`, `resume`, `clear`, `compact`), the output limits, and whether `additionalContext` arrives before the first model turn.
6. **Stop and SubagentStop:** block with a reason, `stop_hook_active` semantics, and what happens when two Stop hooks both block (this confirms S7's merge is needed).
7. **Token usage:** which fields in `transcript_path` entries hold usage (input, cache read, cache creation, output), which entry is the latest, and how subagent usage appears. How to get the model id, and the context window for each current model, including 1M-context variants.
8. **Windows:** which shell runs hook commands. The command form for a fallback that prints "agent-org needs Node 20 or later" when `node` is missing, tested on bash and on `pwsh`.

### 1b. Proposed design
For each item below, give the files, the state, the hook wiring and the tests:
- **Window and percent:** lookup by model id, config override, unknown model → the smaller window.
- **Token hook:**
  - 45% by default, configurable
  - fires once per compaction cycle
  - state lives in the session dir, and resets on SessionStart `compact`
- **Merged Stop hook (S7):** the claim check and the handoff-staleness check give one block with every reason. `stop_hook_active` is honored once.
- **PreCompact:** stale → mark it in the handoff status and in the audit.
- **Compaction instructions:** keep the job id, the handoff path, the phase and open approvals, using the mechanism from 1a.4.
- **SessionStart:**
  - `startup`, `clear`, `compact`: full load (the handoff, the linked spec or INTENT, and "resume from the handoff's next step")
  - `resume`: a one-line pointer
  - other branches: a one-line notice
  - fail open
- **Settings-merge:**
  - writes the verified var at 60, once per machine, with merge and backup
  - a one-time notice that it applies from the next session
  - README instructions for changing or removing it
- **Missing-Node fallback:** for every hook command.
- **Audit events:** `threshold_crossed`, `handoff_run` and `compaction`, each with the context % and the window used.

**Report:** `reports/12-inspect-refresh-<YYYY-MM-DD>.md`. **Stop and wait for my approval of the design.**

## Part 2: Generate
- Implement the approved design in `plugin/`, mirrored in `02-generate.md`.
- **Pure functions with unit tests:**
  - usage → context %
  - model id → window
  - "should fire" (threshold, last crossing, last compaction)
  - "handoff stale" (stamp vs last crossing)
- **Fixture transcripts** for 200k and 1M windows, an unknown model, a crossing, a second crossing before compaction (no refire) and a crossing after compaction (refire).
- **Merged Stop hook tests:**
  - a claim-check reason alone
  - a stale handoff alone
  - both together
  - `stop_hook_active` set → allow
- **Settings-merge tests:**
  - an empty file
  - an existing `env` with other keys kept
  - an existing var with a different value (keep it and report it, don't overwrite)
  - malformed JSON (no write, warn)
  - the backup created once
- **Missing-Node fallback:** tested on bash and `pwsh`.
- **Decisions:** add D-numbers for S7–S10. Bump to `0.3.1`. README section: how refresh and resume work, the 45/60 settings and how to change them, and the note that a manual `/clear` reloads the same way.
- **Checks:** `node tests/run.mjs`, `claude plugin validate ./plugin`, `sync-personas --check`.
- **Report:** `reports/02-generate-v0.3.1-<YYYY-MM-DD>.md`. **Stop.**

## Part 3: Validate (cost-gated, ≤ $10)
1. **Low-threshold live run:** config sets the hook to 5% and compaction to 10%, on a Standard job in a scratch repo. The run must show, in order:
   1. `threshold_crossed`
   2. the injected instruction
   3. the handoff skill run, with the validator passing
   4. `handoff_run`
   5. compaction at the configured threshold
   6. `compaction`
   7. the SessionStart reload
   8. the next action matching the handoff's next step

   Evidence comes from transcript line numbers and audit lines.
2. **Stop block:** over the threshold with a stale handoff, the stop is blocked once, the handoff runs, and then the stop is allowed. No loop.
3. **Big jump:** a fixture or probe pushes past both thresholds in one step. PreCompact marks the handoff stale, and the resumed session sees that note.
4. **/clear and next morning:** a manual `/clear`, then a fresh `claude` in the same repo and branch. Both load the handoff. `resume` gives only the pointer.
5. **Other branch:** check out another branch and start a session. You get the one-line notice and no load.
6. **Settings:** on a fresh fake `HOME`, the first session writes the env var and shows the notice once. A second session doesn't rewrite it.
7. **Regression:** Phase 11's checks 1, 4 and 5, plus `node tests/run.mjs`.

**Report:** `reports/12-validate-refresh-<YYYY-MM-DD>.md`, with the event timeline, the context % at each event, cost and cleanup. **Stop.**

## Part 4: Release checklist (I run it)
- Add permanent steps for checks 1, 2 and 4, plus Windows:
  - the missing-Node message
  - hooks firing under PowerShell
  - settings-merge on the Windows `~/.claude/settings.json`
- Print the interactive script, wait for my notes, then write `reports/release-checklist-v0.3.1-<YYYY-MM-DD>.md` ending in **GO or NO-GO for tagging v0.3.1**.
- Add a status note to `docs/v0.3-handoff-plan.md`. **Stop.**

## Stop
After each part, print a summary of five bullets at most, and stop.
