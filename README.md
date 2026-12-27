# GenTech HR Dashboard

An HR analytics project for **GenTech** (74 employees, 5 departments). It answers how pay, training and experience differ across the company, and asks the question that matters most for HR: **what drives performance?**

**Built with:** Excel (pivot tables, slicers, interactive dashboard) · Python (Pandas, SciPy, Matplotlib) for checking the numbers and deeper analysis.

![GenTech HR Dashboard in Excel](images/00_excel_dashboard.jpeg)

## Key findings

1. **Performance is the biggest issue.** 58% of employees are rated *Needs Improvement*, and the average rating is 2.35 out of 5. Only 16% are *High Performers*.
2. **Pay is not linked to performance.** Salary barely changes with rating (Spearman ρ = 0.03), so pay doesn't reward results.
3. **Training spend doesn't show up in performance.** £53,300 went on training (about £720 per employee), with no link to ratings (ρ = 0.04). Technical Tools, the most taken course, has the fewest high performers (5%).
4. **Marketing pays most, Development least:** £48,612 vs £41,542 average total compensation, a gap of £7,070.
5. **IT Support performs best** (average rating 2.7, and only 36% *Needs Improvement*), even though its pay is below the company average.
6. **Content Creators (£56,667), Recruiters (£51,667) and Analysts (£51,111)** are the best-paid roles. **DevOps and Software Engineers** are the lowest (£40,000).

## Questions and answers

| Question | Answer |
|---|---|
| Which department has the highest average total compensation? | Marketing, £48,612, followed by Finance (£47,433) and HR (£46,433) |
| Are there salary gaps across roles? | Yes. Average salary ranges from £40,000 (DevOps, Software Engineer) to £56,667 (Content Creator) |
| How many employees take part in each training area? | Technical Tools 20, Project Management 18, Technical 17, Leadership 17, Teamwork 2 |
| How does experience vary by role? | Technicians have the longest tenure (5.4 years) and Content Creators (3.0) and SEO Specialists (3.3) the shortest |
| **What drives performance?** | Not pay (ρ = 0.03), not training cost (ρ = 0.04), and only weakly tenure (ρ = 0.13, not significant) |

## Charts

| | |
|---|---|
| ![Compensation by department](images/01_compensation_by_department.png) | ![Salary by role](images/02_salary_by_role.png) |
| ![Performance by department](images/03_performance_by_department.png) | ![Salary vs performance](images/04_salary_vs_performance.png) |
| ![Training participation](images/05_training_participation.png) | |

## Recommendations

1. **Make performance the priority.** With 58% below standard, set clear goals per role and run quarterly reviews. Learn from IT Support, which has the fewest low performers.
2. **Link pay to results.** Add a performance component, such as a bonus for ratings 4–5, so pay rewards contribution, not just role.
3. **Measure training impact.** Track ratings before and after each course, and review Technical Tools, which has high uptake and few high performers.
4. **Review engineering pay.** DevOps and Software Engineers earn the least despite high market demand. Benchmark them to reduce turnover risk.
5. **Grow Teamwork training.** Only 2 employees took it.

## Data and method

- **Data:** GenTech HR records with employee ID, department, role, salary (£), years with the company, performance rating (1–5), last training course and its cost, and total compensation (salary + training cost).
- **Excel:** pivot tables and slicers feed the interactive **Dashboard** sheet. The **Summary** sheet gives headcount, average salary and average rating per department.
- **Python** ([`notebooks/hr_analysis.ipynb`](notebooks/hr_analysis.ipynb)): checks the Excel numbers, cleans the data, adds the performance analysis and creates the charts in `images/`.

### Data quality fixes (December 2026)

- One department entered as `marketing` was corrected to `Marketing`, and a name typo (`Emloyee 1`) was fixed.
- The Summary sheet's *Average Performance Rating* was averaging *Years with Company* by mistake. It now averages the rating column and shows one decimal place.
- The pivot tables refresh automatically when the file opens, so they pick up these fixes.

**Limits:** 74 employees is a small sample, and some roles appear in unexpected departments (for example, Accountants in Development). Read role-by-department patterns with care. Correlation does not prove cause.

## How to use

1. Download **`GenTech_HR_Analytics.xlsx`** and open it in Excel. Click **Enable Editing** so the pivot tables refresh.
2. Open the **Dashboard** sheet and use the **Department** slicer to filter all charts.
3. To rerun the Python analysis:
   ```bash
   pip install -r requirements.txt
   jupyter notebook notebooks/hr_analysis.ipynb
   ```

## Author

**Jones Yaw Kwamehene**, Agri-Climate Data Analyst
[LinkedIn](https://www.linkedin.com/in/jones-kwamehene-885a6a25a) · [jaytech9.com](https://jaytech9.com) · [joneskwamehene@gmail.com](mailto:joneskwamehene@gmail.com)
