# agent-org

A Claude Code plugin that adds a Principal Project Manager and 13 specialists, built from the [agent-personas](https://github.com/jmthompson-dev/agent-personas) catalog, plus a level-based escalation workflow with an approval-gated intent file.

Plain Claude stays your main agent. Small work stays small. Bigger or riskier work goes through a plan you approve first.

## Install

```bash
claude plugin marketplace add <path-or-URL-of-the-agent-org-repo>
claude plugin install agent-org@agent-org
```

## What it does

- **14 agents** (`agent-org:<id>`), each one a verbatim persona pinned to an `agent-personas` commit, plus a short Claude Code runtime binding. Every model is pinned (Opus for the PM, solutions, AI/ML research and InfoSec architects; Sonnet for the rest). No agent has the `Agent` tool, so nothing nests.
- **`deliver` skill**: the only skill Claude loads on its own. PM writes an intent → you approve → the main thread dispatches the assigned specialists → validation → report.
- **User-only skills:** `/agent-org:pm <task>`, `/agent-org:architecture-review <scope>`, `/agent-org:security-audit <scope>`, `/agent-org:release-validation <candidate>`, `/agent-org:audit-verify [repo]`.
- **Hooks:** a `SessionStart` rule card with the levels (plus an audit check), a `UserPromptSubmit` nudge that fires when a prompt mentions a hard trigger (auth, secrets, data, infra, delivery, cross-service, change), a `PreToolUse` guard (see Enforcement), a `PostToolUse` recorder (edit ledger, dispatch audit, approvals, scope counter), a claim check on every `Stop` and `SubagentStop`, and team-event auditing.

## Levels

| Level | What | Handling |
|---|---|---|
| 0 | Question, lookup, docs typo | Main thread, no agents |
| 1 | ≤ 2 files, no trigger; copy-only text changes; bug fixes that restore intended behavior | Level check, then do it and run the tests |
| 2 | > 2 files or modules, API/contract, schema/migration, dependency, auth, secrets, CI/CD or infra, cross-service, user-visible behavior (what the user can do or what the system returns) | PM → intent → **your approval** → triggered specialists |
| 3 | Auth redesign, sensitive data, prod data migration (moving, transforming, deleting or backfilling existing production data), multi-service architecture, prod release, major AI/ML platform work | Level 2 + independent QA and InfoSec, durable evidence, approval before release |

A trigger sets the minimum level, and unsure counts as yes.

**Level check (v0.2.2).**
- **The call:** before the first file edit of each request, the main thread runs `node <plugin>/hooks/record.mjs --level-check "files=n api=n …"`, answering the 15 Level 2 and Level 3 triggers with y, n or ? (unsure).
- **The mapping:** a fixed function maps the answers. Any Level 3 y/? gives 3; else any Level 2 y/? gives 2; else 1.
- **What the guard does:** it records the check for that request (`prompt_id`) and audits a `level` event (the level, its source and the answers as booleans). It lets this one command run without a prompt, denies the check when it's chained with other commands ("run it as its own call"), and denies an edit in the repo when the check is missing or maps to Level 2+. `files` also takes a file count (more than 2 → yes).
- **D4:** a later check never lowers a request's level.

## Intent files

Saved to `~/.agent-org/intents/<repo key>/<YYYY-MM-DD>-<slug>-<session prefix>.md`, at a path `hooks/record.mjs --intent-path <slug>` prints. The **repo key** is the normalized `origin` remote (e.g. `github.com/acme/app`, stored as `github.com__acme__app`), else the alphabetically first remote, else `local-<hash of the top-level path>`; two repos that share a name no longer share intents, audit log or approvals. Each intent records its `**Repo key:**`, `**Top level:**` and owning `**Session:**`: its approval counts only in that repo, and the guard denies writes to an intent another session owns, so two sessions never overwrite each other's intent. v0.2.0 intents under `~/.agent-org/intents/<basename>/` stay readable but no longer record an approval; save a new intent to continue one. After `/clear` (a new session) a new intent that continues an old one records `**Supersedes:** <old path>`. They live outside your application repos and outside `~/.claude`, which Claude Code protects from agent writes. Status moves PROPOSED → APPROVED → IMPLEMENTED → VERIFIED, and approval is recorded in the file's approval log. VERIFIED needs every acceptance criterion met, or waived by you in the approval log. The main thread never commits, pushes or tags unless you ask in that session; after VERIFIED it offers to.

## Force escalation

`/agent-org:pm <task>` runs the workflow at Level 2 or higher, whatever the classifier would say.

## Debug logging

Set `AGENT_ORG_HOOK_DEBUG=1` to append JSON lines to `~/.claude/agent-org/hook-debug.jsonl`:
- the prompt hook: timestamp, the payload's top-level key names, prompt length, matched groups, and whether it was a background-agent notification;
- the guard (`"hook":"guard"`): timestamp, tool name, `agent_type` if present, decision (`ask`/`deny`/`none`) and the matched rule names.

Prompt text, commands and file paths are never logged.

## Verification at every level

- **Claim check** (`Stop`, every level): a sentence in Claude's final message that claims verification ("tests pass", "I ran", "build succeeds", "verified", "no errors", "N/N passed") needs a successful matching command in the same turn (in a turn with no tool calls, or whose only calls save the intent, the previous turn's command counts). Relayed specialist claims (every word, bar a few fillers like "the" and "other", found in one sentence of a specialist's report, from an agent whose stop passed its check, or a teammate's idle report), quoted text, and negated ("none of", "not yet"; judged per `;` clause), hypothetical, future-tense, hedged or estimated sentences ("roughly", "probably", "chance") are skipped, as are status lines ("Status:", "marked VERIFIED"), "verified" as an adjective ("the verified fix"), purpose clauses ("Goal:", "so that") and list items whose bold label is hedged or negated ("**Likely cause (not run yet):**").
- **Citation check:** every `path:line` citation in the final message must name a file opened this session (Read, Edit, Write, NotebookEdit, or a single-purpose `cat`/`head`/`tail`/`sed -n`/`grep`/`rg`/`nl`) or seen in successful Grep, Glob or Bash output (including the file of a single-file Grep that shows numbered lines), or as a `path:line` pair in Read output, by the main thread or a specialist. Bare paths, planned files, URL routes and negated or future-tense sentences aren't checked. It catches invented or unopened files cited with a line, not misread lines.
- **Block once:** a failed check continues the turn with the reason (shown as "Stop hook feedback"); on the second stop it only warns.
- **Report contract** (`SubagentStop`, `SubagentHandback`): agent-org specialists start their report with `Outcome: PASS | FAIL | BLOCKED | SKIPPED | NOT RUN`, and a PASS needs a successful command in their own transcript (for agents with no shell, any successful tool call). When a specialist reports through `SubagentHandback`, the report is read from that message. If the first line has no outcome, the last `Outcome:` line is used and the missing first line is flagged separately. The PM is exempt: it returns an intent, saved as is.
- **Level 3:** the independent QA reviewer reproduces the key claims before VERIFIED (a fresh QA instance if the reviewer wrote code or tests in the job). No extra auditor agent.

