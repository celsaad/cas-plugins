# cas-plugins

Personal Claude Code plugin marketplace.

| Plugin | Skills |
| ------ | ------ |
| `cas`  | `/cas:ship` |

`ship` takes one decided change to a merge-ready PR: approved by reviewer agents, rebased and
green in CI on the same head commit. It briefs its reviewers itself and needs no other plugin.

If the current repo has its own `ship` or `implement` command (in `.claude/`, or from
a plugin its `.claude/settings.json` enables), `/cas:ship` uses it for the implementation
and adds its review loop on top. Otherwise a subagent implements the change.

## Install

```bash
claude plugin marketplace add celsaad/cas-plugins
claude plugin install cas@cas --scope user
```

For a remote (cloud) environment, put the same two lines in the environment's
setup script. Your local `~/.claude` is not available there.
