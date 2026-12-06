# HR analytics with pandas and DuckDB

Which workforce and recruiting patterns deserve follow-up, and which records need reconciliation first? The [executed notebook](HR-Analytics.ipynb) answers 26 SQL questions and draws 6 charts from the results.

## Run in VS Code

1. Open the project folder containing this README. Use Python 3.13 and the VS Code Python and Jupyter extensions.
2. Run `python -m venv .venv`, select that interpreter, then open a new terminal and run `python -m pip install -r requirements.txt`.
3. Open `HR-Analytics.ipynb`, select the same kernel, and choose **Run All**. The cells read the included `dataset/` files, save figures in `charts/` and regenerate this README.

| Analytical extract | Rows loaded | Columns loaded |
|---|---:|---:|
| `dataset/employee_data.csv` | 3,000 | 11 |
| `dataset/employee_engagement_survey_data.csv` | 3,000 | 5 |
| `dataset/training_and_development_data.csv` | 3,000 | 7 |
| `dataset/recruitment_data.csv` | 3,000 | 7 |

The included extracts use recoded join keys and analytical fields. The notebook selects the documented columns. Recruitment stays separate from employee records.

## Findings for HR

**Timing audit.** 1,051 of 3,000 surveys (35.0%) and 1,029 of 3,000 training records (34.3%) are dated after recorded exit. Check these dates with HR.

**Q05 · Status.** 991 of 2,458 Active records (40.3%) have an exit date. Reconcile the roster before calculating turnover.

**Q02 · Concentration.** Production accounts for 64.6% of Active records. The three largest departments account for 92.1%.

**Q06 · Performance coding.** Software Engineering has 115 of 115 labeled employees in Fully Meets (100.0%). Numeric ratings on the same labeled records span 1–5 (5 distinct scores, n=115). A default or mapping rule is plausible. Verify the label assignment with HR.

**Q12 · Engagement.** Admin Offices ranks first at 37 of 80 (46.2%, 95% Wilson CI 35.7–57.1%). The overall department test gives p=0.115. Interpret the rank descriptively.

**Q14 · Performance and low engagement.** Pearson χ²(3)=6.00, p=0.112. The observed differences are compatible with sampling noise.

**Q17 · Program and outcome.** Pearson χ²(12)=24.70, p=0.01633, Cramér’s V=0.052 (a negligible effect size in this analysis). With Q12, Q14 and Q17 as a family of 3 omnibus tests, Q17 passes the Bonferroni cutoff of 0.01667 (adjusted p=0.04899). A wider family would change that threshold.

**Q19 · Training spend.** Communication Skills accounts for 21.8% of recorded training spend.

**Q22 and Q25 · Recruitment coverage.** At a minimum of eight observations, Q22 covers 68 of 636 titles and 603 of 3,000 applicants. Q25 covers 68 titles with valid desired salaries. Eight is a post-hoc cutoff chosen after 20 yielded no titles. By volume, Best boy has 3 Offered among 13 applicants (23.1%, individual 95% Wilson CI 8.2–50.3%).

**Q25 · Salary dispersion.** The largest minus smallest title IQR was 38,324 salary units. Across 9,999 fixed-size shuffles, the central 95% range was 35,644–52,548, upper-tail p=0.8938. The observed spread is compatible with random title assignments. The ranking provides little evidence of title-specific salary dispersion.

**Q26 · All matched employees.** Failed/Incomplete 2.948 (n=1,491) versus Passed/Completed 2.932 (n=1,509). Gap +0.016 points, 95% Welch CI [-0.087, +0.119], two-sided p=0.761. Tie-corrected Mann–Whitney U=1,132,239.5, p=0.754.

**Q26 · Date-ordered subset.** 737 of 3,000 matched employees (24.6%) qualify. Failed/Incomplete 3.015 (n=329) versus Passed/Completed 2.895 (n=408). Gap +0.121 points, 95% Welch CI [-0.092, +0.333], two-sided p=0.265. Tie-corrected Mann–Whitney U=70,219.0, p=0.270. Both estimates have the same sign. Both intervals include zero. This subset is selected on dates and overlaps the full population. Neither comparison estimates a training effect.

## Interpreting the data

Bounded salary and cost ranges, nearly balanced training outcomes and an approximately five-year start-date span are consistent with synthetic practice data. Occupational titles such as “Best boy”, “Race relations officer” and “Civil Service fast streamer” also resemble generated values. The source and generation method are unconfirmed. Rankings and exploratory tests describe these records.

## Figures

### Q04 · Monthly recorded starts and exits

![Monthly recorded starts and exits](charts/Q04.png)

### Q06 · Performance categories within departments

![Performance categories within departments](charts/Q06.png)

### Q12 · Low-engagement shares with 95% Wilson intervals

![Low-engagement shares with 95% Wilson intervals](charts/Q12.png)

### Q17 · Training outcomes by program

![Training outcomes by program](charts/Q17.png)

### Q19 · Training spend share by program

![Training spend share by program](charts/Q19.png)

### Q21 · Weekly application volume

![Weekly application volume](charts/Q21.png)

## Validation and limitations

The notebook reconciles department performance shares, active records with exit dates, respondent counts, training spend and the two matched populations against pandas. For Q25 it reproduces SQL quartiles before shuffling. For Q26 it checks Welch estimates against individual scores and repeats the comparison using ranks. Missing historical assignments, conflicting event dates and lack of baseline engagement limit causal interpretation. Currency units are unspecified.
