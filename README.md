<div align="center">

# 📱 Student Social Media Addiction Dashboard

### *"Less Scrolling, More Living."* 🌱

An interactive **Power BI** dashboard exploring how social media usage affects students' **sleep 😴, mental health 🧠, academic performance 🎓 and relationships ❤️**.

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Excel](https://img.shields.io/badge/Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![DAX](https://img.shields.io/badge/DAX-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge)

![Executive Overview](Executive_Overview.png)

</div>

---

## 📑 Table of Contents

- [📖 Project Overview](#-project-overview)
- [🎯 Business Problem & Objectives](#-business-problem--objectives)
- [🗂️ Dataset](#️-dataset)
- [🛠️ Tools & Skills Used](#️-tools--skills-used)
- [🧹 Data Preparation & Modeling](#-data-preparation--modeling)
- [📊 Dashboard Pages](#-dashboard-pages)
- [🔢 Key Metrics (KPIs)](#-key-metrics-kpis)
- [🔍 What I Found (Key Insights)](#-what-i-found-key-insights)
- [💡 Recommendations](#-recommendations)
- [⚠️ Limitations](#️-limitations)
- [🚀 Future Improvements](#-future-improvements)
- [📁 Repository Structure](#-repository-structure)
- [▶️ How to Use](#️-how-to-use)
- [👤 Author](#-author)

---

## 📖 Project Overview

Social media is a core part of student life, but heavy use is often linked to poor sleep, lower wellbeing and weaker academic outcomes.

This project analyses survey-style data of **705 students from 110 countries** (ages 18–24) to understand **who is most affected, on which platforms, and what the warning signs look like**.

The report has **7 pages** with KPI cards, slicers, navigation buttons and an interactive **"Story View"** that lets the viewer switch between a **Gender lens** and an **Academic Level lens**.

---

## 🎯 Business Problem & Objectives

**❓ Problem:** Universities, schools and parents lack a simple view of how social media habits connect to student wellbeing and performance.

**✅ Objectives**

- 📏 Measure overall usage, addiction level, sleep and mental health across the student population
- 🔎 Identify which **platforms, age groups and academic levels** carry the highest risk
- 🎓 Quantify the link between usage and **academic performance**
- ❤️ Understand the role of **relationship status and conflicts** caused by social media
- 💡 Turn the findings into **practical recommendations**

---

## 🗂️ Dataset

**Source file:** `Students_Social_Media_Addiction.xlsx` — 2 sheets joined on `Student_ID` · **705 rows** · no missing values · no duplicates

| 📄 Sheet | 🧾 Columns |
|---|---|
| **Student Details** | `Student_ID`, `Age`, `Gender`, `Academic_Level`, `Country`, `Sleep_Hours_Per_Night`, `Mental_Health_Score`, `Relationship_Status`, `Conflicts_Over_Social_Media`, `Addicted_Score` |
| **Platform Details** | `Student_ID`, `Avg_Daily_Usage_Hours`, `Most_Used_Platform`, `Affects_Academic_Performance` (Yes/No) |

**📐 Scales**

| Field | Range | Meaning |
|---|---|---|
| `Addicted_Score` | 2 – 9 | Higher = more addicted |
| `Mental_Health_Score` | 4 – 9 | Higher = better |
| `Conflicts_Over_Social_Media` | 0 – 5 | Higher = more conflicts |
| `Avg_Daily_Usage_Hours` | 1.5 – 8.5 | Hours per day |

---

## 🛠️ Tools & Skills Used

| Category | Details |
|---|---|
| 📊 **Power BI Desktop** | Data modeling, DAX measures, visuals, slicers, bookmarks, page navigation |
| 🔧 **Power Query** | Data cleaning and shaping |
| 📗 **Excel** | Source data |
| 🧠 **Skills shown** | Data cleaning · Relational modeling · DAX · KPI design · Dashboard UX & storytelling · Insight generation |

---

## 🧹 Data Preparation & Modeling

1. 📥 Loaded both sheets into Power BI and related them on `Student_ID` (one-to-one)
2. ✅ Checked data types, nulls and duplicates (none found)
3. 🧮 Created calculated columns and measures, for example:
   - **Health Band** (Good / Average), derived from `Mental_Health_Score`
   - **Conflict Level** (Low / Medium), derived from `Conflicts_Over_Social_Media`
   - **Addicted Student Count**: students with a high addiction score (≥ 8)
   - **% Affected Academically** = students with `Affects_Academic_Performance = "Yes"` ÷ total students
4. 🎛️ Built slicers (Country, Academic Level, Gender, Age) and navigation buttons between pages

---

## 📊 Dashboard Pages

### 1️⃣ Executive Overview
High-level KPIs, addiction score by academic level, average usage by age and gender split.

![Executive Overview](Executive_Overview.png)

### 2️⃣ Mental Health & Lifestyle
Country vs health band table, **addiction vs mental health scatter plot** and **average sleep by age**.

![Mental Health & Lifestyle](Mental_Health_And_Lifestyle.png)

### 3️⃣ Academic Impact
Usage by academic level and academic impact (Yes/No) by platform, filtered with an age slicer.

![Academic Impact](Academic_Impact.png)

### 4️⃣ Relationships & Conflicts
Conflict level by relationship status, relationship distribution and a student-wise addiction table with Country and Academic Level slicers.

![Relationships and Conflicts](Relationship_and_conflicts.png)

### 5️⃣ Interactive Story View
Navigation buttons switch between a **Gender view** and an **Academic Level view** of usage hours and most-used platform.

| 👫 Gender View | 🎓 Academic Level View |
|---|---|
| ![Gender View](Interactive_Story_View_(gender).png) | ![Academic Level View](Interactive_Story_View_(Academic).png) |

### 6️⃣ Student Profile
Detailed student demographics table with summary KPI cards.

![Student Profile](Student_Profile.png)

---

## 🔢 Key Metrics (KPIs)

| 📌 KPI | 📈 Value |
|---|---|
| 👥 Total students | **705** |
| 📱 Average daily usage | **4.92 hrs** |
| 😴 Average sleep | **6.87 hrs / night** |
| 🔥 Average addiction score | **6.44 / 9** |
| 🧠 Average mental health score | **6.23** |
| ⚔️ Average conflicts over social media | **2.85** |
| 🎓 Students affected academically | **64.3%** (453 students) |
| 🚨 Highly addicted students (score ≥ 8) | **199** (28%) |
| 👫 Gender split | 353 Female (50.1%) / 352 Male (49.9%) |

---

## 🔍 What I Found (Key Insights)

### 1️⃣ More screen time = less sleep and lower wellbeing

| ⏱️ Daily usage | 👥 Students | 😴 Avg sleep | 🧠 Avg mental health | ⚔️ Avg conflicts | 🎓 % affected academically |
|---|---:|---:|---:|---:|---:|
| ≤ 3 hrs | 49 | 8.2 hrs | 7.9 | 1.4 | **0%** |
| 3–4 hrs | 120 | 8.0 hrs | 7.2 | 2.0 | 22% |
| 4–5 hrs | 242 | 7.1 hrs | 6.5 | 2.6 | 57% |
| 5–6 hrs | 151 | 6.3 hrs | 5.7 | 3.3 | **97%** |
| 6+ hrs | 143 | 5.7 hrs | 4.9 | 4.0 | **100%** |

> 🚩 **The 5-hour mark is a tipping point.** Almost every student above it reports an academic impact, and they sleep well under the recommended 7–9 hours.

### 2️⃣ Addiction and mental health move in opposite directions

- 📉 Addiction vs mental health: very strong negative relationship (**correlation ≈ −0.95**)
- 📈 Addiction vs usage hours: **≈ +0.83**
- ⚔️ Addiction vs conflicts: **≈ +0.93**
- 😴 Addiction vs sleep: **≈ −0.76**

### 3️⃣ High school students are the most at-risk group

| 🎓 Academic level | 🔥 Avg addiction | 📱 Avg usage | 🧠 Avg mental health | 📚 % affected academically |
|---|---:|---:|---:|---:|
| **High School** | **8.0** | **5.5–5.7 hrs** | **5.1** | **93%** |
| Undergraduate | 6.5 | 5.0 hrs | 6.2 | 65% |
| Graduate | 6.2 | 4.8 hrs | 6.4 | 61% |

Risk **declines with age and education level**: 18-year-olds have the highest addiction (7.8) and 23-year-olds the lowest (5.7).

> ℹ️ The high school group is small (n = 27), so treat this as a strong signal rather than a firm conclusion.

### 4️⃣ Platform matters: TikTok, WhatsApp and Snapchat are the high-risk ones

- 📸 **Instagram (35%), TikTok (22%) and Facebook (17%)** are the most-used platforms, covering about 75% of students
- 🔥 Among highly addicted students (score ≥ 8), **TikTok (78) and Instagram (63)** dominate
- 💼 Professional or lower-engagement platforms (**LinkedIn, LINE, VKontakte**) show **no academic impact**

| 📲 Platform | 👥 Students | ⏱️ Avg usage | 🔥 Avg addiction | 🎓 % affected academically |
|---|---:|---:|---:|---:|
| WhatsApp | 54 | 6.5 hrs | 7.5 | 100% |
| TikTok | 154 | 5.3 hrs | 7.4 | 94% |
| Snapchat | 13 | 5.1 hrs | 7.5 | 92% |
| Instagram | 249 | 4.9 hrs | 6.6 | 69% |
| Facebook | 123 | 4.5 hrs | 5.7 | 30% |
| LinkedIn | 21 | 2.5 hrs | 3.8 | 0% |

### 5️⃣ Gender differences are small

Female students average slightly higher usage (**5.0 vs 4.8 hrs**) and addiction (**6.5 vs 6.4**), while males score marginally higher on mental health (**6.3 vs 6.2**). Gender is **not** a strong driver compared with academic level or platform.

### 6️⃣ Relationships and conflicts

- 💙 **54%** of students are single, **41%** in a relationship and **4.5%** "Complicated"
- 💔 Students with a **"Complicated"** status have the **highest addiction (7.0)** and the most conflicts (3.0), though the group is small (32 students)
- 🤝 Single and In-Relationship students look similar on addiction (6.5 and 6.3)

### 7️⃣ Geography 🌍

Among countries with 10+ students:

| 🔺 Highest avg addiction | 🔻 Lowest avg addiction |
|---|---|
| 🇺🇸 USA (8.6) | 🇯🇵 Japan (3.5) |
| 🇮🇳 India (7.5) | 🇩🇪 Germany (3.9) |
| 🇧🇩 Bangladesh (7.5) | 🇩🇰 Denmark and 🇨🇭 Switzerland (4.3) |

### 8️⃣ Sleep pattern by age 😴

Average sleep rises from **5.5 hrs at age 18** to about **7.1 hrs at age 22**, then eases slightly. The youngest students are the most sleep-deprived, which lines up with their higher usage and addiction.

---

## 💡 Recommendations

### 🏫 For schools & universities
- 🎯 **Prioritise high school and first-year students** with digital-wellbeing programmes
- ⏱️ Promote a **soft usage target of under 4–5 hours/day**, since academic impact rises sharply beyond 5 hours
- 🌙 Run **sleep-hygiene campaigns** (device-free bedtime routines, "no phone after X pm" challenges)
- 🩺 Add **screening for high addiction score + low sleep + frequent conflicts** to student counselling

### 📲 For platform-focused action
- 🔥 Focus interventions on **TikTok, WhatsApp and Snapchat** users
- 💼 Encourage **purposeful use** (learning, networking) instead of passive scrolling

### 👨‍👩‍👧 For parents & students
- ⏰ Use built-in **screen-time limits and app timers**; switch on "Do Not Disturb" at night
- ⚠️ Treat frequent arguments over social media as an **early warning sign**

### 🔬 For further work
- 🌍 Compare countries with low addiction scores (Japan, Germany, Denmark, Switzerland) to learn which habits or policies might help

---

## ⚠️ Limitations

- 🔗 **Correlation is not causation.** The data shows association, not proof that social media *causes* lower sleep or grades
- 🧪 Very strong correlations (≈ 0.9+) suggest the data may be partly synthetic or self-reported, so real-world relationships are likely weaker
- 📉 The **high school group is small (27 students)** and several countries have only 1–2 students
- 📝 "Affects academic performance" is a **Yes/No self-report**, not actual grades
- 📱 Platform = **"most used"** only; students use several platforms

---

## 🚀 Future Improvements

### 🔬 Analysis
- 🎓 Add **actual academic data** (GPA, attendance) to replace the Yes/No flag
- 🤖 Build a **risk-scoring model** (e.g. logistic regression or decision tree in Python) to predict high-risk students
- 📅 Add **time-based data** (survey waves) for trend analysis and before/after intervention tracking
- ➕ Include more variables: screen time by hour, content type, physical activity, part-time work, socio-economic background
- 📐 Test **statistical significance** (t-tests, ANOVA) for group differences

### 🎨 Dashboard
- 🛠️ Show the most-used platform by **mode/count** instead of "First Most_Used_Platform", and replace "Sum of Age" totals with **average age**
- 📊 Add **High / Low conflict bands** (the current chart only shows Low and Medium) and a proper Health Band legend
- 🗺️ Add **tooltips, drill-through pages, a map visual** and a **decomposition tree**
- 🔖 Add **bookmarks, a consistent navigation menu** and a **mobile layout**
- 🔐 Add **Row-Level Security** so institutions only see their own students
- ☁️ Publish to **Power BI Service** with scheduled refresh

---

## 📁 Repository Structure

```
student-social-media-addiction-powerbi/
├── README.md
├── Student_Social_Media_Addiction_Power_BI.pbix   # Power BI report
├── Students_Social_Media_Addiction.xlsx           # Source data
├── DAX_Measures.md                                # (optional) measure definitions
└── images/                                        # Dashboard screenshots
    ├── 1_Executive_Overview.png
    ├── 2__Mental_Health_And_Lifestyle.png
    ├── 3__Academic_Impact.png
    ├── 4__Relationship_and_conflicts.png
    ├── 5__Interactive_Story_View__gender_.png
    ├── 5_Interactive_Story_View__Academic_.png
    └── 6_Student_Profile.png
```

---

## ▶️ How to Use

1. 📥 Clone this repository:
   ```bash
   git clone https://github.com/Pratikkohad1999/student-social-media-addiction-powerbi.git
   ```
2. 📂 Open the `.pbix` file in **Power BI Desktop** (free from Microsoft)
3. 🔄 If prompted, update the data source path: *Home → Transform data → Data source settings* and point it to `Students_Social_Media_Addiction.xlsx`
4. 🎛️ Use the **slicers** and **navigation buttons** to explore each page

---

## 👤 Author

**Praatik Kohadd**

[![GitHub](https://img.shields.io/badge/GitHub-Pratikkohad1999-181717?style=for-the-badge&logo=github)](https://github.com/Pratikkohad1999)

<div align="center">
<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=130&section=footer&text=Thanks%20for%20visiting!%20⭐%20Star%20my%20repos%20if%20you%20find%20them%20useful&fontSize=16&fontColor=aad4f5&fontAlignY=65&animation=twinkling"/>
</div>
