<img align="right" width="86" alt="Meerkatia" src="https://raw.githubusercontent.com/Meerkatia/.github/main/profile/avatar.png">

# Meerkatia

Open-source skills for Claude Code and Codex. Trace SQL changes, query source data, run pipelines and check app code before release.

[Get started](https://meerkatia.github.io/) · [한국어](https://meerkatia.github.io/ko/) · [Plugin marketplace](https://github.com/Meerkatia/skills)

## One duplicate order added $17 to sales

One order appeared twice in a CSV. Follow the query, remove the duplicate and check the result on a second run.

[Inspect the duplicate order](https://meerkatia.github.io/#demo) · [Reproduce it locally](https://github.com/Meerkatia/meerkatia.github.io/tree/main/_demo)

| Start with a question | Tool |
| --- | --- |
| Where does this number come from? | [arche](https://github.com/Meerkatia/arche) maps files and dependencies. |
| What is in the source data? | [fons](https://github.com/Meerkatia/fons) runs read-only queries. |
| What changes if I rerun this pipeline? | [de arsenal](https://github.com/Meerkatia/de-arsenal) checks transformations and outputs. |
| What should I review before launch? | [guardmeerkat](https://github.com/Meerkatia/guardmeerkat) checks application code and configuration. |

## Try arche

Choose your agent and run one of the following in a terminal. [한국어 설치 안내](https://meerkatia.github.io/ko/#install)

### Codex

```sh
codex plugin marketplace add Meerkatia/skills
codex plugin add arche@meerkatia
```

### Claude Code

```sh
claude plugin marketplace add Meerkatia/skills
claude plugin install arche@meerkatia
```

With Python 3.9+ available, start a new session and ask “Map this repository and show which files read order data. Include source references.”

Created by [KooEric](https://github.com/KooEric). To report an issue, open the relevant project above and include a minimal sample with secrets removed.