## Parallel work

Parallel specialists share one working tree. The PM marks tasks parallel only when they own disjoint files ("Owns" column), don't consume each other's interface (or it's pinned in the intent) and each is worth a specialist. A ledger records which agent changed which file; the guard denies an edit to a file another agent of the same parallel group already changed (same dispatch turn, or, when that id is missing, an agent that hasn't finished yet). Files under an agent's own session scratchpad (`scratchpad_dir`) are outside the shared tree: not ledgered, counted or denied. Before validation, `deliver` checks the ledger against "Owns" and `git diff`. Any collision stops the job and goes back to the PM for a sequential rerun and a new approval. There is never a fixer agent. (v0.2.3: a file changed by several agents of the same type, each finished before the next began and none a teammate, prints `SEQUENTIAL same-type: <file> (<id1> then <id2>)` in `--ledger` instead of `COLLISION`; it isn't counted in `collision flags:`, and the main thread accepts it only for planned tasks or logged small fixes on files in that task's Owns.) After approval the main thread doesn't change the plan itself: edits to an approved intent outside the status line, approval log, evidence, validation, `## Plan fixes` and `## Owner conditions` are audited as `intent-edited-after-approval`. v0.2.3 adds two detect-only audit flags: `plan-fix-logged` (that edit has a matching `PLAN-FIX` entry; a PM plan fix needs no new approval) and `owner-condition-open` (Status set to `VERIFIED` with an unchecked owner condition).

## Agent teams (optional, experimental)

