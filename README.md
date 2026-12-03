# Data Job Market Analysis (Python)

A pandas and seaborn analysis of 2023 US data job postings: which skills each data role asks for, how demand shifted over the year, how pay compares across roles, and which skills offer the best mix of demand and salary for data analysts.

**Headline findings**
- **SQL leads demand across all three main data roles.** It appears in 51% of Data Analyst, 68% of Data Engineer and 72% of Data Scientist postings.
- **Median pay is highest for Senior Data Scientists and Data Engineers** (about $130K). Senior Data Analysts earn less, a clear financial incentive to move toward data science or engineering.
- **Specialized cloud skills pay far more than everyday tools.** The 10th-highest-paid cloud skill sits around $150K, against about $80K for the 10th-highest non-cloud tool, but cloud skills appear in fewer postings.
- **Programming skills cluster at higher salaries** (about $90–98K median) than analyst tools like Excel and Power BI (about $82–93K).

## Data

2023 job-postings dataset from Luke Barousse's Python course, loaded from Hugging Face (`lukebarousse/data_jobs`). I built this project while completing the course.

## 1. Top skills by role

![Likelihood of skills in US job postings by role](Project_Time/Images/skill_demand_percentages.png)

- SQL is the top skill for all three roles. Python is second but much lower for analysts (27%), whose postings lean toward BI and spreadsheet tools.
- Three of the top five Data Engineer skills don't appear in the other two roles' top five, so it's the most specialized of the three.

Notebook: [`2_Skills_Intro.ipynb`](Project_Time/2_Skills_Intro.ipynb)

## 2. How analyst skill demand changed in 2023

![Trending top skills for data analysts](Project_Time/Images/Trending_Top_Skills.png)

- SQL stayed on top but fell from 63% of postings in January to 53% in December.
- Excel and Python swung in the second half of the year, then each rose about 5 percentage points in November and December.
- Tableau and Power BI held steady.

Notebook: [`3_Skills_Trend.ipynb`](Project_Time/3_Skills_Trend.ipynb)

## 3. Salary by role

![Salary distribution by role in the US](Project_Time/Images/Salary_Distribution_In_US.png)

- Senior Data Scientist and Data Engineer have the highest medians (about $130K).
- A few non-senior Data Scientist and Data Engineer postings reach $500–600K. These are outliers, possibly very niche roles or data errors, not typical pay.

Notebook: [`4_Salary Analysis.ipynb`](Project_Time/4_Salary%20Analysis.ipynb)

## 4. Highest-paid vs. most in-demand analyst skills

![Highest paid vs. most in-demand skills for data analysts](Project_Time/Images/Most_In_Demand_Skills_For_Data_Analysts_In_The_US.png)

- The best-paid skills are mostly specialized cloud and engineering tools. The most in-demand skills are everyday ones (SQL, Excel, Python, Tableau) at lower medians.
- Among common tools, programming and visualization skills (Python, Tableau, SQL) pay somewhat more than Microsoft tools (Excel, Power BI, PowerPoint), though the gap is only about $15K.

## 5. The optimal skills to learn

![Most optimal skills for data analysts](Project_Time/Images/Most_Optimal_Skills_for_Data_Analysts_in_the_US_with_Coloring_by_Technology.png)

*Each point is a skill: x = share of analyst postings that ask for it, y = median salary, colour = technology type.*

- Programming skills (blue) cluster at higher median salaries (about $90–98K) than analyst tools (about $82–93K), so for an analyst, adding programming skills is the clearer path to higher pay.

Notebook: [`5_Optimal_Skills.ipynb`](Project_Time/5_Optimal_Skills.ipynb)

## What I learned

- **Cleaning before analysis:** the skills column arrives as stringified lists, so it has to be parsed (`ast.literal_eval`) and exploded before anything can be counted.
- **Communicating with charts:** small choices like percentage axes, direct labels instead of legends, and `adjustText` for overlapping labels made the charts much easier to read.
- **Scoping:** deciding how deep to go on each question without losing the big picture.

## Limitations

- One year of postings (2023), so trends are short-term.
- Salaries are only present for a subset of postings, and medians for rare skills rest on few data points.

## Tools

Python (pandas, matplotlib, seaborn, adjustText) · Hugging Face `datasets` · Jupyter · VS Code · Git and GitHub

## How to run

```bash
pip install -r requirements.txt
jupyter notebook
```

Start with [`1_EDA_Intro.ipynb`](Project_Time/1_EDA_Intro.ipynb). The dataset downloads automatically on first run.
