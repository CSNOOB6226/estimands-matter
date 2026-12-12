# Estimands Matter

**Weichen (Vincent) Feng** · University of Waterloo · Independent biostatistics project (2026)

Do adults who strength-train regularly have lower ten-year mortality? In NHANES 1999–2006 linked to the 2019 death records, adults reporting at least 8 strength-training sessions in the previous 30 days had a ten-year mortality risk **4.24 percentage points lower** than those reporting fewer. After propensity weighting for age, sex, health, income, smoking, BMI and other activity, the gap shrank to **−0.17 points (95% CI −1.72 to 1.38)**.

The project's main finding is about the weighting itself. Population-average (PATE) and overlap (PATO) weighting gave almost the same contrast, but they described different people: overlap weighting shifted the target toward younger, healthier adults, and both groups' absolute risk fell by more than two percentage points. Choosing a weighting method means choosing a target population.

![Ten-year mortality risk by weighting method](outputs/figures/marginal_risks.png)

| Weighting | Risk, ≥8 sessions | Risk, <8 sessions | Risk difference, points (95% CI) |
| --- | --- | --- | --- |
| Survey weights only | 5.55% | 9.79% | −4.24 (−5.39, −3.09) |
| PATE | 8.72% | 8.89% | −0.17 (−1.72, 1.38) |
| PATO | 6.41% | 6.45% | −0.04 (−1.06, 0.98) |

15,091 complete-case adults and 1,980 deaths within 120 months. Confidence intervals come from a stratified survey jackknife with 117 replicates, refitting the propensity model in every replicate. The full write-up is in [the research report](report/Estimands_Matter_Report.md); see also [the protocol](docs/PROTOCOL.md) and [the analysis plan](docs/ANALYSIS_PLAN.md).

## Limitations

- Activity was reported once at baseline, so the analysis cannot speak to sustained training over ten years.
- Adjustment covers measured covariates only; frailty, diet and health consciousness remain possible confounders.
- Dropping participants with missing covariates (17% of eligible adults) narrows the population the estimates describe.

These are adjusted associations. They do not show that strength training has no mortality benefit.

## Run the analysis

Install Python 3.10 or later, R, and the project dependencies, then run these commands from the repository root:

```sh
python3 -m pip install -r requirements.txt
Rscript install_packages.R
python3 run_project.py
```

The original public data files are included in `data/raw`. To download or validate the official originals before running, use `python3 run_project.py --download`. To run the statistical analysis and checks without rebuilding the reports, use `python3 run_project.py --no-report`.

R packages: `survey`, `survival`, `foreign`, and `ggplot2`; `splines` and `stats` are supplied with R. Python report dependencies: `reportlab`, `pypdf`, and `Pillow`. Installation and validation details are in [REPRODUCIBILITY.md](REPRODUCIBILITY.md).

## Repository contents

- `R/` and `run_all.R`: data preparation, design diagnostics, risk estimation, Cox models, and figures.
- `analysis/` and `run_project.py`: public-data downloads, integrity checks, and report generation.
- `data/raw/` and `data/download_manifest.csv`: original public data, source URLs, sizes, and SHA-256 checksums.
- `outputs/tables/` and `outputs/figures/`: 27 result tables and 10 figures, including sample flow, balance, weights, risks, and sensitivity analyses.
- `report/`: research report in editable Markdown and PDF.
- `docs/`, [VARIABLE_DICTIONARY.md](VARIABLE_DICTIONARY.md), and [MISSING_DATA_PLAN.md](MISSING_DATA_PLAN.md): study design, variable definitions, and interpretation limits.
- [SOURCE_LOG.md](SOURCE_LOG.md): official data documentation and original methodological and clinical references.
- `tests/`: separate design and outcome checks.

The implemented analysis specification and file-integrity checks are described in [DESIGN_FREEZE.md](DESIGN_FREEZE.md).
