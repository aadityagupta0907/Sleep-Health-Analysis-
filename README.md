# 🌙 Sleep Health & Lifestyle Analysis

**Python | Pandas | NumPy | Matplotlib | Seaborn**

An Exploratory Data Analysis (EDA) project exploring the relationship between sleep patterns, lifestyle habits, stress levels and health measurements. This project uses Python to clean, analyse and visualize data across different sleep-disorder categories.

---

## 📋 Table of Contents

1. Project Overview
2. Key Highlights
3. Dataset Overview
4. Data Cleaning & Preprocessing
5. Repository Structure
6. 12 Analytical Questions & Solutions
7. Key Findings & Insights
8. Limitations
9. Responsible Use
10. How to Run Locally

---

## 🎯 Project Overview

Sleep is an important part of daily life and can be associated with several lifestyle and health-related factors.

This project explores the **Sleep Health and Lifestyle dataset** using Python and its data analysis libraries.

The main objective is to understand how sleep duration, sleep quality, stress, physical activity, BMI category, blood pressure, daily steps and heart rate vary across the recorded sleep-disorder categories.

The analysis follows a structured process:

**Understand → Clean → Analyse → Visualise → Interpret → Conclude**

The project was completed as part of my Python learning and practical presentation at Imarticus Learning.

### Key Highlights

- Analysed 374 individual records across 13 original columns.
- Prepared a cleaned dataset containing 374 rows and 15 columns.
- Handled 219 blank entries in the Sleep Disorder column using a documented assumption.
- Identified and reviewed duplicate records and potential outliers.
- Separated Blood Pressure into Systolic and Diastolic columns.
- Explored 12 analytical questions using Python.
- Used statistical summaries, correlation analysis and visualizations to understand data patterns.

---

## 🗂️ Dataset Overview

The dataset contains information about 374 individuals and their sleep, lifestyle and health-related measurements.

### Dataset Dimensions

| Attribute | Details |
|---|---|
| Total Records | 374 |
| Original Columns | 13 |
| Final Columns | 15 |
| Unit of Analysis | Individual |
| Main Focus | Sleep Health & Lifestyle |

### Dataset Features

| Category | Columns |
|---|---|
| Demographics | Person ID, Gender, Age, Occupation |
| Sleep | Sleep Duration, Quality of Sleep |
| Lifestyle | Physical Activity Level, Stress Level, Daily Steps |
| Health Measurements | BMI Category, Blood Pressure, Heart Rate |
| Sleep Classification | Sleep Disorder |

### Sleep Disorder Categories

- No recorded disorder
- Insomnia
- Sleep Apnea

---

## 🧹 Data Cleaning & Preprocessing

Before starting the analysis, the dataset was checked and prepared to improve consistency.

The following steps were performed:

1. **Data Loading:** Imported the dataset using Pandas.
2. **Data Understanding:** Checked dataset shape, column names, data types and statistical summaries.
3. **Missing Values:** Identified missing values in the dataset.
4. **Sleep Disorder Treatment:** Replaced 219 blank values with "No recorded disorder" as a documented analysis assumption.
5. **Duplicate Check:** Checked duplicate records and removed them only if present.
6. **Data Type Checking:** Reviewed the data types of the columns.
7. **Blood Pressure Splitting:** Separated the combined Blood Pressure column into Systolic and Diastolic numerical columns.
8. **Category Checking:** Reviewed categorical values for consistency.
9. **Outlier Detection:** Applied the Interquartile Range (IQR) method to numerical columns.
10. **Final Dataset:** Saved the prepared dataset as `Sleep_Health_Cleaned.csv`.

### Outlier Analysis

The IQR method flagged 15 potential outliers in the Heart Rate column.

These values were retained because an outlier flag alone does not prove that a record is incorrect.

**Final Dataset Shape: 374 Rows × 15 Columns**

---

## 📁 Repository Structure

```text
Sleep-Health-Analysis/
│
├── Sleep_Health_final.ipynb
│   └── Complete Python notebook with data cleaning,
│       analysis, visualizations and observations.
│
├── README.md
│   └── Project documentation.
│
└── Sleep_disorder_data.csv
    └── Original dataset required to run the notebook.
```

*The original CSV needs to be available in the notebook's working directory. The cleaned CSV and graph folder are generated during execution.*

---

## 🔍 12 Analytical Questions & Solutions

The project is divided into 12 analytical questions covering different aspects of sleep health and lifestyle.

### Category 1: Sleep Disorder & Demographic Analysis (Q1–Q3)

**Question 1: Sleep Disorder Distribution**

What is the distribution of No Recorded Disorder, Insomnia and Sleep Apnea?

- Calculated category counts and percentages.
- Visualized the distribution using a pie chart.
- No recorded disorder represents 58.6% of the dataset.

**Question 2: Age Group Analysis**

How are individuals distributed across age groups, and how does sleep disorder vary across them?

- Grouped individuals by age.
- Compared sleep-disorder categories across different age groups.
- The 30–39 age group is the largest group, with 142 individuals.

**Question 3: Occupation Analysis**

Which occupations are most represented, and how do average sleep duration and quality vary by occupation?

- Compared occupation counts.
- Calculated average sleep duration and sleep quality by occupation.
- Engineers reported the highest average sleep duration of 7.99 hours and average sleep quality of 8.41.

### Category 2: Sleep Duration, Quality & Stress Analysis (Q4–Q6)

**Question 4: Sleep Duration Analysis**

What is the distribution of sleep duration, and how does it vary across sleep-disorder categories?

