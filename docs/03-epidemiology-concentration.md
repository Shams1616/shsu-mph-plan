# 03 · New MPH Concentration in Epidemiology

[← Back to README](../README.md)

## 1. Rationale

- **Workforce demand:** Health departments, hospitals, and health systems need epidemiologists and public health data analysts who can turn surveillance and clinical data into decisions.
- **Regional need:** The rural Piney Woods region has high chronic disease and access burdens, and it sits next to Houston's Texas Medical Center.
- **SHSU's distinct niches:**
  - **Correctional and justice-involved population health.** Huntsville is the home of the Texas Department of Criminal Justice, and SHSU has a nationally known College of Criminal Justice.
  - **Clinical and osteopathic epidemiology** through the DO-MPH and the College of Osteopathic Medicine in Conroe.
  - **Rural health surveillance and data science**, which fits CEPH's proposed Emerging Technologies criterion.
- **Program sustainability:** A quantitative concentration draws students from the BS, 4+1, health sciences, and pre-med pipelines.

> **[Personalize]** Add a sentence on your own epidemiology expertise or a concentration you have built before.

## 2. Peer benchmark (public catalogs)

| Program | Credits | Structure | Takeaway for SHSU |
|---|---|---|---|
| **TTUHSC, MPH Epidemiology (new, 2026)** | 42 | New concentration plus a 12-hour Graduate Certificate in Epidemiology | The newest Texas competitor; a stackable certificate is now expected |
| Texas A&M SPH, MPH Epidemiology | 42 | On-campus and fully online | The large online competitor; SHSU must differentiate |
| Texas State, MPH (Epidemiology concentration) | 42 | Accelerated online; includes Public Health Research & Population Surveillance | Surveillance course is a common core element |
| University of Memphis, MPH Epi & Biostatistics | 42 | 18 core + 12 concentration + 6 electives + APE | Similar size to SHSU's model |
| Temple, MPH Epidemiology | 42 | Includes two fieldwork courses as the APE | Separate APE courses |
| Univ. of Toledo, Public Health Epidemiology | n/a | Publishes concentration competencies online | A model for transparent competencies |

**Positioning statement:** *An applied, data-science-forward Epidemiology MPH rooted in rural, clinical, and justice-system population health, delivered in a hybrid format by a CEPH-aligned program.*

## 3. Proposed curriculum (42 SCH, no change to total length)

The existing 27-SCH core already includes Epidemiology (HLTH 5353) and Health Statistics (HLTH 5376). These serve as the foundation, so the concentration builds on them rather than repeating them.

| Block | Courses | SCH |
|---|---|---|
| MPH core (existing) | 9 courses, including HLTH 5353 Epidemiology and HLTH 5376 Health Statistics | 27 |
| **Epi required (new)** | **EPI-A** Intermediate Epidemiologic Methods: study design, bias, confounding, regression | 3 |
| | **EPI-B** Infectious Disease Epidemiology, Surveillance & Outbreak Investigation | 3 |
| | **EPI-C** Applied Epidemiologic Data Analysis in R/SAS: secondary data such as BRFSS, NHANES, and Texas vital statistics | 3 |
| **Prescribed electives (choose 2)** | *Existing:* HLTH 5317 Case Studies in Occupational Epidemiology · HLTH 5375 Statistical Design in Health · HLTH 5374 Research Seminar · HLTH 5378 Health Care Informatics. *New:* Correctional & Justice Health Epidemiology · Spatial Epidemiology & GIS | 6 |
| **Total** | | **42** |

Concentration didactic credits are 15 of 42 (36%), above CEPH's typical ≥20% expectation. The thesis track replaces the electives with Thesis I and II, as in the current catalog.

**Course numbers:** EPI-A/B/C are placeholders until the curriculum committee assigns them. Only **3 required courses are new**; four existing catalog courses can serve as electives from day one, which keeps the new-course load low.

**Stackable certificates:** design the Graduate Certificate in General Public Health (named in the posting, not yet in the catalog) and a possible 12-hour Graduate Certificate in Applied Epidemiology so both roll into the MPH. That answers TTUHSC's 2026 certificate directly.

## 4. Draft concentration competencies (CEPH D4)

CEPH requires at least 5 concentration competencies, distinct from the 22 foundational competencies. Each must be assessed in required concentration coursework, not only in the practicum or ILE. These drafts are written to go beyond foundational competency 1 ("apply epidemiological methods…"), and faculty will refine them.

