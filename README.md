<div align="center">

# 📱 Student Social Media Addiction Dashboard (Power BI)


> **"Less Scrolling, More Living."**
> An interactive Power BI dashboard that explores how social media usage relates to students' sleep, mental health, academic performance and personal relationships.
>
</div>

---

## 📸 Dashboard Preview

![Executive Overview](images/1_Executive_Overview.png)
---
📌 Table of Contents
Project Overview
Business Problem & Objectives
Dataset
Tools & Skills Used
Data Preparation & Modeling
Dashboard Pages
Key Metrics (KPIs)
What I Found (Key Insights)
Recommendations
Limitations
Future Improvements
Repository Structure
How to Use
Author


## 📑 Table of Contents

1.  [Project Overview](#-project-overview)
2.  [Business Problem & Objectives](#-business-problem-&-Objectives)
3.  [Dataset](#-Dataset)
4.  [Tools & Skills Used](#-Tools-&-Skills-Used)
5.  [Dashboard Pages](#-Dashboard-Pages)
6.  [Key Metrics (KPIs)](#-Key-Metrics-(KPIs))
7.  [What-I-Found-(Key-Insights)](#-What-I-Found-(Key-Insights))
8.  [Recommendations](#-Recommendations)
9.  [Limitations](#-Limitations)
10. [Future Improvements](#-Future-Improvements)
11. [Repository Structure](#-repository-structure)
12. [How to Use This Project](#-how-to-use-this-project)
13. [Author](#-author)

---
📖 Project Overview
Social media is a core part of student life, but heavy use is often linked to poor sleep, lower wellbeing and weaker academic outcomes. This project analyses survey-style data of 705 students from 110 countries (ages 18–24) to understand who is most affected, on which platforms, and what the warning signs look like.
The report has 7 pages with KPI cards, slicers, drill-through style navigation buttons and an interactive "story view" that lets the viewer switch between a Gender lens and an Academic Level lens.
🎯 Business Problem & Objectives
Problem: Universities, schools and parents lack a simple view of how social media habits connect to student wellbeing and performance.
Objectives
Measure overall usage, addiction level, sleep and mental health across the student population.
Identify which platforms, age groups and academic levels carry the highest risk.
Quantify the link between usage and academic performance.
Understand the role of relationship status and conflicts caused by social media.
Turn the findings into practical recommendations.
🗂️ Dataset
Source file: `Students_Social_Media_Addiction.xlsx` (2 sheets, joined on `Student_ID`, 705 rows, no missing values, no duplicates).
Sheet	Columns
Student Details	`Student_ID`, `Age`, `Gender`, `Academic_Level`, `Country`, `Sleep_Hours_Per_Night`, `Mental_Health_Score`, `Relationship_Status`, `Conflicts_Over_Social_Media`, `Addicted_Score`
Platform Details	`Student_ID`, `Avg_Daily_Usage_Hours`, `Most_Used_Platform`, `Affects_Academic_Performance` (Yes/No)
Scales: `Addicted_Score` 2–9 (higher = more addicted) · `Mental_Health_Score` 4–9 (higher = better) · `Conflicts_Over_Social_Media` 0–5 · Usage 1.5–8.5 hrs/day.
🛠️ Tools & Skills Used
Power BI Desktop: data modeling, DAX measures, visuals, slicers, bookmarks & page navigation buttons
Power Query: cleaning and shaping
Excel: source data
Skills shown: data cleaning, relational modeling, DAX, KPI design, dashboard UX/storytelling, insight generation
🧹 Data Preparation & Modeling
Loaded both sheets into Power BI and related them on `Student_ID` (one-to-one).
Checked data types, nulls and duplicates (none found).
Created calculated columns / measures, for example:
Health Band (Good / Average) derived from `Mental_Health_Score`
Conflict Level (Low / Medium) derived from `Conflicts_Over_Social_Media`
Addicted Student Count (students with a high addiction score, i.e. ≥ 8)
% Affected Academically = students with `Affects_Academic_Performance = "Yes"` ÷ total students
Built slicers (Country, Academic Level, Gender, Age) and navigation buttons between pages.
> 💡 Paste your exact DAX measures in a `DAX_Measures.md` file so reviewers can see your logic.
📊 Dashboard Pages
1️⃣ Executive Overview
High-level KPIs plus addiction score by academic level, average usage by age and gender split.
![Executive Overview](images/1_Executive_Overview.png)
2️⃣ Mental Health & Lifestyle
Country vs health band table, addiction vs mental health scatter, and average sleep by age.
![Mental Health & Lifestyle](images/2__Mental_Health_And_Lifestyle.png)
3️⃣ Academic Impact
Usage by academic level and the academic impact (Yes/No) by platform, filtered by an age slicer.
![Academic Impact](images/3__Academic_Impact.png)
4️⃣ Relationships & Conflicts
Conflict level by relationship status, relationship distribution and a student-wise addiction table with Country / Academic Level slicers.
![Relationships and Conflicts](images/4__Relationship_and_conflicts.png)
5️⃣ Interactive Story View (Gender & Academic Level)
Navigation buttons switch between two views of usage hours and most-used platform.
![Gender View](images/5__Interactive_Story_View__gender_.png)
![Academic Level View](images/5_Interactive_Story_View__Academic_.png)
6️⃣ Student Profile
Detailed student demographics table plus summary KPI cards.
![Student Profile](images/6_Student_Profile.png)
🔢 Key Metrics (KPIs)
KPI	Value
Total students	705
Average daily usage	4.92 hrs
Average sleep	6.87 hrs / night
Average addiction score	6.44 / 9
Average mental health score	6.23
Average conflicts over social media	2.85
Students affected academically	64.3% (453 students)
Highly addicted students (score ≥ 8)	199 (28%)
Gender split	353 Female (50.1%) / 352 Male (49.9%)
🔍 What I Found (Key Insights)
1. More screen time goes hand in hand with less sleep and lower wellbeing
Daily usage	Students	Avg sleep	Avg mental health	Avg conflicts	% affected academically
≤ 3 hrs	49	8.2 hrs	7.9	1.4	0%
3–4 hrs	120	8.0 hrs	7.2	2.0	22%
4–5 hrs	242	7.1 hrs	6.5	2.6	57%
5–6 hrs	151	6.3 hrs	5.7	3.3	97%
6+ hrs	143	5.7 hrs	4.9	4.0	100%
The 5-hour mark is a tipping point: almost every student above it reports an academic impact. Students above 5 hours also sleep well under the usual 7–9 hour recommendation.
2. Addiction and mental health move in opposite directions
The scatter plot shows a very strong negative relationship (correlation ≈ −0.95) between addiction score and mental health score. Addiction also tracks closely with usage hours (≈ +0.83) and with conflicts (≈ +0.93). Sleep is negatively related to addiction (≈ −0.76).
3. High school students are the most at-risk group
Academic level	Avg addiction	Avg usage	Avg mental health	% affected academically
High School	8.0	5.5–5.7 hrs	5.1	93%
Undergraduate	6.5	5.0 hrs	6.2	65%
Graduate	6.2	4.8 hrs	6.4	61%
Risk declines with age and education level: 18-year-olds have the highest addiction (7.8) and 23-year-olds the lowest (5.7). (Note: the high school group is small, n = 27, so treat it as a strong signal rather than a firm conclusion.)
4. Platform matters: TikTok, WhatsApp and Snapchat are the high-risk ones
Instagram (35%), TikTok (22%) and Facebook (17%) are the most-used platforms, covering about 75% of students.
Short-form / messaging platforms are most associated with harm:
Platform	Students	Avg usage	Avg addiction	% affected academically
WhatsApp	54	6.5 hrs	7.5	100%
TikTok	154	5.3 hrs	7.4	94%
Snapchat	13	5.1 hrs	7.5	92%
Instagram	249	4.9 hrs	6.6	69%
Facebook	123	4.5 hrs	5.7	30%
LinkedIn	21	2.5 hrs	3.8	0%
Professional or lower-engagement platforms (LinkedIn, LINE, VKontakte) show no academic impact.
Among highly addicted students (score ≥ 8), TikTok (78) and Instagram (63) dominate.
5. Gender differences are small
Female students average slightly higher usage (5.0 vs 4.8 hrs) and addiction (6.5 vs 6.4), while males score marginally higher on mental health (6.3 vs 6.2). The gap is small, so gender is not a strong driver compared with academic level or platform.
6. Relationships and conflicts
54% of students are single, 41% in a relationship and 4.5% "Complicated".
Students with a "Complicated" status have the highest addiction (7.0) and highest conflicts (3.0), though the group is small (32 students).
Single and In-Relationship students look similar on addiction (6.5 and 6.3).
7. Geography
Among countries with 10+ students, the USA (8.6), India (7.5) and Bangladesh (7.5) have the highest average addiction scores, while Japan (3.5), Germany (3.9), Denmark and Switzerland (4.3) have the lowest. The country table on the Mental Health page also shows health bands differ widely by country.
8. Sleep pattern by age
Average sleep rises from 5.5 hrs at age 18 to about 7.1 hrs at age 22, then eases slightly. The youngest students are the most sleep-deprived, which lines up with their higher usage and addiction.
💡 Recommendations
For schools & universities
Prioritise high school and first-year students with digital-wellbeing programmes, since they show the highest addiction, lowest sleep and lowest mental health.
Set a soft usage target of under 4–5 hours/day and promote it through awareness campaigns, as academic impact rises sharply beyond 5 hours.
Run sleep-hygiene campaigns (device-free bedtime routines, "no phone after X pm" challenges).
Include screening for high addiction score + low sleep + frequent conflicts in student counselling.
For platform-focused action
Focus interventions on TikTok, WhatsApp and Snapchat users, who show the strongest links to heavy use and academic impact.
Encourage purposeful use (e.g. LinkedIn-style learning or networking) instead of passive scrolling.
For parents & students
Use built-in screen-time limits and app timers; switch on "Do Not Disturb" at night.
Treat frequent arguments over social media as an early warning sign.
For further work
Compare countries with low addiction scores (Japan, Germany, Denmark, Switzerland) to learn what habits or policies might help.
⚠️ Limitations
Correlation is not causation. The data shows association, not proof that social media causes lower sleep or grades. Students with poor wellbeing may also use social media more.
Very strong correlations (≈ 0.9+) suggest the data may be partly synthetic or self-reported survey data, so real-world relationships are likely weaker.
The high school group is small (27 students) and several countries have only 1–2 students, so country-level comparisons need care.
"Affects academic performance" is a Yes/No self-report, not actual grades.
Platform = "most used" only; students use several platforms.
🚀 Future Improvements
Analysis
Add actual academic data (GPA, attendance) to replace the Yes/No flag.
Build a risk-scoring model (e.g. logistic regression or decision tree in Python) to predict which students are likely to be highly addicted or academically affected.
Add time-based data (survey waves) for trend analysis and before/after intervention tracking.
Include more variables: screen time by hour, content type, physical activity, part-time work, socio-economic background.
Test statistical significance (t-tests, ANOVA) for group differences.
Dashboard
Fix and polish a few visuals: show the most-used platform by mode/count instead of "First Most_Used_Platform", and replace the "Sum of Age" totals with average age (a total age is not meaningful).
Add High / Low conflict bands (the current chart only shows Low and Medium) and a proper "Health Band" legend.
Add tooltips and drill-through pages, a map visual of addiction by country, and a decomposition tree for root-cause exploration.
Add bookmarks, a consistent navigation menu on every page and mobile layout.
Add Row-Level Security / parameters so institutions can see only their own students.
Publish to Power BI Service with a scheduled refresh.
📁 Repository Structure
```
├── README.md
├── Student_Social_Media_Addiction_Power_BI.pbix   # Power BI report
├── Students_Social_Media_Addiction.xlsx           # Source data
├── images/                                        # Dashboard screenshots
│   ├── 1_Executive_Overview.png
│   ├── 2__Mental_Health_And_Lifestyle.png
│   ├── 3__Academic_Impact.png
│   ├── 4__Relationship_and_conflicts.png
│   ├── 5__Interactive_Story_View__gender_.png
│   ├── 5_Interactive_Story_View__Academic_.png
│   └── 6_Student_Profile.png
└── DAX_Measures.md                                # (optional) measure definitions
```
▶️ How to Use
Clone or download this repository:
```bash
   git clone https://github.com/<your-username>/<your-repo-name>.git
   ```
Open the `.pbix` file in Power BI Desktop (free download from Microsoft).
If prompted, update the data source path to point to `Students_Social_Media_Addiction.xlsx` (Home → Transform data → Data source settings).
Use the slicers and navigation buttons to explore each page.
## 👤 Author

**Praatik Kohadd**
- 💼 GitHub: [@Pratikkohad1999](https://github.com/Pratikkohad1999)
- 🔗 LinkedIn: [@pratik-kohad-🇮🇳-ab865719a](linkedin.com/in/pratik-kohad-🇮🇳-ab865719a/)

---
⭐ If you found this project useful, please give it a star!
