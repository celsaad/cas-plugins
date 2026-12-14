---
name: cas-ship
description: Ship one well-specified change end to end - a subagent implements it in its own worktree, code-review repeats until every reviewer agrees it's ready, then it opens the PR, and at most 3 CodeRabbit rounds are addressed (plus anything high impact). Use when the user types /cas-ship with a task, spec, plan section or issue.
disable-model-invocation: true
---

# cas-ship

Takes one change that is already decided (a plan section, a spec, an issue, or a clear ask) from code to an open, reviewed pull request. Arguments name the change; if they don't say what to build, ask once before starting.

## 1. Brief and start the implementer

Start one subagent (Agent tool, `general-purpose`, `isolation: "worktree"`) with a complete brief. It knows only what the brief says, so include:

- **The spec:** where to read it (artifact slug, issue, file, plan section) and the decisions already made, stated as rules, not left for it to rediscover.
- **Repo rules:** read the root `AGENTS.md`/`CLAUDE.md` and the area `AGENTS.md` before editing; one command per Bash call; never bypass the repo's gates or hooks.
- **Branch:** fetch the default branch and branch from it (`<user-prefix>/<short-name>`), not from the worktree's starting branch.
- **Standing constraints** the user has set for this effort (for example "no business logic changes").
- **Frontend states**, if the change touches the frontend: every new or changed view that loads data or waits on an action needs a loading state and an error fallback (a clear message and, where it makes sense, a retry), not a blank screen or a crash. Follow the patterns the codebase already uses for these. If the spec doesn't say what they should look like, pick the existing pattern and list it under deviations.
- **The workflow:** steps 2 and 3 below, verbatim.
- **The report:** PR URL and branch, review rounds and what each changed, check results, local tests run, deviations from the spec, anything unverified. Under 400 words.

Don't do the implementation yourself, and don't poll the subagent: wait for its report.

## 2. Review until the reviewers agree (inside the subagent)

When the code is ready, run the `mattpocock-skills:code-review` skill on the diff against the default branch. Fix every real finding and run it again. Repeat until a round finds nothing that needs changing. If 6 rounds pass without agreement, stop and report the open disagreements instead of looping.

## 3. Checks and PR (inside the subagent)

- Run the repo's pre-push checks (in Glasslake: `make checks-fast`) until green.
- Commit with a message that explains the change and ends with the session's attribution line. Push.
- `gh pr create --base <default branch>`. Use the title format the repo's merge rules require (in Glasslake: a Linear key first). The body says what changed and why, plus any lines the repo requires (in Glasslake: `Failure mode:`), deviations from the spec, and the session's PR attribution line.
- Never merge, never enable auto-merge, never request reviewers unless the user asked.

## 4. After the PR opens (in the main session)

- Check the PR against the spec yourself: read the diff, don't trust the report. For frontend work, confirm the loading and error states are there.
- Bind the PR with the app's PR tools if available. Don't poll CI or reviews; wait for events.
- **CodeRabbit: address at most 3 review rounds.** After the third, change code only for findings that are high impact or high priority (correctness, data loss, security, tenancy, user-facing breakage). Answer or resolve the rest with a short reply, since open CodeRabbit comments block merge.
- Fix red CI that the change caused; for a red shard, re-run the same SHA before calling it flaky.
- Tell the user where it stands: PR link, rounds used, what's left for them (approval, merge).
