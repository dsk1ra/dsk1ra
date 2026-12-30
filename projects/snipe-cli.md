# snipe-cli

A local-first pipeline that evaluates job postings against a master CV and
generates a tailored one-page CV for the roles worth applying to.

Go · Ollama · LaTeX\
[Source and demo](https://github.com/dsk1ra/snipe-cli)

## Overview

snipe processes each posting in three phases of increasing cost. A small model
screens it, a larger one evaluates the fit, and a selection stage builds the CV.
Each phase gates the next, so the expensive models only see postings that passed
the cheaper check.

The CV is assembled by selection. Its bullets are copied from the master CV and
ranked for the posting, which removes the main source of invented claims. The
pipeline is driven from a terminal UI or the command line, and all three phases
run on local models.

## Architecture

![Pipeline: a job posting is screened by Qwen3 4B, evaluated by Qwen3 30B at a score of 2.5 or more, and tailored with Gemma 4 26B at 3.0 or more. Evaluation also writes a fit report, and tailoring produces a one-page PDF.](../assets/snipe-cli.svg)

Development hardware is an RTX 3060 with 6 GB of VRAM and 30 GB of system memory.
The 4B model fits on the GPU. The two larger ones are mixture-of-experts models,
so Ollama keeps the dense layers on the GPU and most expert weights in system
memory. A run completes one phase for the whole batch before starting the next,
which avoids reloading models for every posting.

## Design decisions

### Deterministic scoring

The evaluation model returns JSON constrained by a schema. The weighted score, the
seniority and location rules, and the report itself are produced in Go, so
business rules stay reproducible and can be unit tested. The screening score is
withheld from the evaluation prompt to avoid anchoring the larger model.

### Resumable execution

A single model call can take about a minute on this hardware, so losing progress
is expensive. Each stage is checkpointed on completion with an atomic file
replace. Cancellation propagates through Go contexts to in-flight model and LaTeX
calls, and a restarted run resumes at the first unfinished stage.

### Ranking by specificity

Bullets are ranked by embedding similarity to the posting's requirements, then
adjusted by a judge model. Similarity alone favours generic bullets that match
every posting, so the ranker subtracts each bullet's average similarity across
past postings. Evidence that is specific to this role ranks higher as a result.

## Evaluation

The original quality checks only looked for invented claims, so an empty CV would
have passed all of them. They missed that the pipeline was dropping the evidence
that sets a candidate apart.

I built a benchmark for it from 128 real postings, with every line of my CV
labelled for how much it distinguishes me for that role. The metric, coverage, is
the share of those distinguishing lines that reach the page.

| Paired run over 32 postings | Before | After |
|---|---|---|
| Coverage of distinguishing lines | 31% | 55% |
| Wording grounded in the master CV | 97% | 100% |

Coverage improved on 24 postings and regressed on 2 (sign test, p < 0.001). Three
changes produced the result:

- The model that rewrote bullets was removed. 78% of its output was identical to
  the source, and the ungrounded wording was in the rest. Larger models recovered
  about 5 points of coverage but added ungrounded wording to every CV they
  changed.
- Projects are rendered as selected bullets instead of a generated paragraph.
- Ranking accounts for specificity, as described above.

## Testing

About 400 tests cover the scoring rules, ranking, state store and orchestration.
Phases are injected into the orchestrator, so gating, cancellation and resume are
tested without a model. CI runs the suite on pushes and pull requests, and tests
that need Ollama, LaTeX or a real CV run locally.

## Limitations

- The benchmark covers one CV, so the figures may not carry over to others.
- Cover letters are a separate, optional command. It searches the web for the
  employer, and its Claude backend sends the CV to Anthropic.
