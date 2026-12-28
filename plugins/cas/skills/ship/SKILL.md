---
name: ship
description: "Ship a decided change: the repo's own ship/implement command or a worktree implementer, two-reviewer loop until both approve, PR, then at most 3 CodeRabbit rounds."
disable-model-invocation: true
---

# ship

Take one **decided** change (a plan section, a spec, an issue, or a clear ask) to an open pull request that two reviewers approve on its latest commit. The user merges; you never do.

## 0. Check it is decided

The arguments name the change. If they don't say what to build, ask once. If the spec still holds an open decision (a fork it leaves to someone, an unresolved question), name it and stop: the implementer builds decisions, it doesn't make them.

**Done when** you can state what to build with no open choice left.

## 1. Implement

Look for a command or skill named exactly `ship`, or failing that `implement`, that belongs to the current repo:

- in the repo: `.claude/skills/<name>/SKILL.md` or `.claude/commands/<name>.md`;
- in a plugin that the repo's committed `.claude/settings.json` enables (`enabledPlugins`), for example `luzid-harness:ship`.

Nothing else counts: not this skill (`cas:ship`), not Claude Code's built-in `/ship`, not `mattpocock-skills` (this skill's own dependency), not commands from `~/.claude` or plugins only the user enabled. Say which implementer you picked, then follow 1a if you found one and 1b if not.

**Done when** there is an open PR for the change and, for 1b, the report is in hand.

### 1a. The repo's command

Run it in the main session with the Skill tool: it may need to ask the user something, and a subagent can't. Pass it the spec, every decision already made and the user's standing constraints. If only the user can invoke it, ask them to type it and resume here when it is done.

- It owns the implementation, the PR and its own checkpoints. Follow its steps as written, and put its questions to the user instead of answering them.
- It may request reviewers by its own rules. When that is a separate step, hold it until step 2 is done, then run it.
- Merging and auto-merge stay with the user, whatever it says.
- If it finishes the change without opening a PR, first make sure the work sits on its own branch, cut from the fetched default branch with the repo's prefix and holding only this change. If it doesn't, create that branch and move the edits and any commits there; never push the default branch. Then do steps 3 to 5 of the [Implementer workflow](#implementer-workflow) yourself.
- If it ends without a code change (for example it routes the work to scoping or triage), stop and tell the user. Don't fall back to 1b.

Its final report is not yours: once the PR is open and its steps are done, continue at step 2.

### 1b. A subagent

Start one subagent (Agent tool, `general-purpose`, `isolation: "worktree"`). It knows only what the brief says, so the brief carries:

- **The spec:** where to read it (artifact, issue, file, plan section) and every decision already made, stated as rules.
- **Repo rules:** read the root and area `AGENTS.md`/`CLAUDE.md` before editing; they name the gates, the branch prefix, and the PR title and body rules. Pass every gate as the repo defines it.
- **Standing constraints** the user set for this effort (for example "no business logic changes").
- **The workflow:** the [Implementer workflow](#implementer-workflow) section below, pasted whole.
- **The report:** PR URL and branch, check results, local tests run, deviations from the spec, anything unverified. Under 400 words.

Wait for its report; your work resumes at step 2.

## 2. Review loop (main session)

Read the diff yourself against the spec first; the report is a claim, the diff is the evidence.

Then spawn **two** reviewer agents in the background, in one message, each told to run the `mattpocock-skills:code-review` skill on the PR against its spec, through a different lens:

- **Standards and spec:** the repo's house rules, and whether every decision in the spec is implemented.
- **Correctness:** behaviour under the diff, edge cases, and whether each new test fails against the bug it pins.

Each brief names the PR, the branch, the spec and the lens, asks for findings as `file:line` plus a failure scenario, and ends in an explicit _approve_ or _not yet_. Reviewers skip the slow full build; CI runs it.

When both have reported, a **round** gives each finding one disposition:

- **fix** it;
- **defer** it to the repo's open follow-ups issue, citing this PR (check it is open with `gh issue view N --json state`; with none open, ask the user where deferrals go);
- **answer** it, with the reason it stands.

Send the fixes back to the implementer (`SendMessage`, same agent, so its worktree and context carry over), or make them yourself in its worktree for small ones. After 1a there is no implementer to message: make them yourself, on the PR's branch. Push them as one commit. Then message each reviewer (same agent) with that commit and what was fixed, deferred and answered, and ask it to review only that commit.

**Done when** both reviewers _approve_ the latest commit with no open findings. If round 3 still disagrees, stop and put the disagreement to the user. Once they approve, run any reviewer request you held in 1a.

## 3. CodeRabbit and CI

This step needs something that wakes you on PR events (the desktop app's PR monitoring: bind the PR with its PR tools). Without it, skip to step 4 and tell the user to run `/steward` or watch the PR themselves.

- **CodeRabbit: at most 3 rounds**, counting any the repo's command already handled. After the third, change code only for high-impact findings (correctness, data loss, security, tenancy, user-facing breakage). Reply to and resolve the rest briefly, since open CodeRabbit threads block merge.
- Fix red CI the change caused. For a red shard, re-run the same SHA before calling it flaky.

**Done when** CodeRabbit's rounds are used or it has no open threads, and CI is green or the user owns what is left.

## 4. Report

Tell the user once: which implementer ran; the PR link; what reviewers and CodeRabbit raised and what changed for it; what was deferred and where; CI state; who was asked to review, if anyone; what is left for them (approval, merge).

## Implementer workflow

_Pasted whole into the implementer's brief._

1. Fetch the default branch and branch from it with the repo's branch prefix, not from the worktree's starting branch.
2. Build the change. Prove each new test fails against the bug it pins before making it pass.
3. Run the repo's pre-push gates (as `AGENTS.md` names them) until green. Use the repo's hooks as they are.
4. Commit with a message that explains the change, ending with the session's commit attribution line. Push.
5. `gh pr create --base <default branch>` with the title format and body lines the repo requires, what changed and why, deviations from the spec, and the session's PR attribution line.
6. Leave merging, auto-merge and reviewer requests to the user.
7. Report as the brief asks, then stay available: fix requests will arrive by message.
