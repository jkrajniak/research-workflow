---
name: research-second-opinion
description: Gets an independent verdict on whether evidence files support a claim, from a fresh Claude session that has not seen this conversation. Use when asked for a second opinion, a second verdict or an independent check of a result or claim, or before a claim that matters goes into a paper, a report or a decision. Not for refereeing a whole manuscript (research-peer-review).
allowed-tools: [Read]
---

# Research Second Opinion

The session that produced a claim carries its own reasoning into any check of
it. This skill asks a reader that has only the claim and the files.

## Steps

### 1. State one claim

Copy it **word for word** from the manuscript, log or message where it stands.
Do not strengthen it, hedge it or add your argument for it. Several claims mean
several reviews.

If there is no written wording, propose one sentence and let the user confirm it.

### 2. Choose the evidence

Name every file that bears on the claim, including the ones that count against
it: all runs, not the best one. Prefer outputs, tables and the producing code.
Leave out notes and logs that argue for the claim.

If the meaning of a column or a term is written down in a file, send that file
too. There is no way to add an explanation by hand.

Do not send secrets or data that may not leave the machine: the files go to
Anthropic.

### 3. Run it

```bash
uvx research-skills-tools==0.2.0 second-opinion \
    --claim "Energy rises monotonically with chain length." \
    --evidence results/energy.csv --evidence analysis/fit.py \
    --out reviews/20260101_energy-monotonic.json
```

Tell the user that this is one extra model call on their account. `--model`
picks the Claude model (default `opus`). `--out` must not exist yet; its
folder must.

### 4. Report it

- Give the verdict and reasons as they came back.
- If you disagree, say so separately, with your grounds. The user decides.
- Do **not** re-run with other wording, other files or another model to get a
  better answer. Run again only if the user asks, or after the evidence itself
  has changed, and then report both verdicts.
- If the command fails, say that no independent review was done. Never replace
  it with your own.

## Limits

- `supported` is not proof. The reviewer is also a Claude model and can share
  your blind spots.
- It reads files and cannot run code, so it checks printed numbers but cannot
  redo an analysis of large data.
- `cannot_tell` usually means a file or a definition is missing: see `missing`
  in the result.
- Needs the `claude` CLI, installed and logged in.
