# 🌙 Sleep Health & Lifestyle Analysis

**Python | Pandas | NumPy | Matplotlib | Seaborn | Jupyter Notebook**

An end-to-end Exploratory Data Analysis (EDA) project exploring sleep patterns, lifestyle habits, stress levels and selected health measurements across recorded sleep-disorder categories.

This project uses Python to inspect, clean, analyse and visualise the **Sleep Health and Lifestyle** dataset. The analysis focuses on patterns and associations in the available records; it does not provide medical diagnosis or establish causation.

---

## 📋 Table of Contents

1. [Project Overview](#-project-overview)
2. [Key Highlights](#-key-highlights)
3. [Dataset Schema & Preprocessing](#-dataset-schema--preprocessing)
4. [Repository Structure](#-repository-structure)
5. [15 Analytical Questions, Solutions & Visualisations](#-15-analytical-questions-solutions--visualisations)
   - [Category 1: Demographics & Sleep Disorders](#category-1-demographics--sleep-disorders-q1q3)
   - [Category 2: Sleep Duration, Quality & Stress](#category-2-sleep-duration-quality--stress-q4q6)
   - [Category 3: Lifestyle & BMI](#category-3-lifestyle--bmi-q7q8)
   - [Category 4: Health Measurements & Combined Analysis](#category-4-health-measurements--combined-analysis-q9q15)
6. [Executive Summary & Key Findings](#-executive-summary--key-findings)
7. [Limitations](#-limitations)
8. [Future Scope](#-future-scope)
9. [How to Run Locally](#-how-to-run-locally)
10. [Responsible Use](#-responsible-use)

---

## 🎯 Project Overview

Sleep is an important part of everyday life and can be associated with several lifestyle and health-related factors. This project explores how sleep duration, sleep quality, stress, physical activity, occupation, BMI category, blood pressure, heart rate and daily steps vary across the sleep-disorder categories recorded in the dataset.

### Project Objectives

- Understand the structure, variables and quality of the dataset.
- Check missing values, duplicates, data types, category consistency and potential outliers.
- Explore sleep patterns across demographic and occupational groups.
- Examine how stress and physical activity relate to sleep quality.
- Compare selected health measurements across recorded sleep-disorder categories.
- Present findings through statistical summaries and clear visualisations.

### Analytical Workflow

**Understand → Clean → Question → Analyse → Visualise → Interpret → Conclude**

---

## 📊 Key Highlights

- **374 records** and **13 original columns** in the source dataset.
- **15 columns** in the supplied cleaned dataset after separating blood pressure into systolic and diastolic values.
- **219 records (58.6%)** are labelled `No recorded disorder`; 77 are labelled `Insomnia` and 78 `Sleep Apnea`.
- The **30–39** age group is the largest group, with **142 individuals**.
- Engineers have the highest average sleep duration (**7.99 hours**) and sleep-quality score (**8.41**) among the occupation groups in this dataset.
- The Insomnia group has the lowest average sleep duration (**6.59 hours**) and the highest average stress score (**5.87**) among the three disorder categories.
- Stress level and sleep quality have a strong negative correlation (**r = -0.899**) in this dataset.
- Physical activity and sleep quality have a weak positive correlation (**r = 0.193**).
- The analysis covers **15 questions**, with question-specific calculations, observations and charts.

---

## 🧾 Dataset Schema & Preprocessing

### Dataset Information

| Attribute | Details |
|---|---|
| Dataset | Sleep Health and Lifestyle |
| Records | 374 |
| Original columns | 13 |
| Cleaned columns | 15 |
| File format | CSV |
| Analysis type | Exploratory Data Analysis |

### Main Variables

| Column | Description |
|---|---|
| Person ID | Individual record identifier |
| Gender | Gender category |
| Age | Age in years |
| Occupation | Occupation category |
| Sleep Duration | Sleep duration in hours |
| Quality of Sleep | Sleep-quality score |
| Physical Activity Level | Physical activity measurement (minutes) |
| Stress Level | Stress score |
| BMI Category | BMI category recorded in the dataset |
| Blood Pressure | Combined blood-pressure value |
| Heart Rate | Heart rate in beats per minute |
| Daily Steps | Daily step count |
| Sleep Disorder | Recorded sleep-disorder category |
| Systolic | Systolic blood-pressure value extracted from Blood Pressure |
| Diastolic | Diastolic blood-pressure value extracted from Blood Pressure |

### Cleaning & Preprocessing

The supplied cleaned CSV was reviewed in the notebook. The workflow includes:

1. Importing Pandas, NumPy, Matplotlib and Seaborn.
2. Loading the cleaned CSV and checking its shape, columns and data types.
3. Reviewing missing values and the recorded Sleep Disorder categories.
4. Checking duplicate rows.
5. Reviewing categorical values for inconsistent labels.
6. Using the already separated `Systolic` and `Diastolic` numeric columns for blood-pressure analysis.
7. Applying the IQR rule to flag potential numerical outliers for review.
8. Creating derived groups such as age bands, stress bands, activity groups and daily-step groups for selected comparisons.

**Important data interpretation:** blank Sleep Disorder entries in the source data were represented as `No recorded disorder` in the cleaned dataset. This is an analytical label for records without a recorded disorder; it does not confirm that an individual has no medical condition.

---

## 🗂️ Repository Structure

```text
Sleep-Health-Analysis/
│
├── README.md
├── Sleep_Health_Analysis_Complete.ipynb
├── Sleep_Health_Cleaned.csv
│
└── images/
    ├── Q01_sleep_disorder_distribution.png
    ├── Q02_age_group_disorder.png
    ├── Q03_occupation_sleep_profile.png
    ├── Q04_sleep_duration.png
    ├── Q05_sleep_quality_comparison.png
    ├── Q06_stress_analysis.png
    ├── Q07_physical_activity.png
    ├── Q08_bmi_analysis.png
    ├── Q09_blood_pressure.png
    ├── Q10_steps_heart_rate.png
    ├── Q11_stress_sleep_quality.png
    ├── Q12_activity_steps_sleep.png
    ├── Q13_combined_lifestyle_heatmap.png
    ├── Q14_occupation_patterns.png
    └── Q15_vital_measurements_boxplots.png
```

---

# 🔎 15 Analytical Questions, Solutions & Visualisations

The analysis is organised into four categories. Each question includes its objective, method, findings and a chart generated from the cleaned dataset.

## Category 1: Demographics & Sleep Disorders (Q1–Q3)

### Q1. Sleep Disorder Distribution

**Problem Statement**

What is the distribution of the three recorded sleep-disorder categories: No recorded disorder, Insomnia and Sleep Apnea? Compare their counts and percentages.

**Method**

- Used `value_counts()` to calculate category counts.
- Used `value_counts(normalize=True) * 100` to calculate percentages.
- Displayed the distribution using a pie chart.

**Solution & Findings**

| Sleep Disorder Category | Individuals | Percentage |
|---|---:|---:|
| No recorded disorder | 219 | 58.6% |
| Sleep Apnea | 78 | 20.9% |
| Insomnia | 77 | 20.6% |
| **Total** | **374** | **100%** |

**Observations & Insight**

- No recorded disorder is the largest category, representing 58.6% of the dataset.
- Sleep Apnea and Insomnia have similar representation, with 78 and 77 records respectively.
- The chart describes the labels in this dataset; `No recorded disorder` should not be interpreted as a clinical confirmation.

**Visualisation**

![Sleep disorder distribution](images/Q01_sleep_disorder_distribution.png)

---

### Q2. Age Group Analysis

**Problem Statement**

How are individuals distributed across age groups, and how does the recorded sleep-disorder category vary across those age groups?

**Method**

- Grouped ages into bands using `pd.cut()`.
- Used `value_counts()` to calculate the number of individuals in each age group.
- Used `pd.crosstab()` to compare sleep-disorder categories across age groups.
- Displayed the comparison using a grouped bar chart.

**Solution & Findings**

| Age Group | Individuals |
|---|---:|
| 27–29 | 19 |
| 30–39 | 142 |
| 40–49 | 117 |
| 50–59 | 96 |

The **30–39** age group is the largest, with 142 individuals.

**Observations & Insight**

- The 30–39 age band has the highest representation in the dataset.
- The 40–49 and 50–59 groups also contain substantial numbers of records.
- The grouped chart helps compare the recorded disorder categories within each age band; group sizes should be considered when interpreting differences.

**Visualisation**

![Age group and sleep disorder analysis](images/Q02_age_group_disorder.png)

---

### Q3. Occupation Analysis

**Problem Statement**

Which occupations are most represented, and how do average sleep duration and sleep quality vary by occupation?

**Method**

- Used `value_counts()` to review occupation representation.
- Used `groupby()` and `agg()` to calculate the number of records and average sleep duration and quality for each occupation.
- Compared occupation averages using horizontal bar charts.

**Solution & Findings**

- Nurse is the most represented occupation, with **73** records, followed by Doctor (**71**) and Engineer (**63**).
- Engineer has the highest average sleep duration (**7.99 hours**) and sleep-quality score (**8.41**) among the listed occupations.
- Sales Representative has the lowest average sleep duration (**5.90 hours**) and sleep-quality score (**4.00**), but this occupation has only **2** records.

**Observations & Insight**

- Average sleep duration and quality differ across occupation groups in this dataset.
- Small occupation groups, such as Manager (1 record), Scientist (4) and Sales Representative (2), should be interpreted cautiously.
- These descriptive comparisons do not show that occupation causes a particular sleep outcome.

**Visualisation**

![Occupation sleep profile](images/Q03_occupation_sleep_profile.png)

---

## Category 2: Sleep Duration, Quality & Stress (Q4–Q6)

### Q4. Sleep Duration Analysis

**Problem Statement**

What is the distribution of sleep duration, and how does average sleep duration vary across sleep-disorder categories?

**Method**

- Used `describe()` to review sleep-duration statistics.
- Used `groupby()` and `mean()` to calculate average sleep duration by category.
- Used a histogram and a bar chart to visualise the distribution and group averages.

**Solution & Findings**

| Sleep Disorder Category | Average Sleep Duration |
|---|---:|
| No recorded disorder | 7.36 hours |
| Sleep Apnea | 7.03 hours |
| Insomnia | 6.59 hours |

**Observations & Insight**

- The Insomnia group has the lowest average sleep duration at 6.59 hours.
- The No recorded disorder group has the highest average at 7.36 hours.
- The histogram shows the overall distribution, while the bar chart compares category averages.

**Visualisation**

![Sleep duration analysis](images/Q04_sleep_duration.png)

---

### Q5. Quality of Sleep Analysis

**Problem Statement**

How does sleep quality vary across sleep-disorder categories, age groups and occupations?

**Method**

- Used `groupby()` with `mean()` to calculate average sleep quality.
- Compared average scores across disorder categories, age bands and occupations.
- Displayed the comparisons using bar charts.

**Solution & Findings**

- By disorder: No recorded disorder (**7.63**), Sleep Apnea (**7.21**) and Insomnia (**6.53**).
- By age group: the 50–59 group has the highest average score (**8.17**) among the age bands.
- By occupation: Engineer has the highest average score (**8.41**). Sales Representative has the lowest (**4.00**) but has only two records.

**Observations & Insight**

- Average sleep quality differs across the three recorded disorder categories.
- The 50–59 age group has the highest average sleep-quality score in this dataset.
- Occupation averages should be considered alongside the number of records in each occupation.

**Visualisation**

![Sleep quality comparison](images/Q05_sleep_quality_comparison.png)

---

### Q6. Stress Level Analysis

**Problem Statement**

What is the distribution of stress levels, and how does average stress vary across sleep-disorder categories?

**Method**

- Used `value_counts()` to examine stress-score frequencies.
- Used `groupby()` and `mean()` to calculate average stress by sleep-disorder category.
- Used a count plot and a bar chart for visual comparison.

**Solution & Findings**

| Sleep Disorder Category | Average Stress Level |
|---|---:|
| Insomnia | 5.87 |
| Sleep Apnea | 5.67 |
| No recorded disorder | 5.11 |

**Observations & Insight**

- The Insomnia group has the highest average stress score (5.87).
- The No recorded disorder group has the lowest average (5.11).
- These are group-level descriptive averages and do not establish that stress causes a sleep disorder.

**Visualisation**

![Stress analysis](images/Q06_stress_analysis.png)

---

## Category 3: Lifestyle & BMI (Q7–Q8)

### Q7. Physical Activity Analysis

**Problem Statement**

How does physical activity vary across sleep-disorder categories? Is there an association between physical activity and sleep quality?

**Method**

- Used `groupby()` and `mean()` to calculate average physical activity by disorder category.
- Used `corr()` to calculate the correlation between physical activity and sleep quality.
- Used a bar chart and regression scatter plot.

**Solution & Findings**

| Sleep Disorder Category | Average Physical Activity |
|---|---:|
| Sleep Apnea | 74.79 |
| No recorded disorder | 57.95 |
| Insomnia | 46.82 |

The correlation between physical activity and sleep quality is approximately **0.193**, indicating a weak positive linear association.

**Observations & Insight**

- The Sleep Apnea group has the highest average physical activity measurement in this dataset.
- The Insomnia group has the lowest average.
- The weak positive correlation suggests that physical activity alone has a limited linear relationship with sleep quality in these records.

**Visualisation**

![Physical activity analysis](images/Q07_physical_activity.png)

---

### Q8. BMI Category Analysis

**Problem Statement**

What is the distribution of BMI categories, and how are sleep-disorder categories represented across BMI groups?

**Method**

- Used `value_counts()` to calculate BMI-category counts.
- Used `pd.crosstab()` to compare BMI categories with sleep-disorder categories.
- Displayed the results using bar charts.

**Solution & Findings**

- The Normal category has the largest overall representation, mainly because it includes **183** records labelled No recorded disorder.
- The Overweight category includes **64** Insomnia records and **65** Sleep Apnea records.
- The dataset also contains Normal Weight and Obese categories.

**Observations & Insight**

- The distribution of recorded sleep-disorder categories differs across BMI labels.
- Overweight contains many records in both the Insomnia and Sleep Apnea categories.
- These counts describe this dataset and should not be used to infer individual health outcomes.

**Visualisation**

![BMI analysis](images/Q08_bmi_analysis.png)

---

## Category 4: Health Measurements & Combined Analysis (Q9–Q15)

### Q9. Blood Pressure Analysis

**Problem Statement**

How do systolic and diastolic blood-pressure averages compare across the recorded sleep-disorder categories?

**Method**

- Used the cleaned numeric `Systolic` and `Diastolic` columns.
- Used `groupby()` and `agg()` to calculate average values by sleep-disorder category.
- Compared the averages using a grouped bar chart.

**Solution & Findings**

| Sleep Disorder Category | Average Systolic | Average Diastolic |
|---|---:|---:|
| No recorded disorder | 124.05 | 81.00 |
| Insomnia | 132.04 | 86.86 |
| Sleep Apnea | 137.77 | 92.72 |

**Observations & Insight**

- The Sleep Apnea group has the highest average systolic and diastolic values among the three categories.
- The No recorded disorder group has the lowest group averages.
- These are descriptive comparisons only and are not a medical assessment.

**Visualisation**

![Blood pressure analysis](images/Q09_blood_pressure.png)

---

### Q10. Daily Steps and Heart Rate Analysis

**Problem Statement**

What are the distributions of daily steps and heart rate, and how do their averages vary across sleep-disorder categories?

**Method**

- Used `describe()` to review daily steps and heart-rate distributions.
- Used `groupby()` and `agg()` to calculate category averages.
- Used histograms and bar charts to visualise distributions and comparisons.

**Solution & Findings**

| Sleep Disorder Category | Average Daily Steps | Average Heart Rate |
|---|---:|---:|
| No recorded disorder | 6,852.97 | 69.02 bpm |
| Insomnia | 5,901.30 | 70.47 bpm |
| Sleep Apnea | 7,619.23 | 73.09 bpm |

**Observations & Insight**

- The Sleep Apnea group has the highest average daily steps and heart rate in this dataset.
- The Insomnia group has the lowest average daily steps.
- The distributions and group averages provide different views of the data and should be considered together.

**Visualisation**

![Daily steps and heart rate analysis](images/Q10_steps_heart_rate.png)

---

### Q11. Relationship Between Stress and Sleep Quality

**Problem Statement**

Is there an association between stress level and quality of sleep? Examine the relationship using correlation and visualisation.

**Method**

- Used `corr()` to calculate Pearson correlation between Stress Level and Quality of Sleep.
- Used a regression scatter plot to visualise the direction of the relationship.

**Solution & Findings**

The correlation coefficient is approximately **-0.899**, showing a strong negative linear association in the dataset.

**Observations & Insight**

- Higher stress scores tend to appear alongside lower sleep-quality scores in these records.
- The downward trend in the scatter plot supports the negative correlation.
- Correlation does not prove that stress causes lower sleep quality or establish the direction of influence.

**Visualisation**

![Stress and sleep quality relationship](images/Q11_stress_sleep_quality.png)

---

### Q12. Physical Activity, Daily Steps and Sleep

**Problem Statement**

Do individuals in higher physical-activity and daily-step groups show different average sleep duration and quality compared with lower groups?

**Method**

- Divided physical activity into lower and higher groups using `pd.qcut()`.
- Divided daily steps into lower and higher groups using `pd.qcut()`.
- Compared average sleep duration and sleep quality across the groups.

**Solution & Findings**

| Grouping | Average Sleep Duration | Average Sleep Quality |
|---|---:|---:|
| Lower Activity | 6.93 hours | 7.14 |
| Higher Activity | 7.46 hours | 7.59 |
| Lower Steps | 7.11 hours | 7.36 |
| Higher Steps | 7.17 hours | 7.23 |

**Observations & Insight**

- The higher-activity group has higher average sleep duration and quality than the lower-activity group.
- The higher-steps group has slightly higher average sleep duration, while its average sleep-quality score is slightly lower.
- The comparisons are descriptive and do not establish that activity or step count causes a change in sleep.

**Visualisation**

![Activity, steps and sleep comparison](images/Q12_activity_steps_sleep.png)

---

### Q13. Combined Lifestyle and Health-Factor Patterns

**Problem Statement**

How do sleep duration, stress level, physical activity, daily steps and sleep quality vary together across the three recorded sleep-disorder categories?

**Method**

- Used `groupby()` and `agg()` to calculate multiple averages for each category.
- Compared the category profiles using a heatmap.
- Included BMI-category distribution in the wider combined review.

**Solution & Findings**

| Sleep Disorder Category | Sleep Duration (hrs) | Stress | Physical Activity | Daily Steps | Sleep Quality |
|---|---:|---:|---:|---:|---:|
| No recorded disorder | 7.36 | 5.11 | 57.95 | 6,852.97 | 7.63 |
| Insomnia | 6.59 | 5.87 | 46.82 | 5,901.30 | 6.53 |
| Sleep Apnea | 7.03 | 5.67 | 74.79 | 7,619.23 | 7.21 |

**Observations & Insight**

- The Insomnia group has the lowest average sleep duration, physical activity and daily steps, and the highest average stress.
- The Sleep Apnea group has the highest average physical activity and daily steps among the three categories.
- The heatmap helps compare several variables at once, but the variables have different units and scales.

**Visualisation**

![Combined lifestyle profile heatmap](images/Q13_combined_lifestyle_heatmap.png)

---

### Q14. Occupation and Sleep Patterns

**Problem Statement**

Which occupations have the highest and lowest average sleep duration and sleep quality, and how does average stress vary by occupation?

**Method**

- Grouped records by Occupation.
- Used `agg()` to calculate average sleep duration, sleep quality and stress.
- Used horizontal bar charts to compare the occupation-level averages.

**Solution & Findings**

- Engineer has the highest average sleep duration (**7.99 hours**) and sleep quality (**8.41**).
- Sales Representative has the lowest average sleep duration (**5.90 hours**) and sleep quality (**4.00**), based on only two records.
- Sales Representative has the highest average stress (**8.00**), also based on two records.
- Engineer has an average stress score of **3.89**.

**Observations & Insight**

- The occupation-level averages show variation in sleep and stress measures.
- Occupations with very few records can have unstable averages.
- These results should not be generalised to all people working in the same occupations.

**Visualisation**

![Occupation and sleep patterns](images/Q14_occupation_patterns.png)

---

### Q15. Blood Pressure, Heart Rate and Sleep-Disorder Categories

**Problem Statement**

How do systolic blood pressure, diastolic blood pressure and heart-rate distributions compare across the recorded sleep-disorder categories?

**Method**

- Grouped records by Sleep Disorder.
- Calculated average and median values for systolic pressure, diastolic pressure and heart rate.
- Used box plots to compare distributions and spread across categories.

**Solution & Findings**

| Sleep Disorder Category | Average Systolic | Average Diastolic | Average Heart Rate |
|---|---:|---:|---:|
| No recorded disorder | 124.05 | 81.00 | 69.02 bpm |
| Insomnia | 132.04 | 86.86 | 70.47 bpm |
| Sleep Apnea | 137.77 | 92.72 | 73.09 bpm |

**Observations & Insight**

- Sleep Apnea has the highest group averages for all three displayed measurements.
- No recorded disorder has the lowest group averages in this dataset.
- Box plots show the spread and potential outliers, not just the group averages.
- The comparisons are descriptive and must not be used for medical diagnosis.

**Visualisation**

![Blood pressure and heart-rate box plots](images/Q15_vital_measurements_boxplots.png)

---

## 📌 Executive Summary & Key Findings

| Area | Main Finding |
|---|---|
| Sleep disorder distribution | No recorded disorder is the largest category (219 records; 58.6%). |
| Age | The 30–39 age group has the highest representation (142 records). |
| Occupation | Engineer has the highest average sleep duration and sleep-quality score in this dataset. |
| Sleep duration | Insomnia has the lowest category average (6.59 hours). |
| Sleep quality | No recorded disorder has the highest category average (7.63). |
| Stress | Insomnia has the highest category average (5.87). |
| Physical activity | Activity and sleep quality have a weak positive correlation (r ≈ 0.193). |
| Stress and sleep quality | A strong negative correlation is observed (r ≈ -0.899). |
| Daily steps | Sleep Apnea has the highest average daily steps (7,619.23). |
| Health measurements | Sleep Apnea has the highest group averages for systolic pressure, diastolic pressure and heart rate. |

---

## ⚠️ Limitations

- The dataset contains 374 records and may not represent a wider population.
- `No recorded disorder` is a data label and does not confirm medical status.
- Some occupation groups contain very few records, which limits the reliability of their averages.
- The analysis is observational; correlation and group differences do not establish causation.
- IQR-flagged values are potential outliers and require context before any decision to remove them.
- The dataset does not include every possible factor that may influence sleep.

---

## 🚀 Future Scope

- Analyse a larger and more diverse dataset.
- Include additional lifestyle and environmental variables where reliable data is available.
- Apply statistical tests to examine whether observed group differences are meaningful.
- Build an interactive dashboard using Power BI.
- Explore machine-learning methods only with appropriate data quality checks, validation and clearly defined objectives.

---

## 💻 How to Run Locally

### 1. Clone the Repository

```bash
git clone https://github.com/aadityagupta0907/Sleep-Health-Analysis.git
```

### 2. Open the Project Folder

```bash
cd Sleep-Health-Analysis
```

### 3. Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

### 5. Run the Analysis

Open `Sleep_Health_Analysis_Complete.ipynb` and run the notebook cells.

Keep `Sleep_Health_Cleaned.csv` in the same folder as the notebook so the dataset can be loaded successfully.

---

## 🛡️ Responsible Use

This project is intended for educational and analytical purposes only. The findings describe patterns in the available dataset and should not be interpreted as medical advice, diagnosis or proof of causation.

---

## 🙌 Acknowledgement

This project demonstrates the use of Python, Pandas, NumPy, Matplotlib and Seaborn for data cleaning, exploratory analysis, statistical summaries and visualisation.

**Thank you for exploring my Sleep Health & Lifestyle Analysis project!** 🌙
