# Tasks

## 1. Command (test first, with a fake `claude` executable on PATH)

- [x] 1.1 Add tests in `tests/test_second_opinion.py` for argument validation, missing file, directory, existing `--out`, and name clashes; verify they fail
- [x] 1.2 Add tests for the invocation: exact isolation flags, working directory holding only the copies, prompt content; verify they fail
- [x] 1.3 Add tests for the result fields and each failure: CLI absent, non-zero exit, timeout, output off schema; verify they fail
- [x] 1.4 Implement `src/research_skills_tools/second_opinion.py`, register it in `cli.py`; all tests pass

## 2. Skill

- [x] 2.1 Write `plugin/skills/research-second-opinion/SKILL.md` with `allowed-tools: [Read]`: when to use, verbatim claim, choosing evidence, reporting rules, limits, cost and data sent
- [x] 2.2 Link it from `research-paper-audit` (claims vs. evidence step)
- [x] 2.3 Add an eval case under `plugin/evals/research-second-opinion/` following the existing layout

## 3. Release

- [x] 3.1 Bump the package to 0.2.0 and update every `research-skills-tools==` pin
- [x] 3.2 Bump the plugin to 1.5.0, add the skill to `plugin.json`, update skill counts, both READMEs, and the version in `tests/test_plugin_folder.py`
- [x] 3.3 Run `uv run --with pytest pytest` and `openspec validate add-second-opinion-skill --strict`

## 4. Verify and publish

- [x] 4.1 With the real CLI: one supported, one refuted and one undecidable claim, plus an attempted read outside the evidence folder
- [ ] 4.2 Ask the user before tagging `tools-v0.2.0`; confirm it is on PyPI before merging the plugin change
