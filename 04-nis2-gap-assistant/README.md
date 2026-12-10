# 04 · NIS2 gap assistant (AI, local LLM)

## Problem
A NIS2 / ZInfV-1 gap assessment takes days of mapping technical findings to legal requirements. This tool drafts that report in minutes, entirely on a local machine, so client data never leaves it.

## What this does
- Ingests Maester JSON results and a short questionnaire for non-technical measures
- Maps each finding to Implementing Regulation (EU) 2024/2690 with a deterministic table; the model never decides compliance status
- A local LLM (Ollama) drafts finding text, risk, remediation and required evidence in Slovenian and English, citing the ENISA guidance section it retrieved
- Outputs a Markdown/DOCX report and a risk register CSV

## Architecture
_TODO: add `docs/architecture.png` and embed it here._

<!-- ![Architecture](docs/architecture.png) -->

## Results
_TODO: before/after numbers and screenshots._

_Evaluation: mapping accuracy and citation correctness on 20 hand-labelled findings (`eval/`)._

## Run it
_TODO: `ollama pull <model>`, `pip install -e .`, run command._

## As a client engagement
NIS2 / ZInfV-1 readiness assessment: 3-8 days, delivers scope check, gap report, risk register and roadmap. The tool cuts drafting time; every output is reviewed by a human.

## Limitations
- Drafts only: a consultant reviews every finding before it reaches a client
- Mapping accuracy reported in `eval/`; see results before trusting output
