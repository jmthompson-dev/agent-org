# agent-org

**A Claude Code plugin that enforces an AI-native engineering workflow: from the engineer's intent, to an approved plan, to verified code.**

Plain Claude Code will happily take a one-line request, change a dozen files, and report "tests pass" without running them. agent-org puts controls around that:

- **Every change is sized first.** A fixed 15-question level check maps each request to Level 0–3. Small fixes stay fast; multi-file, API, schema, auth, infra or production work escalates. Hooks block file edits until the check has run.
- **Bigger work needs a plan you approve.** A Principal Project Manager agent writes an intent (goal, acceptance criteria, risks, file ownership), asks only the questions it can't answer from the repo, and the engineer approves before anything is built. Main-thread edits at Level 2+ are blocked until an approval is recorded.
- **The right specialists, and only those.** 13 specialist agents (architects, developers, QA, InfoSec, DevOps, platform, cloud, AI/ML, product, UX) are assigned only when a task needs them, and run in parallel when their parts are independent and own separate files.
- **Claims must be backed by evidence.** "Tests pass" with no matching command in the turn is blocked. Specialists must back a PASS with a successful command. File citations must point at files actually opened. At Level 3, an independent QA agent reproduces the key claims.
- **Everything is on the record.** A hash-chained, tamper-evident audit log records dispatches, results, levels and guard decisions (metadata only, no code or prompts). Nothing is committed or pushed without the engineer asking.

## Status

| | |
|---|---|
| Version | 0.2.4 (tagged releases from 0.2.0) |
| Tests | 419 automated tests across 5 suites (`node tests/run.mjs`) |
| Validation | Live release checklists for every version in `reports/`; level classification consistent across 5 prompts × 10 runs |
| Known gaps | Listed honestly in [`plugin/README.md`](plugin/README.md#known-enforcement-gaps) |
| Next | v0.3: engineering memory (corrections, decisions, templates). See [`docs/v0.3-plan.md`](docs/v0.3-plan.md) |

Install and full behavior: [`plugin/README.md`](plugin/README.md). Design rationale: [`docs/decisions.md`](docs/decisions.md).

## Repository layout

| Path | What lives there |
|---|---|
| `plugin/` | The plugin: agents, skills and hooks |
| `tests/` | Automated tests for the hooks (`node tests/run.mjs`) |
| `reports/` | Validation evidence: inspection findings and release checklists for each version |
| `docs/` | Design decisions, the release checklist and the v0.3 plan |
| `scripts/` | Maintainer tooling: syncs the specialist personas from [agent-personas](https://github.com/jmthompson-dev/agent-personas), pinned to a commit |

## Branching

`development` → `production`. Each release is tagged on `production` (`v0.2.0`, `v0.2.1`, ...).
