# Software failure prediction after preliminary tests pass

Analysis code, protocol, aggregate results and figures for the study "Software Failure Prediction After Preliminary
Tests Pass: An Empirical Study of Generalization Across Online Judges and AI-Assisted Programming" (manuscript submitted
to IEEE Transactions on Reliability; University of Aizu, Japan).

A program that passes the sample tests printed with its specification can still fail the hidden acceptance tests. The
study measures how much of that residual failure can be predicted, and whether predictors that work on historical data
keep working when the population changes. The population is the programs that pass every sample test of their
statement in a sandbox: 117,478 on Aizu Online Judge (AOJ) and 111,411 on AtCoder (Project CodeNet), 529 from the
AI-permitted PCK 2026 session, 388 from the PCK 2025 session, and 287 AI assistant answers from the PCK 2026 session.
The outcome is rejection by the judge. The main measure is ROC-AUC within problems, with a two-way (participant x
problem) cluster bootstrap for every interval.

> **No participant data are included.** There is no source code, prompt, assistant answer, timestamp, submission ID or
> account ID from the contest sessions in this repository, and no CodeNet source code. Every file in `results/` is an
> aggregate (counts, rates, ROC-AUC values and intervals).

## Repository layout

| Path | Contents |
|---|---|
| [`code/`](code/) | Analysis scripts `t65_*.py` and the modules they use for data loading, features and shared measures; input locations in [`code/config.py`](code/config.py) |
| [`results/`](results/) | Aggregate outputs of every analysis (CSV, JSON); LaTeX tables of the manuscript and its supplement in `results/latex/` |
| [`figures/`](figures/) | Figures of the manuscript and its supplement (PDF) |
| [`docs/protocol.md`](docs/protocol.md) | Protocol with every dated amendment and decision rule |

## Research questions and main results

| Question | Result (files in `results/`) |
|---|---|
| RQ1: Which signals predict residual failure on the judges, on unseen problems and on an unseen judge? | The submitter's history carries the trained predictors: within-problem AUC 0.61 to 0.71 on unseen problems and on an unseen judge; the evaluated fine-tuned Qwen2.5-Coder models stay below them across judges. Two LLM reviewers reach 0.92 to 0.98 within problems on a 4,000-program sample (`samplepass.csv`, `stage2_*.csv`, `llmjudge_full.csv`). |
| RQ2: Do the predictors keep their discrimination on AI-assisted code? | No trained predictor shows a detectable within-problem advantage over chance on PCK 2026, PCK 2025 or the AI answers (0.34 to 0.56), while pooled AUC reaches up to 0.86 (`contest_stage3.csv`, `review_contest_ai.csv`, `review_history_time.csv`). |
| RQ3: Does a cheap gate in front of an LLM reviewer help? | At a 20% budget the gate catches 1.63 to 1.71 times as many failures as a random budget of the same realized size on the judges, 1.34 to 1.49 within problems; on the AI-assisted populations no advantage is detectable within problems (`review_cascade.csv`). |

## Rebuilding the tables and figures

From the released files (Python 3.10 or later with NumPy, pandas and Matplotlib):

```
python code/t65_tr_tables.py
python code/t65_tr_figures.py
```

Both read only `results/` and write the LaTeX tables to `results/latex/` and the figures to `figures/`.

## Pipeline

The full pipeline needs the Project CodeNet archive and the private contest records; set their locations through the
environment variables in [`code/config.py`](code/config.py). In order:

| Step | Script | Output in `results/` |
|---|---|---|
| 1. Sample-passing population, trained predictors on unseen problems and an unseen judge | `t65_samplepass.py` | `samplepass.csv`, `samplepass_info.json` |
| 2. Fine-tuned code models (Qwen2.5-Coder-0.5B, on a GPU) | `t65_ft.py export / train / score` | `stage2_*.csv` |
| 3. LLM reviewers on a 4,000-program sample (batch APIs; needs your own OpenAI and Anthropic keys and costs money) | `t65_llmjudge.py sample / submit / collect / score` | `llmjudge_*.csv` |
| 4. Further analyses on the reviewed sample | `t65_llmextra.py`, `t65_perspectives.py`, `t65_failtype.py`, `t65_probe.py` | `llmjudge_followup.csv`, `perspectives_*.csv`, `llmjudge_failtype.csv`, `llmjudge_probe*.csv` |
| 5. Contests and AI answers: items, sandbox run (WSL), frozen transfer | `t65_contest.py build / execprep / execrun / predictor / score` | `contest_stage3.csv`, `contest_cascade.csv` |
| 6. History of the AI answers at the answer's time stamp | `t65_histtime.py` | `review_history_time.csv` |
| 7. Verdicts, fine-tuned models on the sample, contests, cascade, evaluable problems, per-problem AUC | `t65_review.py verdicts / ftcodenet / contest / cascade / evaluable / perproblem` | `review_*.csv` |
| 8. Tables and figures | `t65_tr_tables.py`, `t65_tr_figures.py` | `latex/`, `../figures/` |

## What is not included

- Source code written by contest participants, prompts, assistant answers, timestamps, submission IDs and account IDs.
- Contest problem statements, their test cases and the oracle inputs built for the PCK 2026 problems.
- The requests sent to the LLM reviewers and their answers, the fine-tuned model weights and their predictions.
- The extracted CodeNet source code and the intermediate work files; Project CodeNet is available from
  https://github.com/IBM/Project_CodeNet.

## Requirements

See [`requirements.txt`](requirements.txt).
