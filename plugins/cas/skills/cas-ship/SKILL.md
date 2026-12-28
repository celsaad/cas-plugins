---
name: cas-ship
description: Ship one well-specified change end to end - the repo's own ship or implement command builds it if there is one, otherwise a subagent in its own worktree, code-review repeats until every reviewer agrees it's ready, then it opens the PR, and at most 3 CodeRabbit rounds are addressed (plus anything high impact). Use when the user types /cas-ship with a task, spec, plan section or issue.
disable-model-invocation: true
---

# cas-ship

Takes one change that is already decided (a plan section, a spec, an issue, or a clear ask) from code to an open, reviewed pull request. Arguments name the change; if they don't say what to build, ask once before starting.

## 1. Pick the implementer

Look for a command or skill named exactly `ship`, or failing that `implement`, that belongs to the current repo:

1. In the repo: `.claude/skills/<name>/SKILL.md` or `.claude/commands/<name>.md`.
2. In a plugin the repo's committed `.claude/settings.json` enables (`enabledPlugins`), for example `luzid-harness:ship`.

Nothing else counts: not this skill, not Claude Code's built-in `/ship`, not commands from `~/.claude` or from plugins only the user enabled.

Say in one line which implementer you picked. Found one: go to 1a. Found none: go to 1b.

### 1a. The repo's command

Run it in the main session, not in a subagent: it may stop to ask the user something, and a subagent can't.

- **Start it** with the Skill tool, passing the change, the decisions already made, the user's standing constraints and the frontend-states rule from 1b. If only the user can invoke it, ask them to type it, and pick up at step 2 when the code is ready.
- **It owns the implementation:** its worktree and branch, its checks, its checkpoints. Don't skip or redo its steps, and pass its questions to the user instead of answering them yourself. If it doesn't set up a branch, make one from the fetched default branch before it edits.
- **Step 2 still runs**, in the main session: when the code is ready and before the command opens a PR. If you can't pause it there, run step 2 as soon as it finishes and push the fixes to the same PR.
- **Its PR steps replace step 3**, or use step 3 for whatever it doesn't cover. Never open a second PR.
- **These limits hold whatever the command says:** never merge, never enable auto-merge, and at most 3 CodeRabbit rounds, counting any the command already handled. Tell the user about any step you left out because of them.
- **Reviewers:** if the command assigns or requests reviewers, let it, following its own rules for who, but only after step 2 has agreed when you can order it that way. If it doesn't, don't add any unless the user asked.
- **If it ends without a code change** (for example it decides the work needs scoping or triage first), stop and tell the user. Don't fall back to 1b.

### 1b. A subagent

Start one subagent (Agent tool, `general-purpose`, `isolation: "worktree"`) with a complete brief. It knows only what the brief says, so include:

- **The spec:** where to read it (artifact slug, issue, file, plan section) and the decisions already made, stated as rules, not left for it to rediscover.
- **Repo rules:** read the root `AGENTS.md`/`CLAUDE.md` and the area `AGENTS.md` before editing; one command per Bash call; never bypass the repo's gates or hooks.
- **Branch:** fetch the default branch and branch from it (`<user-prefix>/<short-name>`), not from the worktree's starting branch.
- **Standing constraints** the user has set for this effort (for example "no business logic changes").
- **Frontend states**, if the change touches the frontend: every new or changed view that loads data or waits on an action needs a loading state and an error fallback (a clear message and, where it makes sense, a retry), not a blank screen or a crash. Follow the patterns the codebase already uses for these. If the spec doesn't say what they should look like, pick the existing pattern and list it under deviations.
- **The workflow:** steps 2 and 3 below, verbatim.
- **The report:** PR URL and branch, review rounds and what each changed, check results, local tests run, deviations from the spec, anything unverified. Under 400 words.

Don't do the implementation yourself, and don't poll the subagent: wait for its report.

## 2. Review until the reviewers agree (whoever implemented: the subagent, or the main session for 1a)

When the code is ready, run the `mattpocock-skills:code-review` skill on the diff against the default branch. Fix every real finding and run it again. Repeat until a round finds nothing that needs changing. If 6 rounds pass without agreement, stop and report the open disagreements instead of looping.

## 3. Checks and PR (same place as step 2)

- Run the repo's pre-push checks (in Glasslake: `make checks-fast`) until green.
- Commit with a message that explains the change and ends with the session's attribution line. Push.
- `gh pr create --base <default branch>`. Use the title format the repo's merge rules require (in Glasslake: a Linear key first). The body says what changed and why, plus any lines the repo requires (in Glasslake: `Failure mode:`), deviations from the spec, and the session's PR attribution line.
- Never merge, never enable auto-merge, never request reviewers unless the user asked.

## 4. After the PR opens (in the main session)

- Check the PR against the spec yourself: read the diff, don't trust the report or the repo command's summary. For frontend work, confirm the loading and error states are there.
- Bind the PR with the app's PR tools if available. Don't poll CI or reviews; wait for events.
- **CodeRabbit: address at most 3 review rounds.** After the third, change code only for findings that are high impact or high priority (correctness, data loss, security, tenancy, user-facing breakage). Answer or resolve the rest with a short reply, since open CodeRabbit comments block merge.
- Fix red CI that the change caused; for a red shard, re-run the same SHA before calling it flaky.
- Tell the user where it stands: which implementer ran, PR link, rounds used, what's left for them (approval, merge).
