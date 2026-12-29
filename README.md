<div align="center">

<img src="docs/assets/banner.svg" alt="research-workflow: brief, plan, run, write, review. Every number in the paper traces back to the run that produced it." width="100%">

<br>

[![License: MIT](https://img.shields.io/badge/license-MIT-22c55e?style=flat-square)](LICENSE)
[![PyPI](https://img.shields.io/pypi/v/research-skills-tools?style=flat-square&label=PyPI&color=38bdf8)](https://pypi.org/project/research-skills-tools/)
![Python 3.9+](https://img.shields.io/badge/python-3.9%2B-3776ab?style=flat-square&logo=python&logoColor=white)
![Claude Code plugin](https://img.shields.io/badge/Claude%20Code-plugin-d97757?style=flat-square)
![Antigravity plugin](https://img.shields.io/badge/Antigravity-plugin-a78bfa?style=flat-square)

**Thirteen [Claude Code](https://claude.com/claude-code) skills for running a computational research project reproducibly.**

[Quick start](#-quick-start) · [Workflow](#-the-workflow) · [Skills](#-the-skills) · [CLI tools](#-command-line-tools) · [Development](#-repository-layout)

</div>

---

The workspace layout, logging and evidence-tracking habits that make a six-month-old result explainable again, plus the paper-writing habits that keep the manuscript consistent with that evidence.

<table>
<tr>
<td width="33%" valign="top">
<h3>🔗 Traceable</h3>
Every run, decision and result is recorded: command, commit, outputs and checksum.
</td>
<td width="33%" valign="top">
<h3>🎯 Consistent</h3>
One home per fact, one source per number. Text and tables stop drifting apart.
</td>
<td width="33%" valign="top">
<h3>⚡ Fail-fast</h3>
Get a "go" on one page, then pass circuit breakers before spending heavy compute.
</td>
</tr>
</table>

## 🚀 Quick start

```
/plugin install research-workflow --marketplace jkrajniak/research-workflow
```

Then start where every project should: ask Claude for a **one-page action brief**.

<details>
<summary><b>Google Antigravity (<code>agy</code>)</b></summary>
<br>

`agy` automatically converts the Claude Code manifest in `plugin/`:

```bash
git clone https://github.com/jkrajniak/research-workflow
agy plugin install research-workflow/plugin
```

If you already have it installed in Claude Code (`~/.claude/plugins/`), you can import it directly instead:

```bash
agy plugin import claude
```

</details>

<details>
<summary><b>Copy a single skill</b></summary>
<br>

Copy it into a project's `.claude/skills/` (or `~/.claude/skills/`, or `.agents/skills/` for Antigravity):

```bash
git clone https://github.com/jkrajniak/research-workflow
cp -r research-workflow/plugin/skills/research-experiment-log ~/.claude/skills/
```

Skills that use templates expect `plugin/templates/` two levels up, so install the plugin for those.

</details>

## 🧭 The workflow

```mermaid
flowchart LR
    subgraph start ["1 · Start"]
        direction TB
        brief["action-brief"] -->|go| init["project-init"] --> proposal["project-proposal"]
    end
    subgraph run ["2 · Run"]
        direction TB
        log["experiment-log"] --> decision["decision-record"] --> archive["artifact-archive"]
    end
    subgraph write ["3 · Write"]
        direction TB
        outline["paper-outline"] --> audit["paper-audit"] --> revision["manuscript-revision"] --> diff["revision-diff"]
    end
    start --> run --> write
```

## 🧰 The skills

### 🌱 Start a project

Write the brief before you write anything else.

| Skill | Use when |
|---|---|
| 📝 [`research-action-brief`](plugin/skills/research-action-brief) | Starting a new project, or an existing longer proposal needs a one-page version a collaborator will actually read. Covers the question, the experiment, a staged plan and exactly what you need from others |
| 🏗️ [`research-project-init`](plugin/skills/research-project-init) | The brief has buy-in. Bootstraps the code / paper / private-notebook / artifacts split |
| 🗺️ [`research-project-proposal`](plugin/skills/research-project-proposal) | The project needs a full plan (`.md` + compiled PDF) with verified Stage 0 benchmarks, figures and go/no-go gates, or an existing proposal needs figures or plainer language |

### 🔬 Run it

Keep every run, choice and result traceable.

| Skill | Use when |
|---|---|
| 📓 [`research-experiment-log`](plugin/skills/research-experiment-log) | Before or after a non-trivial run. Records the exact command, commit and outputs |
| ⚖️ [`research-decision-record`](plugin/skills/research-decision-record) | A parameter, baseline or methodology choice a reviewer might later question |
| 📦 [`research-artifact-archive`](plugin/skills/research-artifact-archive) | After a run whose outputs will back a paper claim. Hash and timestamp before the next run overwrites it |
| 🐛 [`rigorous-debugging-discipline`](plugin/skills/rigorous-debugging-discipline) | Chasing an intermittent or hard-to-localize bug in numerical or scientific code |

### ✍️ Write the paper

Repetition and mismatched numbers come from retyping facts by hand and patching one section at a time.

| Skill | Use when |
|---|---|
| 🧱 [`research-paper-outline`](plugin/skills/research-paper-outline) | Before drafting or restructuring. Builds a claim ledger, numbers registry and glossary. Abstract and Conclusions are written last, from the ledger |
| 🔍 [`research-paper-audit`](plugin/skills/research-paper-audit) | After each draft or revision round, and before submission. Finds repetition, number and terminology drift, overclaims and edit debris |
| 🩹 [`research-manuscript-revision`](plugin/skills/research-manuscript-revision) | A draft full of `% XX:` notes or audit findings needs a careful pass: all-or-nothing patch on a working copy, compile, re-audit, and a change log that separates what was fixed from what only the author can answer |
| 🔵 [`research-revision-diff`](plugin/skills/research-revision-diff) | Co-authors or a resubmission need to see every change: additions in blue, deletions removed, plus an excerpt PDF of only the changed paragraphs in context |

### 🧐 Review and check

| Skill | Use when |
|---|---|
| 👥 [`research-peer-review`](plugin/skills/research-peer-review) | Refereeing someone else's manuscript: recompute the tables, test the claims and novelty statements, then write the report for the authors and a note to the editor. It does not rerun the study |
| 🤝 [`research-second-opinion`](plugin/skills/research-second-opinion) | A claim that matters needs a reader that has not seen how you reached it. A fresh Claude session judges it from copies of the evidence files (one extra model call, needs the `claude` CLI) |

> [!NOTE]
> None of these are specific to one field. They came out of computational-physics and ML/OR work, but the underlying problem (a claim that can't be traced back to the run that produced it, or a project that never got off the ground because nobody would read the proposal) shows up anywhere code produces numbers that end up in a paper.

## 🛠 Command-line tools

The skills call the `research-skills-tools` package, built from `src/` in this repository. It is standard library only, and usable on its own with [`uv`](https://docs.astral.sh/uv/):

```bash
uvx research-skills-tools==0.2.0 numbers paper/numbers.json paper/numbers.tex
uvx research-skills-tools==0.2.0 check paper/main.tex \
    --numbers paper/numbers.json --glossary paper/glossary.json --claims paper/claims.md
```

| Command | Does |
|---|---|
| `check` | Lints a LaTeX manuscript for drifting numbers, repetition and edit debris |
| `numbers` | Turns the numbers registry into `\num{key}` LaTeX macros |
| `diff` | Builds blue-addition and changed-paragraph views of a revision (needs `latexdiff` and a TeX engine) |
| `verify` | Checks every artifact pinned in `EVIDENCE_BASE.md` against its SHA-256 |
| `second-opinion` | Asks a fresh Claude session whether evidence files support a claim |
| `template` | Writes the action-brief LaTeX skeleton or the revision patch script |

> [!IMPORTANT]
> `second-opinion` needs the `claude` CLI and sends the evidence files to Anthropic.

## 📂 Repository layout

```
.
├── plugin/   Claude Code plugin (skills, templates, evals)
├── src/      research-skills-tools package
└── tests/    tests for the tools and the plugin folder
```

```bash
uv run --with pytest pytest
```

## 📄 License

MIT. See [LICENSE](LICENSE).
