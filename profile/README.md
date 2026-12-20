<p align="center">
  <img src="https://raw.githubusercontent.com/diffverdict/diffverdict/main/assets/banner.svg" alt="DiffVerdict" width="100%">
</p>

**DiffVerdict** is a pull request review gate for the AI-coding era. Give it a diff plus the PR title and
description; it scores the change on security, risk, code quality, testing, documentation and AI hygiene,
and returns **PASS**, **REVIEW** (a human signs off) or **FAIL**, with every finding explained.
Pure Python standard library, open source under Apache-2.0.

| Repository | What it is |
|---|---|
| [**diffverdict**](https://github.com/diffverdict/diffverdict) | The engine, CLI, web UI, MCP server and integrations for GitLab, Bitbucket, Azure Pipelines, Jenkins, CircleCI, Gitea, pre-commit and Claude Code |
| [**action**](https://github.com/diffverdict/action) | The GitHub Action: `uses: diffverdict/action@v7` |

```yaml
- uses: actions/checkout@v4
  with: { fetch-depth: 0 }
- uses: diffverdict/action@v7
```

Hosted, with central policies, history and dashboards: **[diffverdict.com](https://diffverdict.com)**
