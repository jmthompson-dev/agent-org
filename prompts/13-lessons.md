# Phase 13: lesson capture and rule promotion (v0.3.2)

v0.3.1 is tagged: refresh (Phase 12). This phase is v0.3 slice 1 from `docs/v0.3-plan.md` §L, cut down to two things:
- **lessons from your corrections**
- **promoting a repeated correction to a `CLAUDE.md` rule, with your approval**

Report 08 showed that memory can look useful without being useful, so this phase has to prove its value against a baseline before it ships.

**Goal:**
- A correction you give once is offered as a lesson, and one word saves it.
- Saved lessons load in later sessions for that repo (and global ones everywhere), and a correction you've already given doesn't need repeating.
- A correction repeated 3 times is drafted as a `CLAUDE.md` rule. **Nothing is written to a repo without your approval.**
- A measured baseline, before and after.

**Out of scope:**
- templates (§T)
- decision records (§L4)
- incidents and bottlenecks (§L6)
- usage scoring (§P1–P2)
- pruning (§P4)
- skill promotion (S11)
- specialist-sourced lessons

Work in four parts and **stop after each** so I can commit:
1. Inspect: the correction baseline and the mechanics
2. Generate
3. Validate: the value test
4. Release checklist

Read first:
- `docs/v0.3-plan.md` §L1–L3, §L5, §P3, and the D17 rules
- `docs/v0.3-handoff-plan.md` § Phase 13 scope
- `reports/07-inspect-v0.3-2026-11-09.md` (verified mechanics: SessionStart limits, the `if` filter, `${CLAUDE_SKILL_DIR}`, overlap with auto memory)
- `reports/08-memory-value-v0.3-2026-11-09.md`, all of it: why the first design failed

## Hard constraints
All of Phase 11's hard constraints apply. In addition:
- **Privacy:** the correction scan reads your real Claude Code transcripts **read-only** and reports **counts and categories only. No prompt text, no code, no file names** in any report or log, because they include work content.
- **Storage:** `~/.agent-org/memory/{global,projects/<keyDir>}/`. Never in a repo.
- **Secrets:** the regex secret blocklist runs on every save.
- **Approval:** the only repo write is `CLAUDE.md`, and only after you approve that exact line.

## Part 1: Inspect

### 1a. Correction baseline (read-only, counts only)
- Write a Node scan script that finds likely corrections in your transcripts. Examples: a negation followed by an instruction ("no, use…", "don't…, instead…"), "we always/never…", or a revert right after an edit.
- **Report:**
  - corrections per session
  - how many repeat (the same correction in two or more sessions in the same repo, judged by a normalized fingerprint)
  - the top categories (naming, tooling, testing, structure, environment, other)
- Measure the heuristic's precision on a labeled sample that you review locally. **Only the precision number goes in the report.**
- **If repeats are rare, say so plainly.** Then recommend whether this phase is worth building, and stop.

### 1b. Mechanics (re-verify against the installed Claude Code)
- A `UserPromptSubmit` hook injecting a one-line "offer to save this as a lesson".
- SessionStart load limits, alongside the Phase 12 handoff load, and whether both fit.
- Overlap with Claude Code's own auto memory and `CLAUDE.md` loading: what we must not duplicate.
- A user-only skill for `/agent-org:remember` and `/agent-org:promote`.

### 1c. Proposed design
For each item, give the files, the storage format, the hook wiring and the tests:
- **Capture:** the hook injects "If this corrects your earlier work, offer to save it as a lesson". Claude offers a one-line lesson, and one word from you saves it with `/agent-org:remember` (which you can also run directly). Each lesson has a header: topic, `applies_when`, evidence, status, and a repeat count.
- **Load:**
  - a capped index at SessionStart for the repo scope plus global
  - a search script for the rest
  - lessons are leads: re-verify against the current code before acting (§L5)
- **Repeat detection:** a correction matching a saved lesson's fingerprint bumps its count. It's counted, not saved twice.
- **Promotion:**
  - at 3 repeats, `/agent-org:promote` drafts one `CLAUDE.md` line per lesson
  - shows a diff and waits for your yes or no
  - writes nothing otherwise
  - the outcome goes in the audit as ids only

**Report:** `reports/13-inspect-lessons-<YYYY-MM-DD>.md`. **Stop and wait for my approval.**

## Part 2: Generate
- Implement the approved design, mirrored in `02-generate.md`.
- **Unit tests:**
  - the heuristic on synthetic positive and negative prompts
  - fingerprint matching
  - the secret blocklist
  - the index cap
  - promotion writes nothing without approval
  - promotion writes exactly the approved line
- **Decisions:** add the next D-numbers. Bump to `0.3.2`. README section: what is learned, where it lives, how to remove a lesson, and how promotion works.
- **Checks:** `node tests/run.mjs`, `claude plugin validate ./plugin`, `sync-personas --check`.
- **Report:** `reports/02-generate-v0.3.2-<YYYY-MM-DD>.md`. **Stop.**

## Part 3: Validate (cost-gated, ≤ $10): the value test
- **Fixtures:** 3 generic scratch repos, each with a convention the model gets wrong by default (for example, a test-naming rule, a logging pattern, a build flag). Each one needs a correction to get right.
- **Baseline (memory off):** session 1 gets the correction, then session 2 does a similar task. Count how often the same correction is needed again.
- **With lessons:** same sequence, and the lesson is saved in session 1. Count the repeats in session 2.
- **Pass:**
  - repeats drop on at least 2 of 3 fixtures
  - no regression on the third
  - nothing saved without the one-word yes
- **Report 08 rule:** if it helps on 1 of 3 or fewer, say so and recommend not shipping. Don't tune fixtures to pass.
- **Promotion:** a lesson at 3 repeats is drafted as a `CLAUDE.md` line. Declining writes nothing. Approving writes exactly that line.
- **Regression:** Phase 12's check 1 (the refresh timeline) still passes with lessons loaded, plus `node tests/run.mjs`.
- **Report:** `reports/13-validate-lessons-<YYYY-MM-DD>.md`, with counts, cost and cleanup. **Stop.**

## Part 4: Release checklist (I run it)
- Add permanent steps for the capture → load → avoided-repeat loop and for promotion with approval. Include Windows (the memory paths resolve, and the hook fires).
- Print the interactive script, wait for my notes, then write `reports/release-checklist-v0.3.2-<YYYY-MM-DD>.md` ending in **GO or NO-GO for tagging v0.3.2**.
- Add status notes to `docs/v0.3-handoff-plan.md` and `docs/v0.3-plan.md` §L.
- **Stop.**

## Stop
After each part, print a summary of five bullets at most, and stop.
