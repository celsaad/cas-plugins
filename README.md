# cas-plugins

Personal Claude Code plugin marketplace.

| Plugin | Skills |
| ------ | ------ |
| `cas`  | `/cas:cas-ship` |

`cas-ship` runs `mattpocock-skills:code-review`, so install that plugin too.

## Install

```bash
claude plugin marketplace add celsaad/cas-plugins
claude plugin install cas@cas --scope user
claude plugin install mattpocock-skills@claude-plugins-official --scope user
```

For a remote (cloud) environment, put the same three lines in the environment's
setup script. Your local `~/.claude` is not available there.
