# 02 · CEPH Initial Accreditation Plan

[← Back to README](../README.md)

## 1. Goal

Earn initial CEPH accreditation of the SHSU MPH program, including the DO-MPH, 4+1, and the new Epidemiology concentration, in the **Public Health Program (PHP)** category. Build the evaluation and CQI system that keeps the program accredited afterward.

## 2. The CEPH initial accreditation pathway

```mermaid
flowchart TD
    S0["Internal readiness<br/>gap closure, faculty, data, governance"] --> S1["Contact CEPH Director of<br/>Accreditation Services"]
    S1 --> S2["Attend Pre-Application<br/>Orientation Webinar"]
    S2 --> S3["Pay IAS fee and submit<br/>draft Initial Application Submission"]
    S3 --> S4{"CEPH staff feedback<br/>within about 2 weeks"}
    S4 -- "Revise" --> S3
    S4 -- "Ready" --> S5["Final IAS to Council"]
    S5 --> S6{"Council decision"}
    S6 -- "Not accepted" --> S0
    S6 -- "Accepted: written notice<br/>within 30 days" --> S7["APPLICANT PERIOD BEGINS<br/>2 years, up to 2 one-year extensions"]
    S7 --> S8["Accreditation Orientation Workshop"]
    S7 --> S9["Self-study process<br/>typically 18-24 months"]
    S8 --> S10["On-site consultation visit"]
    S9 --> S10
    S10 --> S11["Schedule site visit dates"]
    S11 --> S12["Preliminary self-study due<br/>earlier of: 2 yrs after acceptance<br/>OR 5 months before visit"]
    S12 --> S13["CEPH feedback, then final self-study"]
    S13 --> S14["On-campus site visit"]
    S14 --> S15["Team report and program response"]
    S15 --> S16{"Council decision"}
    S16 -- "Accredited" --> S17["Initial term up to 8 years<br/>5 yrs from decision + up to 3 yrs<br/>of applicant period"]
    S17 --> S18["Annual reports, substantive change<br/>notices, CQI"]
```

**What the IAS must contain:** a signed statement that the unit understands the application requirements, documentation of the curriculum for each degree and concentration, and documentation of adequate faculty resources.

**Typical duration:** About 3 years from the start of the applicant period to a decision.

## 3. Projected timeline

*Assumes a Fall 2027 start date. Dates shift with the actual start and with CEPH Council meeting dates.*

```mermaid
gantt
    title CEPH Initial Accreditation - Projected Timeline
    dateFormat YYYY-MM-DD
    axisFormat %b %Y

    section Readiness
    Listening tour and gap analysis        :a1, 2027-09-01, 120d
    Governance, bylaws, student seats      :a2, 2027-10-01, 150d
    Competency maps D1 D2 D4               :a3, 2027-11-01, 180d
    Evaluation plan and data dashboard     :a4, 2027-12-01, 180d
    Epi concentration approvals            :a5, 2027-10-15, 300d
    APE and ILE redesign                   :a6, 2028-01-15, 150d

    section Application
    CEPH pre-application webinar           :b1, 2028-02-01, 30d
    Draft IAS and staff review cycles      :b2, 2028-04-01, 150d
    IAS to Council                          :milestone, b3, 2028-09-01, 0d

    section Applicant Period
    Orientation workshop                   :c1, 2028-10-15, 30d
    Self-study writing groups              :c2, 2028-11-01, 600d
    Consultation visit                      :milestone, c3, 2029-04-15, 0d
    Preliminary self-study                  :milestone, c4, 2030-03-01, 0d
    Final self-study                        :c5, 2030-04-01, 120d
    Site visit                              :milestone, c6, 2030-09-15, 0d

    section Decision
    Council decision                        :milestone, d1, 2031-03-01, 0d
```

## 4. Faculty resources: the arithmetic (Criterion C2)

CEPH's 2024 criteria require **at least 3 primary instructional faculty (PIF)** for the program. **Each concentration** needs **3 faculty, 2 of whom are PIF.** A PIF must be full-time at SHSU, teach regularly in the program, and spend at least 0.50 FTE on it. A PIF at 1.0 FTE can count toward up to two concentrations.

| Concentration | PIF needed | Additional faculty (any type) |
|---|---|---|
| Social Determinants & Community Health | 2 | 1 |
| Health Education & Promotion | 2 | 1 |
| **Epidemiology (new)** | 2 | 1 |
| **Minimum (if each 1.0-FTE PIF counts twice)** | **3** | 3 |
| **Comfortable target** | **6** | 3 |

> **[Verify]** Current faculty roster and FTE allocations. If the department has fewer than about 5 doctorally trained full-time faculty in the MPH, I would make the case to the Dean for one epidemiology faculty line, using this table.

## 5. Self-study organization

```mermaid
flowchart LR
    SC["Self-Study Steering Committee<br/>Chair: Graduate Program Coordinator<br/>Dept Chair, 2 faculty, student, alum,<br/>community partner"]
    SC --> WA["Workgroup A<br/>Governance & Mission<br/>A1-A3, B1"]
    SC --> WB["Workgroup B<br/>Evaluation & Outcomes<br/>B2-B6"]
    SC --> WC["Workgroup C<br/>Resources<br/>C1-C5"]
    SC --> WD["Workgroup D<br/>Curriculum<br/>D1-D7, D13, joint degrees"]
    SC --> WE["Workgroup E-H<br/>Faculty, Advising,<br/>Students, Recruitment"]
    WB --> IR["Institutional Research<br/>data feeds"]
    WD --> CC["Curriculum Committee"]
```

**How I run it**

- **Single source of truth:** a shared drive mirroring the CEPH self-study template, one folder per criterion, and an Electronic Resource File (ERF) index from day one. The template is in [`templates/self-study-tracker.csv`](../templates/self-study-tracker.csv).
- **Monthly cadence:** each workgroup reports status (🟢🟡🔴) to the steering committee. A quarterly progress memo goes to the Dean.
- **Writing standard:** each criterion response states *what we do*, *evidence*, *strengths*, *weaknesses*, and *plans*, matching CEPH's analytical format.
- **Mock site visit:** an external reviewer, such as a faculty member from an accredited Texas program, conducts a mock visit about 3 months before the real one.

## 6. Site visit readiness checklist

- [ ] Final self-study and ERF links tested
- [ ] Meeting schedule confirmed with CEPH: leadership, faculty, students, alumni, community partners, and university officials
- [ ] Students and alumni from every concentration and the DO-MPH and 4+1 pathways identified
- [ ] Practicum preceptors briefed
- [ ] Sample student work (APE portfolios, ILE products) organized by competency
- [ ] Room, technology, and resource-file access arranged

## 7. After accreditation

- Annual reports on time, with data pulled from the dashboard in doc 04
- **Substantive change notices:** CEPH asks programs to notify it after a change is approved internally but **before enrolling students**. Examples are adding or removing a concentration, or making major curricular changes.
- Prepare continuously for re-accreditation, which will alternate between online and on-campus visits under CEPH's proposed 2026 procedures.

[← 01 Situation Analysis](01-situation-analysis.md) · [Next → 03 Epidemiology Concentration](03-epidemiology-concentration.md)