- Analysed sleep-duration distribution.
- Compared average sleep duration across disorder categories.
- Insomnia has the lowest average sleep duration at 6.59 hours.

**Question 5: Quality of Sleep Analysis**

How does sleep quality vary across sleep-disorder categories, age groups and occupations?

- Compared sleep-quality scores across different groups.
- Used grouped summaries and visualizations.
- Engineers reported the highest average sleep-quality score of 8.41.

**Question 6: Stress Level Analysis**

What is the distribution of stress levels, and how does average stress vary across sleep-disorder categories?

- Analysed stress-level distribution.
- Compared average stress across disorder categories.
- Insomnia has the highest average stress level at 5.87.

### Category 3: Physical Activity & BMI Analysis (Q7–Q8)

**Question 7: Physical Activity Analysis**

How does physical activity vary across sleep-disorder categories? Is there a relationship between physical activity and sleep quality?

- Compared average physical activity levels.
- Used correlation analysis and a regression plot.
- Physical activity and sleep quality show a weak positive correlation of 0.193.

**Question 8: BMI Category Analysis**

What is the distribution of BMI categories, and how do sleep disorders vary across BMI groups?

- Analysed BMI category distribution.
- Compared sleep-disorder categories across BMI groups.
- The Normal BMI group has 183 individuals in the No Recorded Disorder category.
- The Overweight group has 129 individuals across Insomnia and Sleep Apnea combined.

### Category 4: Blood Pressure, Daily Steps & Heart Rate (Q9–Q10)

**Question 9: Blood Pressure Analysis**

Analyse systolic and diastolic blood pressure and compare them across sleep-disorder categories.

- Split Blood Pressure into two numerical columns.
- Calculated average systolic and diastolic readings.
- Compared the group averages using visualizations.

**Question 10: Daily Steps and Heart Rate Analysis**

What are the distributions of daily steps and heart rate, and how do their averages vary across sleep-disorder categories?

- Analysed daily steps and heart-rate distributions.
- Compared average daily steps and heart rate.
- Sleep Apnea has the highest average daily steps at 7,619.
- Sleep Apnea also has the highest average heart rate at 73.09 bpm.

### Category 5: Relationship & Lifestyle Comparison (Q11–Q12)

**Question 11: Relationship Between Stress and Sleep Quality**

Is there an association between stress level and quality of sleep?

- Calculated Pearson correlation.
- Compared average sleep quality across stress levels.
- Used a regression plot to visualize the relationship.
- Found a strong negative correlation of -0.899.

**Question 12: Physical Activity, Daily Steps and Sleep**

Do individuals with higher physical activity and daily steps show different sleep duration and quality compared with those with lower activity?

- Divided physical activity and daily steps into lower and higher groups.
- Compared average sleep duration and quality.
- The higher-activity group reported approximately 0.53 more hours of sleep.
- Sleep duration was nearly the same across the lower-step and higher-step groups.

---

## 🔑 Key Findings & Insights

The analysis produced several interesting observations:

| Area | Key Finding |
|---|---|
| Sleep Disorder | 58.6% have no recorded disorder |
| Age | 30–39 is the largest age group |
| Occupation | Engineers report the highest average sleep duration |
| Sleep Duration | Insomnia group averages 6.59 hours |
| Sleep Quality | Engineers report an average score of 8.41 |
| Stress | Insomnia group has the highest average stress |
| Physical Activity | Weak positive correlation with sleep quality (0.193) |
| BMI | 183 individuals in the Normal BMI group have no recorded disorder |
| Daily Steps | Sleep Apnea group averages 7,619 steps |
| Heart Rate | Sleep Apnea group averages 73.09 bpm |
| Stress & Sleep | Strong negative correlation of -0.899 |
| Activity & Sleep | Higher-activity group averages 0.53 more hours of sleep |

### Important Observation

Stress level and sleep quality have a strong negative association in this dataset.

The correlation value of -0.899 indicates that higher stress levels are associated with lower reported sleep quality.

However, correlation does not establish cause and effect.

---

## 🚧 Limitations

- The analysis is based on a dataset of 374 individuals.
- The dataset represents a limited sample and may not represent the wider population.
- Replacing blank Sleep Disorder values with "No recorded disorder" is an assumption, not medical confirmation.
- Some occupation and BMI groups contain very few records.
- Observational patterns do not establish causal relationships.
- The dataset does not provide enough information to explain every factor affecting sleep.

---

## ⚕️ Responsible Use

This project is created for educational and data-analysis purposes only.

The findings represent patterns and associations within the dataset. They should not be used to diagnose sleep disorders or provide medical advice.

---

## 🚀 How to Run Locally

### 1. Clone the Repository

```bash
git clone https://github.com/aadityagupta0907/Sleep-Health-Analysis.git
```

### 2. Navigate to the Project Folder

```bash
cd Sleep-Health-Analysis
```

### 3. Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

### 4. Keep the Dataset in the Project Folder

Make sure `Sleep_disorder_data.csv` is available in the same working directory as the notebook.

### 5. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open `Sleep_Health_final.ipynb` and run the cells.

---

## 🛠️ Tools & Technologies

- **Python:** Main programming language.
- **Pandas:** Data cleaning, manipulation and analysis.
- **NumPy:** Numerical operations.
- **Matplotlib:** Data visualization.
- **Seaborn:** Statistical visualizations.
- **Jupyter Notebook:** Interactive analysis and documentation.

---

**Project Type:** Exploratory Data Analysis (EDA)  
**Learning Platform:** Imarticus Learning  
**Focus:** Python, Data Analysis and Data Visualization
