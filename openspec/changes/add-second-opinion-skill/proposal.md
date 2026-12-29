# Proposal

## Why

The session that produced a claim is a poor judge of it: it carries its own reasoning, expectations and earlier mistakes. The plugin has no way to get a verdict from a reader that has seen only the claim and the evidence, and a skill alone cannot guarantee that, because the working model would write the reviewer's prompt and choose what it sees.

## What Changes

- New skill `research-second-opinion`: asks for an independent verdict on whether named evidence files support a claim, and reports the verdict unchanged.
- New subcommand `research-skills-tools second-opinion`: starts a fresh headless Claude Code session with a fixed prompt, a private copy of the evidence only, and read-only tools, then returns a structured verdict.
- Same vendor only (Claude), with a selectable model.
- Release: `research-skills-tools` 0.1.1 to 0.2.0, plugin 1.4.0 to 1.5.0, skill count twelve to thirteen.

Out of scope: other vendors or CLIs, automatic triggering through hooks, debate or repeated rounds, and judging methodology decisions or debugging diagnoses.

## Capabilities

### New Capabilities

- `second-opinion`: independent judgement of a claim against evidence files by an isolated model session.

### Modified Capabilities

None.

## Impact

- Code: `src/research_skills_tools/` (new module, `cli.py`), `tests/`.
- Plugin: new skill folder, `plugin.json`, `marketplace.json`, both READMEs, every `research-skills-tools==` pin.
- Runtime dependency: the `claude` CLI, logged in, with `--safe-mode`, `--restricted` and `--json-schema`. The package stays standard library only.
- Cost and data: each request is one extra model call billed to the user's account. The evidence files are sent to Anthropic.
