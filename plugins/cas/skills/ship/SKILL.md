---
name: ship
description: "Ship a decided change: the repo's own ship/implement command or a worktree implementer, PR, reviewer loop until all approve, rebase, then CI and at most 3 CodeRabbit rounds."
disable-model-invocation: true
---

# ship

Take one **decided** change (a plan section, a spec, an issue, or a clear ask) to a **merge-ready** pull request: approved by every reviewer agent, rebased on the default branch and green in CI, all on the same head commit. The user merges; you never do.

From the end of step 0 the run is **unattended**: collect questions for the report. Two things still reach the user live: questions the repo's own command asks (1a), and the points where a step says to stop.

## 0. Check it is decided

The arguments name the change. If they don't say what to build, ask once. If the spec still holds an open decision (a fork it leaves to someone, an unresolved question), name it and stop: the implementer builds decisions, it doesn't make them.

**Done when** you can state what to build with no open choice left.

## 1. Implement

Look for a command or skill named exactly `ship`, or failing that `implement`, that belongs to the current repo:

- in the repo: `.claude/skills/<name>/SKILL.md` or `.claude/commands/<name>.md`;
- in a plugin that the repo's committed `.claude/settings.json` enables (`enabledPlugins`), for example `luzid-harness:ship`.

Nothing else counts: not this skill (`cas:ship`), not Claude Code's built-in `/ship`, not `mattpocock-skills` (its `implement` is generic, not the repo's own), not commands from `~/.claude` or plugins only the user enabled. Say which implementer you picked, then follow 1a if you found one and 1b if not.

**Done when** there is an open PR for the change, you hold the **evidence** (each gate's command and result, each new test's red run, and every gate or device check that could not run, marked **unchecked** with the reason) and, for 1b, the report is in hand.

### 1a. The repo's command

Run it in the main session with the Skill tool: it may need to ask the user something, and a subagent can't. Pass it the spec, every decision already made and the user's standing constraints. If only the user can invoke it, ask them to type it and resume here when it is done.

- It owns the implementation, the PR and its own checkpoints. Follow its steps as written, and put its questions to the user instead of answering them.
- It may request reviewers by its own rules. When that is a separate step, hold it for step 4.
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
- **The report:** PR URL, branch and worktree path, the evidence list, deviations from the spec. Under 400 words.

Wait for its report; your work resumes at step 2.

## 2. Review loop (main session)

Read the diff yourself against the spec first; the report is a claim, the diff is the evidence.

Pin what the reviewers need: the **fixed point** (`git merge-base origin/<default> <PR head>`, as a SHA) and the spec's full text, fetched. Read `AGENTS.md`/`CLAUDE.md` for paths it marks high-risk or gated; each one the diff touches adds its check to the correctness brief by name.

Spawn the reviewers yourself (`general-purpose`), in the background, in one message, one per lens. Each does its own reading: a reviewer is a subagent, so a review skill that starts more agents can fail inside it.

- **Standards:** the repo's documented house rules, citing the rule for each breach. Undocumented code smells are nits. Skip what tooling enforces.
- **Spec:** every decision in the spec is implemented, and nothing was built that it didn't ask for. Quote the spec line for each finding.
- **Correctness:** behaviour under the diff; edge, error and empty branches; whether each new or changed test goes red against the bug it pins. Give this one `isolation: "worktree"` and have it check out the PR head detached, since it breaks code to see tests go red. It runs targeted tests only.
- **Security**, only when the diff touches an attack surface: untrusted input, auth or tenancy, permissions, secrets, dependencies, CI workflows. It looks for exploitable paths the diff opens.

Each brief carries the PR, the head SHA, the fixed point, the spec text and the lens. It asks for findings as `file:line`, a failure scenario and a severity, ending in an explicit _approve_ or _not yet_. **Important** is a defect, a broken house rule or a missed point of the spec; **nit** is anything else. Only important findings block approval. A reviewer that lacks something reports that as a finding. Reviewers skip the slow full build; CI runs it.

When all have reported, a **round** gives each finding one disposition:

- **fix** it (nits only when cheap);
- **defer** it: add it to a _Deferred_ list in the PR body;
- **answer** it, with the reason it stands.

Send the fixes back to the implementer (`SendMessage`, same agent, so its worktree and context carry over), or make them yourself in its worktree for small ones. After 1a there is no implementer to message: make them yourself, on the PR's branch. Push them as one commit. Then message each reviewer (same agent) with that commit and every disposition, and ask it to review that commit and confirm each answered finding stands answered.

**Done when** every reviewer _approves_ the head commit with no open important finding. If round 3 still disagrees, stop and put the disagreement to the user.

## 3. Rebase, CI and CodeRabbit

Any code change in this step voids approval: send it to the reviewers as a round, counted afresh from 1.

1. **Rebase.** Fetch, and if the default branch has moved, rebase onto it in the worktree that holds the branch, then push with `--force-with-lease`. Approval carries over a rebase that `git range-diff` shows left every commit unchanged; a conflict resolution is a code change. Rebase again only if the PR later conflicts with the default branch; otherwise a newer default branch goes in the report.
2. **CI.** Run `gh pr checks --watch` in the background on the head commit. Checks can take a minute to register after a push; a repo with no CI is reported as such. Fix red CI the change caused. For a red shard, re-run the same SHA before calling it flaky. Stop and report when the same failure survives two fixes, or the diff can't explain it.
3. **CodeRabbit**, if the repo uses it: at most 3 rounds, counting any the repo's command already handled. After the third, change code only for high-impact findings (correctness, data loss, security, tenancy, user-facing breakage). Reply to and resolve the rest briefly, since open CodeRabbit threads block merge. Waiting for it needs something that wakes you on PR events (the desktop app's PR monitoring: bind the PR with its PR tools). Without that, handle the threads already open once CI finishes, and have the report tell the user to run `/steward` or watch the PR for later ones.

**Done when** the PR is merge-ready on its head commit, and CodeRabbit's rounds are used, it has no open threads, or it is handed to the user; or a stop above fired.

## 4. Request reviewers

If the PR is merge-ready, run any reviewer request you held in 1a, so people are asked to read the final code. Otherwise leave it held and say so in the report.

## 5. Report

File the deferred findings in the repo's open follow-ups issue, citing this PR (check it is open with `gh issue view N --json state`); with none open, list them and propose where they go.

Then tell the user once:

- the PR link, which implementer ran, and whether it is merge-ready on its head commit or what stopped it;
- what the reviewers and CodeRabbit raised, and what changed for it;
- every **answered** finding with its reason, since those are where a reviewer was overruled;
- what was **deferred**, and where;
- every **unchecked** gate or device check, and why;
- CI state, and whether the default branch has moved since the rebase;
- who was asked to review, if anyone, and what is left for them (approval, merge);
- the questions collected during the run.

## Implementer workflow

_Pasted whole into the implementer's brief._

1. Fetch the default branch and branch from it with the repo's branch prefix, not from the worktree's starting branch.
2. Build the change. Prove each new test goes red against the bug it pins before making it pass, and keep that output.
3. Run the repo's pre-push gates (as `AGENTS.md` names them) until green. Use the repo's hooks as they are. A gate or device check that can't run here goes down as **unchecked**, with the reason.
4. Commit with a message that explains the change, ending with the session's commit attribution line. Push.
5. `gh pr create --base <default branch>` with the title format and body lines the repo requires, what changed and why, deviations from the spec, an **Evidence** section (each gate and its result, each new test's red run, everything unchecked), and the session's PR attribution line.
6. Leave merging, auto-merge and reviewer requests to the user.
7. Report as the brief asks, then stay available: fix requests will arrive by message.
