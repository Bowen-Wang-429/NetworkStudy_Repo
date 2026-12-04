# ATLAS 1538 — Combined study population (text description)

```text
G7 – AKI hospitalization – RASi study
Initial medication scope includes ACE inhibitors and ARBs. Additional RAS inhibitor classes may be added after discussion with the project contact.
Cohort Entry Events
People may enter the cohort when observing any of the following:

visit occurrences of 'G7 – Inpatient hospital visits'.
Inclusion Criteria
1. AKI during the index hospitalization
Entry events having at least 1 condition occurrence of 'G7 – Acute kidney injury diagnoses', at same visit as cohort entry.

2. Age 18 years or older
Entry events with the following event criteria: who are >= 18 years old.

3. Preadmission ACEi or ARB use
Entry events with any of the following criteria:

1. having at least 1 drug exposure of 'G7 – ACE inhibitors', starting anytime prior to cohort entry start date and ending between 0 days before and all days after cohort entry start date.
2. having at least 1 drug exposure of 'G7 – ARBs', starting anytime prior to cohort entry start date and ending between 0 days before and all days after cohort entry start date.
4. Documented indication for ACEi/ARB therapy
Entry events with any of the following criteria:

1. having at least 1 condition occurrence of 'G7 – Heart failure with reduced ejection fraction', starting anytime on or before cohort entry end date.

2. with all of the following criteria:

    1. having at least 1 condition occurrence of 'G7 – Chronic kidney disease', starting anytime prior to cohort entry start date.
    2. having at least 1 condition occurrence of 'G7 – Albuminuria diagnoses', starting anytime prior to cohort entry start date.
5. No documented dialysis dependence before admission: Preliminary exclusion based on recorded dialysis dependence during the preceding year. Absence of a code does not establish absence of maintenance dialysis.
Entry events having no observations of 'G7 – Maintenance dialysis status', starting in the 365 days prior to cohort entry start date.

6. No recorded death on or before discharge
Entry events having no death of any form, starting anytime on or before cohort entry end date; allow events outside observation period.

Limit qualifying entry events to the earliest event per person.

Cohort Exit
The cohort end date will be offset from index event's end date plus 0 days.

Cohort Eras
Remaining events will be combined into cohort eras if they are within 0 days of each other.


Appendix 1: Concept Set Definitions

G7 – ACE inhibitors
Concept Id	Concept Name	Domain	Vocabulary	Excluded	Descendants	Mapped
1308216	lisinopril	Drug	RxNorm	NO	YES	NO
1341927	enalapril	Drug	RxNorm	NO	YES	NO
1335471	benazepril	Drug	RxNorm	NO	YES	NO
1340128	captopril	Drug	RxNorm	NO	YES	NO
1363749	fosinopril	Drug	RxNorm	NO	YES	NO
1310756	moexipril	Drug	RxNorm	NO	YES	NO
1373225	perindopril	Drug	RxNorm	NO	YES	NO
1331235	quinapril	Drug	RxNorm	NO	YES	NO
1334456	ramipril	Drug	RxNorm	NO	YES	NO
1342439	trandolapril	Drug	RxNorm	NO	YES	NO

G7 – Acute kidney injury diagnoses
Concept Id	Concept Name	Domain	Vocabulary	Excluded	Descendants	Mapped
197320	Acute kidney injury	Condition	SNOMED	NO	YES	NO

G7 – Albuminuria diagnoses
Concept Id	Concept Name	Domain	Vocabulary	Excluded	Descendants	Mapped
4168705	Albuminuria	Condition	SNOMED	NO	YES	NO
42689513	Exercise induced microalbuminuria	Condition	SNOMED	YES	YES	NO
35624707	Exercise induced moderate microalbuminuria	Condition	SNOMED	YES	YES	NO

G7 – ARBs
Concept Id	Concept Name	Domain	Vocabulary	Excluded	Descendants	Mapped
1367500	losartan	Drug	RxNorm	NO	YES	NO
1308842	valsartan	Drug	RxNorm	NO	YES	NO
1351557	candesartan	Drug	RxNorm	NO	YES	NO
1347384	irbesartan	Drug	RxNorm	NO	YES	NO
40226742	olmesartan	Drug	RxNorm	NO	YES	NO
1317640	telmisartan	Drug	RxNorm	NO	YES	NO
1346686	eprosartan	Drug	RxNorm	NO	YES	NO
40235485	azilsartan	Drug	RxNorm	NO	YES	NO

G7 – Chronic kidney disease
Concept Id	Concept Name	Domain	Vocabulary	Excluded	Descendants	Mapped
46271022	Chronic kidney disease	Condition	SNOMED	NO	YES	NO

G7 – Heart failure with reduced ejection fraction
Concept Id	Concept Name	Domain	Vocabulary	Excluded	Descendants	Mapped
45766164	Heart failure with reduced ejection fraction	Condition	SNOMED	NO	YES	NO
443580	Systolic heart failure	Condition	SNOMED	NO	YES	NO

G7 – Inpatient hospital visits
Concept Id	Concept Name	Domain	Vocabulary	Excluded	Descendants	Mapped
9201	Inpatient Visit	Visit	Visit	NO	YES	NO

G7 – Maintenance dialysis status
Concept Id	Concept Name	Domain	Vocabulary	Excluded	Descendants	Mapped
4019967	Dependence on renal dialysis	Observation	SNOMED	NO	NO	NO

G7 – Urine albumin-to-creatinine ratio
Concept Id	Concept Name	Domain	Vocabulary	Excluded	Descendants	Mapped
3001802	Microalbumin/Creatinine [Mass Ratio] in Urine	Measurement	LOINC	NO	YES	NO
```
