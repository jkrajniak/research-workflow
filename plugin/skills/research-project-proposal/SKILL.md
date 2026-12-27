---
name: research-project-proposal
description: Writes or upgrades a full scientific research project proposal (Markdown twin + LaTeX PDF) with plain-language framing, verified Stage 0 benchmarks, figures, and fail-fast circuit breakers. Use when a research-action-brief has a "go" and the project needs a complete plan before heavy compute or lab resources, or when an existing text-heavy proposal needs figures, clearer language, a novelty check, or go/no-go gates.
allowed-tools: [Read, Glob, Grep]
---

# Research Project Proposal

Produces the full working blueprint for a project (`proposal.md` plus a
compiled `proposal.pdf`) in `<proj>-research/proposal/`. It explains the
question in plain English, shows the core ideas in figures, and kills or
pivots weak branches before expensive runs start.

## Before you start

- **New project:** you need an action brief with a "go". Without one, write it
  first with `research-action-brief`. If the workspace does not exist yet,
  create it with `research-project-init`.
- **Existing proposal:** start from that document. No brief is required.

The brief and the proposal say the same thing at two lengths:

| In the brief | In the proposal |
|---|---|
| Question and staged plan | Same question and stages, with methods and protocol |
| Each stage's end condition | A circuit breaker with a number, a budget, and an action |
| "Dropped" list | Scope boundaries |

If writing the proposal changes a stage, an end condition, or a dropped item,
update the brief too.

## Principles

- **Plain scientific English.** An adjacent-field researcher grasps the
  question on the first pass. Define each necessary term in one sentence on
  first use.
- **Verify benchmarks from primary sources** (PDF, SI, public archive), never
  from abstracts or memory. Record DOIs, IDs, or checksums. Never invent a
  number, citation, or pilot result.
- **Check novelty across all years** and several indices (e.g. OpenAlex, arXiv,
  Google Scholar). Say what prior work already covers and what gap remains.
  Cut any method or citation that is there only for self-reference.
- **Prefer the simplest method that answers the question.** Heavier machinery
  belongs in a short "Bridge to Paper 2" section.

## Steps

### 1. Audit novelty and Stage 0 benchmarks

Find the competing papers and extract the quantitative targets into a Stage 0
benchmark table. Add each target to `<proj>-paper/numbers.json` with its DOI or
archive as `source` (see `research-paper-outline`), so the paper later reuses
the same value.

### 2. Set hypotheses, controls, and circuit breakers

State 2-3 falsifiable hypotheses where either outcome is informative, with
negative controls and out-of-sample predictions. Turn the brief's end
conditions into breakers, cheapest first:

1. **No heavy compute:** a zero-fit sanity gate (reference case, analytical
   limit, small benchmark).
2. **Small capped budget:** the case with the largest known signal. If the
   method misses that, stop.
3. **Secondary questions:** tested independently, so a weak branch can be
   dropped without sinking the main result.

Each breaker names its host, budget cap, pass criterion, and STOP or PIVOT
action. A stage without a kill condition is a wish list. Lock the tolerances
with `research-decision-record` before any production run.

### 3. Build the figures

Pair each major section with a figure or table. Include each of these that
applies to the project:

| Figure | Shows | Include when |
|---|---|---|
| System or architecture | Structures, device, or model | There is an object to depict |
| Stage 0 benchmark plot | Real values from step 1 | Published or pilot data exist |
| Hypothesis schematic | What each hypothesis looks like and which observable separates them | Always |
| Workflow | Stages by host or owner | More than one stage |
| Breaker decision tree | Green GO, red STOP / PIVOT | Always |
| Compute plan | Budget caps and storage per gate, in dependency order (no dates) | Compute or lab time is a constraint |

Render data plots with a reproducible script
(`proposal/make_proposal_figures.py`, run via `uv`) that also writes a JSON
sidecar with script path and data sources. Use a colour-blind-safe palette,
direct labels, and units on every axis. Draw cartoons and flowcharts in TikZ
or vector PDF.

### 4. Write `proposal.md` and `proposal.tex`

Keep the two aligned, in this order: executive summary; question and
literature gap; Stage 0 benchmarks; hypotheses and controls; methodology;
breakers; compute and storage (archives outside git); scope boundaries and
bridge; key references (verified identifiers only).

In the `.tex`, benchmark values come from the registry as `\num{key}`.

Compile with `tectonic`, `xelatex`, or `pdflatex`. If a TeX engine or plotting
library is missing, ask the user to install it rather than installing it
yourself.

### 5. Inspect every page

View each plot and each PDF page as an image. Fix overlapping labels, clipped
boxes, overflow, half-empty pages, and orphaned headings. Recompile and check
the changed pages again. Do not deliver a PDF you have not looked at.
