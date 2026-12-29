<p align="center">
  <img src="https://raw.githubusercontent.com/diffverdict/diffverdict/main/assets/banner.svg" alt="DiffVerdict" width="100%">
</p>

## A verdict on every pull request

**DiffVerdict** is a pull request review gate built for the AI-coding era. It reads a pull request (the
diff, the title and the description) and answers with one word:

| | |
|---|---|
| ✅ **PASS** | Safe to merge on the evidence. |
| 🟠 **REVIEW** | A human should look first; the comment says where and why. |
| ⛔ **FAIL** | A blocking problem: a committed secret, injection reachable from user input, a pasted chat transcript, or a very low score. |

Every finding comes with a plain explanation and a concrete fix. It's open source (Apache-2.0), pure
Python standard library (nothing to install but Python), and it runs in your own CI. **No account and no
sign-up needed.**

## How it works

<p align="center">
  <img src="https://raw.githubusercontent.com/diffverdict/diffverdict/main/docs/images/how-it-works.svg" alt="How DiffVerdict reviews a pull request" width="100%">
</p>

1. **Understand the change.** Files are classified (code, tests, docs, config, generated), comments
   are masked, moved code is recognised, and user input is traced to dangerous sinks.
2. **Score six pillars.** Security (~75 rules), risk and blast radius, testing, code quality,
   AI hygiene (pasted chat output, stubs, placeholder keys, fake tests) and documentation & intent.
3. **Decide.** A weighted score plus gates that can only make the decision stricter, with a pass
   threshold that rises with the change's risk. The details:
   [how DiffVerdict decides](https://github.com/diffverdict/diffverdict/blob/main/docs/how-it-works.md).

It is measured in the open: labelled cases including blind holdout sets, and replays of thousands of real
pull requests and commits. See the [benchmark report](https://github.com/diffverdict/diffverdict/blob/main/benchmark/REPORT.md).

## Use it in your tools

| Platform | Get started |
|---|---|
| GitHub | [`uses: diffverdict/action@v7`](https://github.com/diffverdict/diffverdict/blob/main/integrations/github/README.md) |
| GitLab | [one `include:` line](https://github.com/diffverdict/diffverdict/blob/main/integrations/gitlab/README.md) |
| Bitbucket | [a Pipelines step](https://github.com/diffverdict/diffverdict/blob/main/integrations/bitbucket/README.md) |
| Azure DevOps | [a pipeline and a build policy](https://github.com/diffverdict/diffverdict/blob/main/integrations/azure-devops/README.md) |
| Jenkins | [shared-library step `diffverdict()`](https://github.com/diffverdict/diffverdict/blob/main/integrations/jenkins/README.md) |
| CircleCI | [a job (or the orb)](https://github.com/diffverdict/diffverdict/blob/main/integrations/circleci/README.md) |
| Gitea / Forgejo | [the same action](https://github.com/diffverdict/diffverdict/blob/main/integrations/gitea/README.md) |
| Your machine | [git hooks / pre-commit](https://github.com/diffverdict/diffverdict/blob/main/integrations/git-hooks/README.md) |
| Claude Code | [plugin with a push gate](https://github.com/diffverdict/diffverdict/blob/main/integrations/claude-code/README.md) |
| Claude Desktop, Cursor, VS Code | [MCP server](https://github.com/diffverdict/diffverdict/blob/main/integrations/mcp/README.md) |
| claude.ai | [skill (zip download)](https://github.com/diffverdict/diffverdict/blob/main/integrations/claude-ai-skill/README.md) |

Or let it set itself up, from the repository you want to gate:

```bash
uv tool install diffverdict        # or: pipx install diffverdict, or in a virtual environment: pip install diffverdict
diffverdict init      # detects your CI, writes the pipeline file, lists what's left
```

## Repositories

| Repository | What it is |
|---|---|
| [**diffverdict**](https://github.com/diffverdict/diffverdict) | The engine, CLI, web UI, MCP server, every CI template and the Claude integrations. Start here. |
| [**action**](https://github.com/diffverdict/action) | The GitHub Action (`diffverdict/action@v7`). It holds no code: it runs the pinned engine release. |
| [**.github**](https://github.com/diffverdict/.github) | This profile and the default security, support and conduct policies. |

## DiffVerdict Cloud

Everything above is free and works without an account. **DiffVerdict Cloud** at
**[diffverdict.com](https://diffverdict.com)** is the hosted service on the same engine, for individual developers:
one central policy per project that a pull request can't loosen, waivers that expire, review history and
analytics (AI-assisted vs human-written changes), webhooks, badges, Slack
alerts, privacy mode and an audit log. **It is open**: [create a free account](https://diffverdict.com/app#/signup). Slack alerts,
privacy mode and the audit log aren't part of the free plan. Any integration switches to it by setting two variables.

## Community

[Questions and ideas](https://github.com/diffverdict/diffverdict/discussions) ·
[Report a false positive or a miss](https://github.com/diffverdict/diffverdict/issues/new/choose) ·
[Security](https://github.com/diffverdict/.github/blob/main/SECURITY.md) ·
[Contributing](https://github.com/diffverdict/diffverdict/blob/main/CONTRIBUTING.md)
