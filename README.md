# cas-plugins

Personal Claude Code plugin marketplace.

| Plugin | Skills |
| ------ | ------ |
| `cas`  | `/cas:ship`, `/cas:review`, `/cas:panel` |

`ship` takes one decided change to a merge-ready PR: approved by reviewer agents, rebased and
green in CI on the same head commit. Its first review round is `/cas:review`, and it needs no other plugin.

If the current repo has its own `ship` or `implement` command (in `.claude/`, or from
a plugin its `.claude/settings.json` enables), `/cas:ship` uses it for the implementation
and adds its review loop on top. Otherwise a subagent implements the change.

`review` checks a pull request, a branch or uncommitted changes with independent reviewer agents:
standards, spec and correctness, plus security when the change touches an attack surface. It
confirms each important finding in the code before reporting it, changes nothing, and posts only when asked.

```
/cas:review 123
/cas:review my-branch, spec in docs/my-spec.md
/cas:review uncommitted
```

`panel` reviews a design doc, plan or spec with a panel of independent reviewer agents: by
default 5 staff engineers, one of them a contrarian who argues for cancelling it, over 3 rounds.
It revises the doc between rounds and reports what is still open. By default it starts about 15
agents. It is not for code diffs or pull requests.

```
/cas:panel docs/my-design.md
/cas:panel docs/my-design.md, 2 rounds, 4 seats, background in docs/research/
```

## Install

```bash
claude plugin marketplace add celsaad/cas-plugins
claude plugin install cas@cas --scope user
```

For a remote (cloud) environment, put the same two lines in the environment's
setup script. Your local `~/.claude` is not available there.
