# Cohort Definitions

Study cohorts exported from the Johns Hopkins course ATLAS instance as JSON (`<atlasId>_<name>.json`) and SQL. [CohortsToCreate.csv](CohortsToCreate.csv) lists every cohort and its role in the study.

| ATLAS ID | File | Role | Cohort | Status |
|---|---|---|---|---|
| 1538 | [JSON](1538_combined_study_population.json), [description](1538_combined_study_population.md) | Study population | First inpatient visit with AKI, age ≥ 18, preadmission ACEi/ARB use overlapping admission, HFrEF or CKD + albuminuria, no recorded dialysis dependence in prior year, no death by discharge | Draft; 6,050 people in course source; index at admission |
| 1543 | [1543_rasi_at_discharge.json](1543_rasi_at_discharge.json) | Target / comparator | RAS inhibitor continued/resumed vs stopped/held at discharge | Draft; groups not yet separated |
| 1542 | [1542_kidney_recovery_or_worsening.json](1542_kidney_recovery_or_worsening.json) | Outcome | Kidney recovery or worsening within 90 days of discharge | Draft; identifies creatinine measurements only |