A justified fallback, not a default: the PM may mark a task group `Mode: team` only when a hand-off can't be written down up front, and you approve the mode at the normal gate. It needs `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` and an interactive session; in-process teammates only. Without an approved team mode, the guard denies any named `agent-org:*` dispatch (a named call would start a team). Teammate hooks carry the teammate's name as `agent_type`, so every check maps the teammate back to its `agent-org:*` type through the dispatch record. Teammates run in auto permission mode, so the guard denies them ask-list commands (commit, push, deploy, …) instead of asking: they report to the lead, and the lead asks you. The same deny applies to every agent-org subagent. With the flag set, any named dispatch starts a team, including plain Claude's or another plugin's, so the guard asks before a named non-agent-org dispatch that passes no `isolation` (audited as `guard-ask`). **Caveat:** in auto mode an `ask` may not reach you; keep the teams flag out of settings if you run in auto mode.

## Audit log

Hooks append to `~/.agent-org/audit/<repo key>.jsonl` (v0.2.0 logs named by the repo basename stay readable and verified): dispatches (with the resolved model), results (outcome, command counts, flags), collisions, guard denies and team-start asks, claim flags and team events. Metadata only: never prompts, commands, file content, messages or report text. Each line is hash-chained to the previous one; a head record in `~/.agent-org/state/` catches an edited last line or a truncated tail. Files rotate at 10 MB to `<repo>.jsonl.<n>` with the chain carried across. Each session start fully verifies the active file (at most 10 MB) and the head record, and warns in the terminal if either is broken; rotated files are fully checked only by `/agent-org:audit-verify`. A specialist conflict is recorded as its `result` line with outcome `BLOCKED`. **Tamper-evident, not tamper-proof:** the model can still reach the files through Bash, behind a guard `ask`.

## Scope guard

**In the working directory's repo (v0.2.2; v0.2.5 adds subagents):** an edit by the main thread **or any subagent** (subagent hooks carry the dispatching request's `prompt_id`, so a subagent is judged by that request's check and file count) is **denied** in any of these cases, unless an approval for the repo is active:
- the request has no level check;
- the check maps to Level 2+;
- the edit would be the request's third file (v0.2.3: docs-only paths aren't counted toward this floor: `.md`, `.mdx`, `.rst` or `.txt` files (other files in `docs/` still count), with no risky kind; prompt files such as `SKILL.md`, `CLAUDE.md`, `.md` under `agents/`, `skills/`, `commands/`, `hooks/`, `.claude/`, and `requirements*.txt`, `constraints*.txt`, `CMakeLists.txt` still count; v0.2.4: a docs-only edit whose old or new text has auth, secret, credential or infra terms, e.g. `auth token`, `API key`, `password`, `OAuth`, `Terraform`, `CI/CD`, is denied and makes the request Level 2 by itself);
- the edit touches a risky path (migration, CI, IaC/k8s/helm, auth).

The last two raise the request to Level 2 (a `level` event with source `floor`). Files are counted per request (`prompt_id`). Errors fail open.

**Other repos, and payloads without a `prompt_id`:** a main-thread edit that would make more than 3 distinct files edited in the session, or the first edit of each risky kind, gets an `ask`. Once an edit of a kind has gone through, later files of that kind don't ask again.

**Exempt:** paths outside the working directory's repo from the level gate, and `~/.agent-org/` and the scratchpad from both. Approving an intent (`**Status:** APPROVED`) records the approval for the session: it survives resume and compaction, not `/clear` or a fork. **v0.2.5:** an active approval waives the Level 2+ deny and the floors, never the level check itself: every request still needs its own check. The approval ends when its intent is set to `VERIFIED` (job done) or back to `PROPOSED` (re-plan), so it can't carry over to later, unrelated work; setting `APPROVED` again starts a new one. A subagent denied for a missing check or an unapproved Level 2+ request is told to stop and report to the main thread, which can run the check.

## State files

`~/.agent-org/state/<session_id>/` holds approvals, the scope counter, risky kinds seen, level checks and per-request files, dispatch and finish records, and the edit ledger; `~/.agent-org/state/audit-<repo key>.head` holds the audit head records. Safe to delete when no session is running: deleting resets approvals and counters, and a deleted head record means the next check can't detect tail edits made before it.

## Persona sync (maintainers)

From the repo root, not shipped in the plugin:

```bash
node scripts/sync-personas.mjs --check            # OK / DRIFT / MISSING / NEW / DESC, and whether the persona branch is ahead of the pin
node scripts/sync-personas.mjs --bump <sha>       # rewrite canonical blocks, plugin.json personasCommit, and the persona parts of each description
```

Agent descriptions read `Use for <persona's Use for> <agent-org clause> Not for <persona's Not for>`. Change routing text in agent-personas, then bump; `DESC` means a description no longer matches its persona.

