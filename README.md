# CTdataQC: Clinical Trial Data Quality Control for SDTM Datasets

An R package and Shiny dashboard that run routine quality control (QC) checks on CDISC SDTM datasets, so study teams can focus their review on potential issues before analysis or reuse.

- Checks **Demographics (DM)**, **Adverse Events (AE)** and **Laboratory Test Results (LB)**, within and across domains, using **27 rule templates**
- Reports each flagged record for human review, in R, in CSV/Excel reports, or in a dashboard
- **Never modifies the input data.** Findings point to records to review; any correction is left to the user.

**Live dashboard:** [sofiaz.shinyapps.io/ctdataqc](https://sofiaz.shinyapps.io/ctdataqc). Click **Load demo data** to try it. The first load can take a moment because the app sleeps when idle. The app is public, so **do not upload real patient data**.

Authors: Jiahe Tian and Feiran Zhang

## Installation

```r
# install.packages("remotes")
remotes::install_github("jiahetiangwu/CTdataQC")

# Optional: dashboard and Excel export
install.packages(c("shiny", "bslib", "DT", "ggplot2", "writexl"))
```

## Quick start

```r
library(CTdataQC)

# Read CSV files. All columns are read as text, and empty fields become NA.
data <- list(
  DM = import_sdtm("dm.csv"),
  AE = import_sdtm("ae.csv"),
  LB = import_sdtm("lb.csv")
)

qc <- run_qc(data)                  # run every applicable check
summarize_qc(qc)                    # overall counts
summarize_qc(qc, "rule_id")         # counts by rule
generate_qc_report(qc, "xlsx", "QC_Report.xlsx")

launch_app()                        # open the dashboard
```

`run_qc()` accepts one, two or all three domains, either as CSV imports or as existing data frames (e.g. `pharmaversesdtm::dm`). Only the applicable checks run. Cross-domain checks need DM.

`run_qc()` returns a single result object that the console, the reports and the dashboard all use, so their numbers always agree:

| Component | Contents |
|---|---|
| `issues` | One row per finding: rule, domain, subject, row ID, variable, observed vs expected value, severity, message |
| `checks` | Status of each check: `PASS`, `FAIL`, `SKIPPED` or `NOT_APPLICABLE` |
| `summary` | Counts by domain, rule, issue type, severity and check status |
| `metadata` | Package and rule versions, run time and dataset sizes |

## What it checks

| Group | Rules | Examples |
|---|---|---|
| General (GEN01–GEN10) | 10 | Required columns, variable types, missing required values, duplicates, controlled terminology, sequence numbers, ISO 8601 dates, chronological order |
| Demographics (DM01–DM03) | 3 | Age without units, implausible age, planned arm mapping |
| Adverse events (AE01–AE04) | 4 | Seriousness consistency, resolved event without end date, uncoded terms, potential duplicate events |
| Lab results (LB01–LB07) | 7 | Test code/name mapping, `NOT DONE` with a result, standardized result consistency, lower limit above upper limit, reference range indicator, missing units |
| Cross-domain (CD01–CD03) | 3 | AE or LB subjects missing from DM, inconsistent study IDs |

The full rule dictionary is in [`inst/extdata/qc_rules.csv`](inst/extdata/qc_rules.csv). Each finding is an **ERROR** (breaks a defined requirement) or a **WARNING** (needs further review). These severities are the project's own classification, not an official CDISC one.

Standards used: SDTM v1.7, SDTMIG v3.3 and CDISC Controlled Terminology 2019-12-20.

## Dashboard

`launch_app()` opens a dashboard where you can:
- upload CSV files or load the demo data
- view an overview page, plus one report each for DM, AE, LB and the cross-domain checks
- filter by rule, severity or variable
- select an issue to see its rule and the original record
- download CSV and Excel reports

When run from a clone of this repository, **Load demo data** uses the 5% test data. Elsewhere, point it to a folder holding `dm.csv`, `ae.csv` and/or `lb.csv`:

```r
launch_app(demo_dir = "path/to/folder")
```

## Evaluation

We tested the rules on the public CDISCPILOT01 study ([pharmaversesdtm](https://pharmaverse.github.io/pharmaversesdtm/) 1.6.0; DM 306, AE 1,191 and LB 59,580 rows). The test had five steps:

1. Recorded the 20,660 findings already present in the unedited data as a baseline.
2. Edited 5% and 10% of rows in each domain, using fixed seeds.
3. Listed in advance which findings each edit should trigger, with no overlap with the baseline.
4. Ran `run_qc()` on the edited data.
5. Scored the new findings against that list.

| | 5% test | 10% test |
|---|---:|---:|
| Rows edited | 3,054 | 6,108 |
| Expected findings | 3,170 | 6,538 |
| True / false positives | 3,170 / 0 | 6,538 / 0 |
| False negatives | 0 | 0 |
| Precision / recall / F1 | 100% | 100% |
| Rules tested | 21 of 27 | 25 of 27 |

Three separate checks were also run:
- GEN01 (a required column removed)
- LB02 (a result recorded for a test marked `NOT DONE`)
- a negative control: a valid age change, which raised no findings

Together with the 10% test, they cover all 27 rules. In addition, 133 rule and integration tests and 137 interface tests passed. These are controlled experiments, so accuracy on other data may differ.

The scripts, data, injection logs and scored results are in [`test_output/`](test_output/README.md). The package's own test scripts are in `tests/`. The evaluation was run on commit `17b6d6f`, before the package was renamed from `CTdataQCrPackage` to `CTdataQC`, so `test_output/` still uses the old name. Its scripts and checksums are pinned to that commit.

## Repository layout

```
R/                 package functions (import, checks, reporting, dashboard)
inst/extdata/      rule dictionary, domain metadata, controlled terminology
tests/             test scripts
test_output/       evaluation data, scripts and results
deploy/            scripts for publishing the dashboard to shinyapps.io
```

## Limitations

- Covers three SDTM domains and 27 rules. It is not a full regulatory-grade SDTM validator.
- Cannot detect values that are wrong but plausible.
- Reads CSV input only.

## License

MIT © 2026 Jiahe Tian and Feiran Zhang. See [LICENSE.md](LICENSE.md).
