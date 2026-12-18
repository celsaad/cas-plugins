---
name: cas-ship
description: "Ship a decided change: worktree implementer, two-reviewer loop until both approve, PR, then at most 3 CodeRabbit rounds."
disable-model-invocation: true
---

# cas-ship

Take one **decided** change (a plan section, a spec, an issue, or a clear ask) to an open pull request that two reviewers approve on its latest commit. The user merges; you never do.

## 0. Check it is decided

The arguments name the change. If they don't say what to build, ask once. If the spec still holds an open decision (a fork it leaves to someone, an unresolved question), name it and stop: the implementer builds decisions, it doesn't make them.

**Done when** you can state what to build with no open choice left.

## 1. Brief the implementer

Start one subagent (Agent tool, `general-purpose`, `isolation: "worktree"`). It knows only what the brief says, so the brief carries:

- **The spec:** where to read it (artifact, issue, file, plan section) and every decision already made, stated as rules.
- **Repo rules:** read the root and area `AGENTS.md`/`CLAUDE.md` before editing; they name the gates, the branch prefix, and the PR title and body rules. Pass every gate as the repo defines it.
- **Standing constraints** the user set for this effort (for example "no business logic changes").
- **The workflow:** the [Implementer workflow](#implementer-workflow) section below, pasted whole.
- **The report:** PR URL and branch, check results, local tests run, deviations from the spec, anything unverified. Under 400 words.

Wait for its report; your work resumes at step 2.

**Done when** the report is in hand with a PR URL.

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

Send the fixes back to the implementer (`SendMessage`, same agent, so its worktree and context carry over), or make them yourself in its worktree for small ones. Push them as one commit. Then message each reviewer (same agent) with that commit and what was fixed, deferred and answered, and ask it to review only that commit.

**Done when** both reviewers _approve_ the latest commit with no open findings. If round 3 still disagrees, stop and put the disagreement to the user.

## 3. CodeRabbit and CI

This step needs something that wakes you on PR events (the desktop app's PR monitoring: bind the PR with its PR tools). Without it, skip to step 4 and tell the user to run `/steward` or watch the PR themselves.

- **CodeRabbit: at most 3 rounds.** After the third, change code only for high-impact findings (correctness, data loss, security, tenancy, user-facing breakage). Reply to and resolve the rest briefly, since open CodeRabbit threads block merge.
- Fix red CI the change caused. For a red shard, re-run the same SHA before calling it flaky.

**Done when** CodeRabbit's rounds are used or it has no open threads, and CI is green or the user owns what is left.

## 4. Report

Tell the user once: the PR link; what reviewers and CodeRabbit raised and what changed for it; what was deferred and where; CI state; what is left for them (approval, merge).

## Implementer workflow

_Pasted whole into the implementer's brief._

1. Fetch the default branch and branch from it with the repo's branch prefix, not from the worktree's starting branch.
2. Build the change. Prove each new test fails against the bug it pins before making it pass.
3. Run the repo's pre-push gates (as `AGENTS.md` names them) until green. Use the repo's hooks as they are.
4. Commit with a message that explains the change, ending with the session's commit attribution line. Push.
5. `gh pr create --base <default branch>` with the title format and body lines the repo requires, what changed and why, deviations from the spec, and the session's PR attribution line.
6. Leave merging, auto-merge and reviewer requests to the user.
7. Report as the brief asks, then stay available: fix requests will arrive by message.