| # | Competency | Taught & assessed in | Assessment |
|---|---|---|---|
| EPI 1 | **Design** an epidemiologic study (cohort, case-control, cross-sectional, or trial) to answer a population health question, and justify the design, sampling, and measurement choices | EPI-A | Study protocol |
| EPI 2 | **Estimate and interpret** measures of disease frequency, association, and impact, including adjusted estimates from multivariable models | EPI-A, EPI-C | Analytic problem sets and graded code |
| EPI 3 | **Evaluate** bias, confounding, and effect modification, and apply appropriate methods to address them | EPI-A | Critical appraisal paper |
| EPI 4 | **Design or evaluate** a public health surveillance system and conduct an outbreak investigation using CDC frameworks | EPI-B | Surveillance system evaluation; outbreak simulation report |
| EPI 5 | **Manage, analyze, and document** population health data with reproducible code in statistical software | EPI-C | Reproducible analysis project (code plus report) |
| EPI 6 | **Communicate** epidemiologic findings and their limitations to technical and lay audiences, including responsible use of emerging data and AI tools | EPI-C, EPI-B | Data brief plus policy memo |

A template for mapping every competency to courses and assessments is in [`templates/competency-assessment-matrix.csv`](../templates/competency-assessment-matrix.csv).

## 5. Approval pathway

```mermaid
flowchart TD
    P1["Market and needs analysis<br/>employer survey, student interest survey"] --> P2["Faculty working group drafts<br/>competencies, courses, syllabi"]
    P2 --> P3["Department Curriculum Committee"]
    P3 --> P4["College of Health Sciences<br/>Curriculum Committee"]
    P4 --> P5["University Graduate Council /<br/>Academic Affairs"]
    P5 --> P6["Provost"]
    P6 --> P7{"System or state action<br/>needed? TSUS Regents,<br/>THECB, SACSCOC"}
    P7 -- "Yes" --> P8["Submit through SHSU<br/>Academic Planning"]
    P7 -- "No" --> P9["Catalog and Banner build"]
    P8 --> P9
    P9 --> P10{"CEPH status at launch?"}
    P10 -- "Before IAS" --> P11["Include Epi in IAS<br/>curriculum documentation"]
    P10 -- "After accreditation" --> P12["File CEPH substantive change notice<br/>after approval, before enrolling students"]
    P11 --> P13["First cohort enrolls"]
    P12 --> P13
```

> **[Verify]** In Texas, adding a concentration within an existing degree usually does not need the same state approval as a new degree. I would confirm the exact path with SHSU's Office of Academic Planning in month 1.

## 6. Launch timeline

```mermaid
gantt
    title Epidemiology Concentration - Design to First Cohort
    dateFormat YYYY-MM-DD
    axisFormat %b %Y
    section Design
    Needs analysis and surveys         :e1, 2027-09-15, 60d
    Competencies and course design     :e2, 2027-11-01, 90d
    Syllabi and assessments            :e3, 2028-01-15, 90d
    section Approval
    Dept and College committees        :e4, 2028-02-01, 75d
    University approval                :e5, 2028-04-15, 90d
    Catalog publication                :milestone, e6, 2028-08-01, 0d
    section Launch
    Recruitment campaign               :e7, 2028-06-01, 240d
    First cohort                       :milestone, e8, 2029-01-15, 0d
    First graduates                    :milestone, e9, 2030-12-15, 0d
```

## 7. Resources required

| Resource | Need | Strategy |
|---|---|---|
| Faculty | 2 PIF + 1 additional faculty member for Epi (C2) | Count existing epidemiology-trained faculty; request one new tenure-track line; partner with COM faculty as additional faculty |
| Software | R (free), SAS OnDemand (free for academic use), GIS | Little new cost |
| Data | BRFSS, NHANES, Texas DSHS data, TDCJ health data through partnership | Data use agreements through partners |
| Practicum sites | Epi-focused placements | DSHS regions, local health departments, hospital infection prevention, TDCJ health services, COM research |

## 8. Success measures

- First cohort of **≥8 students** in year 1 and **≥15** by year 3
- ≥90% of students meeting each EPI competency target on the first attempt
- ≥80% of graduates employed in epi or data roles or in further study (CEPH B4)
- ≥2 externally funded projects that involve Epi students within 3 years

[← 02 CEPH Plan](02-ceph-accreditation-plan.md) · [Next → 04 Assessment & CQI](04-assessment-cqi.md)
