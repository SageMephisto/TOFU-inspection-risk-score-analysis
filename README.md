# TOFU Food Inspection Risk Score Analysis

A data cleaning, exploratory analysis, and risk-model evaluation project built on a (fictional) food establishment inspection dataset for the Greater Toronto Area, issued by a fictional health authority, "TOFU" (Team for Oversight of Food Use).

## Objective

TOFU inspects food establishments to verify safe food-handling practices, but has limited inspectors relative to the number of establishments. This project cleans the inspection dataset, implements TOFU's proposed risk-scoring formula for prioritizing inspections, evaluates its weaknesses, and proposes an improved model — comparing how inspection priorities shift between the two approaches.

## Dataset

- `data/inspections_dataset.csv` (not included in this repo — see below) — 291,538 raw inspection records, 30,475 unique establishments, 15 columns.
- `data/inspections_dataset_sample.csv` — a 500-row random sample of the raw data, included so the structure is visible without the full file.
- No data dictionary was provided; one was built from scratch as part of the analysis (see notebook, Section 1).

**Why the full file isn't in this repo:** at ~99MB it sits right against GitHub's 100MB file size limit, and committing large raw data files isn't good practice regardless. The full file is used locally during analysis but excluded via `.gitignore`.

## What's in the notebook (`tofu_risk_analysis.ipynb`)

1. **Data exploration** — structure, missing values, an inferred data dictionary.
2. **Data cleaning** — resolving disguised placeholder values (`"1/1/1900"` dates, `"MISSING"` region strings), duplicate rows, and type conversions.
3. **Current risk formula** — implementing `RiskScore = RecencyWeight + 0.5 × (Violations in Last Two Inspections)` as specified.
4. **Evaluation & improved model** — identifying and quantifying three weaknesses in the current formula (a 13% establishment coverage gap, an artificial "cliff" in the recency rule, and blindness to violation severity), then designing and comparing an improved continuous scoring method (Spearman rank correlation between old and new rankings: 0.86).
5. **Additional data sources & GenAI discussion** — supplementary datasets that could improve the model, and how free-form inspector notes could be used with generative AI, including risks and a responsible-AI governance framework.

## Key findings

- 3,967 establishments (13.0%) have never been inspected and are entirely invisible to the current scoring formula.
- 1,613 establishments sit within 15 days of the formula's 365-day recency cutoff, receiving very different scores despite near-identical real-world recency.
- The current formula ignores violation severity entirely (no reference to `CRITICAL FLAG`).
- A redesigned formula (continuous recency scaling + severity-weighted violations + explicit handling of never-inspected establishments) reorders priorities meaningfully while remaining broadly consistent with the original (Spearman ρ = 0.86).

## Running this yourself

1. Clone the repo.
2. Place the full `inspections_dataset.csv` in the `data/` folder (or adapt the notebook to run on `inspections_dataset_sample.csv` for a quick structural check).
3. Open `tofu_risk_analysis.ipynb` in VSCode (or Jupyter), select a Python 3.11+ kernel, and Run All.

**Dependencies:** `pandas`, `numpy`.

## Notes

This project was built as a hands-on learning exercise (first real Python/pandas project), with a focus on evidence-based data cleaning and honestly evaluating a given methodology rather than assuming it's correct.
