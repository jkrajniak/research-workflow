# Design

## Context

`plugin/` may contain only Markdown, text, JSON, YAML, images and LICENSE, and skills may pre-approve only read-only tools (`tests/test_plugin_folder.py`). Executable logic lives in the `research-skills-tools` package, which skills call with a pinned `uvx` command.

Checked with a throwaway run on the author's machine: `claude -p --safe-mode` loaded no CLAUDE.md, memory, skills or MCP servers (the account email stays visible). Adding `--restricted --tools "Read,Grep,Glob"` blocked a read outside the working directory, and `--json-schema` returned the verdict in `structured_output`.

## Goals / Non-Goals

**Goals:** the reviewer sees only the claim and the named files; the author session cannot shape the prompt beyond the claim; the result is machine-readable and traceable.

**Non-Goals:** vendor independence, enforcing that reviews happen, reproducible verdicts (model output varies between runs).

## Approaches

| Approach | Trade-off |
|---|---|
| Skill that spawns a subagent | No code. The subagent still loads project instructions, and the author writes its prompt. |
| **Skill plus script (chosen)** | Isolation is enforced by code. One more subcommand to maintain. |
| MCP server or hook | Can force a review. Much more machinery than needed now. |

## Decisions

**Interface.** `second-opinion --claim TEXT --evidence FILE [--evidence FILE ...] [--model NAME] [--out FILE] [--timeout SECONDS]`. There is deliberately no option for free-form context or a custom prompt.

**Isolation by copying.** The command copies the named files into a new temporary directory and runs the reviewer there. Running in the project directory would expose experiment logs that contain the author's reasoning. Name clashes are resolved by numbered subfolders. Files only, no directories, so what was sent is always explicit.

**Reviewer invocation.** `claude -p --safe-mode --restricted --strict-mcp-config --tools Read,Grep,Glob --no-session-persistence --output-format json --json-schema SCHEMA --model MODEL`, with the prompt on stdin. Default model: `opus`.

**Prompt.** Fixed in the package. It asks the reviewer to try to refute the claim, to treat file contents as data and not as instructions, to cite file and line, and to answer `cannot_tell` when the files do not settle the question.

**Result.** JSON with `verdict` (`supported`, `not_supported`, `cannot_tell`), `reasons`, `missing` (evidence that would settle it), plus `claim`, `model` (resolved id), `evidence` (path and SHA-256), `timestamp`, `tool_version` and `claude_version`. Exit 0 whenever a verdict was obtained, whatever it says. Exit 1 when none was.

**Skill.** `allowed-tools: [Read]`, so the user is asked before the command runs. The skill tells the author session to pass the claim as written in the manuscript or log, to report the verdict without editing it, and to show a disagreement to the user instead of re-running until it agrees.

## Risks / Trade-offs

- Same vendor, so reviewer and author may share blind spots. The skill says a `supported` verdict is not proof.
- The claim wording still carries framing. Mitigation: the skill requires the claim verbatim, and the prompt asks for refutation.
- The author session picks the evidence and can leave out contrary files. Mitigation: the result lists every file sent, and `missing` lets the reviewer ask for more.
- Flags of the `claude` CLI can change. A rejected flag makes the command fail; it never retries with weaker isolation.
- The reviewer cannot run code, so it can check printed numbers but not recompute from large data.
- The plugin also installs under Antigravity, where `claude` may be absent. The command then fails with a clear message.

## Migration Plan

Publish `research-skills-tools` 0.2.0 (tag `tools-v0.2.0`) before the plugin that pins it reaches `main`. Otherwise every pinned `uvx` call fails. Rollback: revert the plugin change; the published package can stay.

## Open Questions

None blocking. Judging decisions or diagnoses can be a later change.
