Kidney Recovery after Acute Kidney Injury: RAS Inhibitor Treatment at Discharge
=============

<img src="https://img.shields.io/badge/Study%20Status-Started-blue.svg" alt="Study Status: Started">

- Analytics use case(s): **Population-Level Estimation**
- Study type: **Clinical Application**
- Tags: **acute kidney injury, kidney recovery, ACE inhibitors, angiotensin receptor blockers, RAS inhibitors**
- Study lead: **To be confirmed** (clinical project contact: Ziad Alahmadi, Nephrology)
- Study team: **Group 7, Johns Hopkins University — Andrea Lin, Bowen Wang**
- Study lead forums tag: **[[Lead tag]](https://forums.ohdsi.org/u/[Lead tag])** <!-- TODO: add once the study lead has an OHDSI forums account -->
- Study start date: **[Month Day, 2026]** <!-- TODO: date protocol development began -->
- Study end date: **-**
- Protocol: **[In development](Documents/Protocol.Rmd)**
- Phenotype Development: **Initial ATLAS definitions; AKI concepts informed by [OHDSI Phenotype Library](https://ohdsi.github.io/PhenotypeLibrary/) cohort 269. See [PhenotypeDefinitions](PhenotypeDefinitions/) and [CohortDefinitions](CohortDefinitions/).**
- Phenotype Evaluation: **Preliminary cohort generation and inclusion-rule review of the combined population; clinical validation pending**
- Study Analysis Package: **Not yet developed**
- Data Partners: **JHM_OMOP_NoId (course environment, exploratory only); network partners to be confirmed**
- Publications: **-**
- Results explorer: **-**

This study will examine kidney recovery and worsening kidney function after hospitalization for acute kidney injury (AKI) among adults previously treated with a renin–angiotensin system (RAS) inhibitor who have a documented indication for therapy. The initial medication scope includes ACE inhibitors and angiotensin receptor blockers (ARBs). We plan to compare patients whose treatment is continued or resumed at discharge with those whose treatment is stopped or remains held, and to assess kidney outcomes within 90 days after discharge. All definitions are preliminary and require further review before analysis.

## Next Steps

| Step | Expected timing |
| ---- | --------------- |
| Confirm RAS inhibitor classes (e.g., ARNI) and qualifying indications with project contact | [date] |
| Verify how discharge prescriptions and medication stop/hold status are recorded in the CDM | [date] |
| Re-anchor cohorts to hospital discharge; finalize treatment cohorts (1543) | [date] |
| Define baseline creatinine, recovery and worsening outcomes (1542) | [date] |
| Run CohortDiagnostics on draft cohorts | [date] |
| Complete protocol draft | [date] |

## Study Progress

| Study Attribute | Value |
| ------- | ----------- |
| IRB materials sufficient for review | No |
| Cohort definition available | Yes (preliminary drafts) |
| Data partner recruitment status | Not Ready |
| Deadline for adding new data partners | - |
| Protocol building team recruitment status | Not Ready |
| Deadline for adding new protocol building team members | - |
| Manuscript preparation team recruitment status | Not Ready |
| Deadline for adding new manuscript preparation team members | - |

## Research Question

Among adults hospitalized with AKI who previously used an ACE inhibitor or ARB and have a documented indication for treatment, how does continuing or resuming treatment at discharge, compared with stopping or withholding it, relate to kidney recovery or worsening kidney function within 90 days?

## Preliminary Study Design

- **Population:** Adults aged 18 years or older hospitalized with AKI, with recorded preadmission ACE inhibitor or ARB use and a qualifying treatment indication.
- **Index date:** Hospital discharge. Current ATLAS drafts enter at admission; alignment to discharge is pending.
- **Target cohort:** Treatment continued or resumed at discharge.
- **Comparator cohort:** Treatment stopped or held at discharge. Patients with unclear treatment status will be classified separately.
- **Follow-up:** From the day after discharge through day 90, subject to available observation.
- **Outcomes:** Kidney recovery, persistent dysfunction, or worsening kidney function, based on serum creatinine relative to a prespecified pre-AKI baseline.

## Cohort Definitions

These IDs refer to the Johns Hopkins course ATLAS instance and are not OHDSI Phenotype Library IDs. JSON exports are stored in [PhenotypeDefinitions](PhenotypeDefinitions/) (component phenotypes) and [CohortDefinitions](CohortDefinitions/) (study cohorts); see [CohortsToCreate.csv](CohortDefinitions/CohortsToCreate.csv).

| ATLAS ID | Role | Phenotype | Current definition and status |
|---|---|---|---|
| 1538 | Study population | Combined preliminary study population ([JSON](CohortDefinitions/1538_combined_study_population.json), [description](CohortDefinitions/1538_combined_study_population.md)) | First adult inpatient visit with an AKI diagnosis during the visit, ACE inhibitor or ARB exposure starting before and overlapping admission, and a preliminary qualifying indication. Excludes recorded dialysis dependence in the prior year and death on or before discharge. Generated 6,050 people (exploratory count). |
| 1539 | Component phenotype | Adult AKI hospitalization | Inpatient visit linked to an AKI diagnosis, age ≥ 18. AKI diagnosis and inpatient visit concept sets. |
| 1540 | Component phenotype | Preadmission ACE inhibitor or ARB use | Exposure starting before and overlapping admission. Separate ACE inhibitor (10 ingredients) and ARB (8 ingredients) concept sets with descendants, covering strengths, brands and combination products. |
| 1541 | Component phenotype | Documented ACE inhibitor or ARB indication | HFrEF documented by discharge, or preadmission CKD together with preadmission albuminuria diagnoses. CKD alone is not sufficient. Preliminary coded proxy. |
| 1542 | Outcome (draft) | Kidney recovery or worsening after AKI | Serum/plasma creatinine concept set and measurement entry event. Currently identifies measurements only, not recovery or worsening. |
| 1543 | Target / comparator (draft) | RAS inhibitor treatment at discharge | Eligible population rules and medication concept sets. Does not yet separate continued/resumed from stopped/held. |

## Phenotype Evaluation and Feasibility

- The combined draft cohort (1538) generated 6,050 people in the course environment. This does not establish phenotype validity or the final study sample.
- The albuminuria diagnosis concept set returned no records in the selected source. A urine albumin-to-creatinine ratio measurement concept was identified, but its units and value distribution could not yet be verified; it is not used in eligibility rules.

## Cohort Diagnostics

Not yet run.

## Analysis Specifications

Planned comparative cohort design adjusting for differences in AKI severity, baseline kidney function, clinical indication and other factors associated with discharge treatment and kidney outcomes. The adjustment strategy (e.g., propensity score matching or stratification, negative control outcomes for empirical calibration) remains to be specified in the protocol.

## HADES Packages

Planned: [CohortGenerator](https://github.com/OHDSI/CohortGenerator), [CohortDiagnostics](https://github.com/OHDSI/CohortDiagnostics), [FeatureExtraction](https://github.com/OHDSI/FeatureExtraction), [CohortMethod](https://github.com/OHDSI/CohortMethod), [EmpiricalCalibration](https://github.com/OHDSI/EmpiricalCalibration), [EvidenceSynthesis](https://github.com/OHDSI/EvidenceSynthesis), orchestrated with [Strategus](https://github.com/OHDSI/Strategus).

## Study Sites

| Data partner | Status |
| ------------ | ------ |
| JHM_OMOP_NoId (course environment) | Exploratory phenotype development |

## Items Requiring Feedback and Refinement

- Confirm the included RAS inhibitor classes and qualifying clinical indications.
- Verify how outpatient use, discharge prescriptions and explicit medication stop/hold status are represented.
- Establish CKD chronicity and refine albuminuria severity and persistence.
- Define baseline creatinine selection, follow-up measurement selection, and recovery and worsening thresholds.
- Distinguish worsening after discharge from persistent dysfunction relative to the pre-AKI baseline.
- Address missing follow-up measurements and death before outcome assessment.
- Specify baseline maintenance dialysis, kidney failure and transplant eligibility rules.
- Align treatment classification and outcome follow-up to hospital discharge.
- Validate the phenotypes and finalize the comparative analysis plan.