`--personas <path>` overrides the default `~/git/agent-personas`. The script never fetches or modifies the persona repo.

## Enforcement

**Enforced by the `PreToolUse` guard** (`hooks/guard.mjs`). It returns `ask` or `deny`, and fails open. Its one `allow` is for the main thread's exact level-check command (v0.2.2), which only prints the level the answers map to:
- **Risky shell commands → ask (main thread) or deny (agent-org specialists).** Bash and PowerShell commands are split on `&&`, `||`, `;`, `|`, `&`, `$(…)` and backticks, and normalized (env assignments, `sudo`/`timeout`/`env`-style wrappers, absolute executable paths, `git -C`/`--git-dir`, `sh -c`, `eval`, `pwsh -Command`/`-EncodedCommand`). Any segment matching git `commit`/`push`/`merge`/`rebase`/`reset --hard`/`clean`/`tag`/`branch -D`, `gh pr create|merge`, `gh release create`, `gh repo delete`, kubectl/helm/terraform mutations, gcloud/aws/az create/delete/update/deploy, `cf push|delete`, `rm -r` or `Remove-Item -Recurse` asks first, naming the pattern. From an agent-org specialist (subagent or teammate) the same match is denied: specialists may run in auto permission mode, where an ask may never reach you, so they report the command and the main thread asks.
- **QA edits only tests.** `Edit`/`Write`/`NotebookEdit` calls from `agent-org:quality-assurance-architect` are denied unless the path is a test path (`test/`, `tests/`, `__tests__/`, `spec/`, `specs/`, `fixtures/`, `testdata/`, `src/test/`, `*.test.*`, `*.spec.*`, `*_test.*`, `test_*.*`). QA reports the needed change instead.
- **Parallel collisions, teams, the audit log and scope growth** (v0.2): the same-group edit deny, the team gate, an `ask` on tool calls that touch `~/.agent-org/audit/` or `~/.agent-org/state/`, and the scope guard, described above.
- **Intent ownership** (v0.2.1): a write to an existing intent whose `**Session:**` line names another session is denied, and so is a `Write` over an existing intent that records no owner. Every guard deny, including the specialist command deny and the QA path deny, is audited as `guard-deny`.

**Recommended in your user `settings.json`** (plugins can't ship permission rules): `permissions.ask` rules for the same commands, e.g. `Bash(git push *)`, `PowerShell(git push *)`, and `permissions.allow` `Edit(~/.agent-org/intents/**)` so intent files save without a prompt. Use `Edit(…)`: `Write(path)` rules are accepted but never match. Never a bare `Write` or `Edit`. The rules are the primary layer; the guard catches the spellings they miss (`git -C . push`, `/usr/bin/git push`, `sh -c '…'`).

In non-interactive runs (`claude -p`) an `ask` has no one to answer it, so the call is denied.

## Known enforcement gaps

- **The approval gate and blocking questions are instruction-only.** Nothing technically stops implementation before you approve.
- **QA can still change application code through Bash** (`sed -i`, redirects). The guard scopes only its `Edit`/`Write`. Specialists' "no deploy, no push" rules are enforced by the guard's deny for the commands it can see, and InfoSec/Product `Write` "for test artifacts only" is instruction-only.
- **The guard reads command text.** It can't see git aliases, scripts or Makefiles that run git themselves, interpreter one-liners (`python -c "os.system(...)"`), or commands built from variables (`$CMD push`). A quoted mention such as `echo "git push"` is correctly not treated as a command.
- **The prompt hook is a nudge, not a gate.** Prompts that never mention a trigger rely on the rule card and the model's judgment.
- **Bash edits aren't counted or attributed** (`sed -i`, redirects, scripts): the scope counter and the ledger see only Edit, Write and NotebookEdit.
- **Citation checks miss paths built from variables or globs** and bare-path mentions, and check that a file was opened or seen, not that it was read correctly.
- **Intent ownership needs the `**Session:**` line.** An intent saved without it (or a v0.2.0 intent) is protected only from a blind `Write`; an `Edit` from another session still goes through. v0.2.0 intents never approve.
- **Teammate relays** count a teammate's idle report as finished, even when no `SubagentStop` check has passed for it yet (Phase 6c recorded teammates as finished only at shutdown).
- **Teammates without a dispatch record** (the mapping failed) fall back to v0.1 checks; the `git diff` comparison against "Owns" remains.
- **Connector text can appear inside tool output.** Agents treat it as data, not instructions.
