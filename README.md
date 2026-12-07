# SWYNEX-Analyze-research-brief# Analyze Research Brief: UI/UX Research Synthesis

**UI/UX Design Internship | Task 01 | Fictional fintech onboarding project**

> All data in this project is **synthetic (fictional)**. No real financial details, personal data, passwords or customer records are used.

## 1. Project overview

A fictional fintech company wants to improve its customer onboarding. My task was to read a research brief of 24 synthetic user personas, find the user goals, barriers, tasks and success metrics, and turn them into a research synthesis with design recommendations.

**Main responsibility:** identify user goals and avoid collecting real financial details.

## 2. Input data

| File | Description |
|---|---|
| `practice-data.csv` | 24 records, 5 fields: `persona_id`, `goal`, `barrier`, `task`, `success_metric` |
| `data-dictionary.csv` | Meaning of each field. `persona_id` is a synthetic identifier kept as text |

## 3. Tools used

- Microsoft Excel for the analysis (COUNTIF and COUNTIFS formulas, so all numbers update automatically)
- Python (pandas, matplotlib) to load the CSV and draw the charts
- Microsoft Word for the written report

## 4. Workflow (original to output)

1. **Original_Input:** untouched copy of `practice-data.csv`.
2. **Working_Copy:** values copied without any change, plus check columns for missing fields and ID format.
3. **Synthesis and CrossTab:** frequency tables and cross-tabulations.
4. **Insights:** findings and design recommendations linked to the tables.
5. **Test_Inputs and Validation:** tests with expected result, observed result and evidence.

## 5. Key findings

| Area | Result |
|---|---|
| Top goal | Understand options: 11 of 24 (46%) |
| Top barrier | Long form: 13 of 24 (54%) |
| Top task | Complete form: 12 of 24 (50%) |
| Top success metric | Completion rate: 10 of 24 (42%) |
| Biggest overlap | Long form and Complete form: 8 personas |
| Labels problem | Unclear labels and Review confirmation: 5 of 8 |

## 6. Design recommendations

1. Split the long form into short steps with a progress bar and save-and-resume.
2. Rewrite labels in plain language and add helper text.
3. Add a clear comparison of options before sign-up.
4. Make the confirmation screen a scannable summary with edit links.
5. Meet WCAG AA colour contrast (4.5:1).
6. Track completion rate as the main KPI; error count and time on task as secondary KPIs.
7. Do not ask for real financial details in early onboarding.

## 7. Validation

8 validation cases, all passed. Each has an expected result, an observed result and evidence.

| ID | Type | Test | Result |
|---|---|---|---|
| V1 | Normal | Record count equals 24 | PASS |
| V2 | Normal | All persona IDs unique | PASS |
| V3 | Normal | Barrier counts add up to 24 | PASS |
| V4 | Empty input | Blank barrier is flagged, not filled | PASS |
| V5 | Rule violation | Non-synthetic ID and unlisted barrier rejected | PASS |
| V6 | Normal | Valid test record accepted | PASS |
| V7 | Data quality | No missing fields in original data | PASS |
| V8 | Privacy | No invalid IDs in original data | PASS |

## 8. Assumptions and limitations

- Each row is one fictional persona with one goal, barrier, task and success metric.
- Field names and values were not changed. Missing values would be flagged, never replaced.
- Only 24 synthetic records, so percentages are descriptive and cannot be generalised to real users.
- Counts show how often something happens, not why. The recommendations are ideas to test with real user research.

## 9. How to reproduce

1. Open `Task01-Research-Synthesis.xlsx`.
2. Check that `Original_Input` matches `practice-data.csv`.
3. Review the `Working_Copy` check columns, then `Synthesis` and `CrossTab`.
4. Open `Validation` and confirm every status shows PASS.

## 10. Repository structure

```
/data        practice-data.csv, data-dictionary.csv
/analysis    Task01-Research-Synthesis.xlsx
/report      Task01-Research-Synthesis-Report.docx
/images      1-user-goals.png ... 6-research-synthesis-summary.png
README.md
```

## 11. What I learned

- How to turn raw research data into clear themes and insights.
- How to validate my own work with normal, empty and rule-breaking test cases.
- How to keep user research privacy-safe by using only synthetic data.
