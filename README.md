# Student Performance Analysis (EDA & Statistical Tests)

## Overview

This project analyses the test scores of 486 students in Mathematics and Language (both scored 0–100) to see how they relate to:

- Gender - Do male and female students perform differently?
- Parental Level of Education - Does parents' education (high school, associate's, bachelor's, master's) affect scores?

The dataset retrieved from TU Dortmund.

### 1. Descriptive Analysis
- Calculated mean, standard deviation, and other summary statistics for scores grouped by gender and by parental education
- Created boxplots to visualise score distributions across groups
- Found a strong positive correlation (r = 0.82) between Math and Language scores

### 2. Statistical Tests

Gender differences:
- Used an independent t-test to compare male and female scores in each subject
- Checked normality (Shapiro-Wilk test) and equal variance (Levene's test) first — assumptions were satisfied

Parental education differences:
- Used one-way ANOVA to test if scores differ across the four education levels
- Tukey Honestly Significant Difference test to identify which specific groups differ from each other
0 = high school 
1 = associate's degree 
2 = bachelor's degree 
3 = master's degree 
 from edu_order = ['high school', "associate's degree", "bachelor's degree", "master's degree"]
<img width="496" height="575" alt="image" src="https://github.com/user-attachments/assets/08774990-7654-4d25-9416-10b9b0cf24b2" />


### Gender
- Math: Males scored significantly higher (mean = 68.95 vs 63.86, p < 0.001)
- Language: Females scored significantly higher (mean = 73.00 vs 64.93, p < 0.001)

### Parental Education
- Students whose parents had only a high school education scored lower than all three higher-education groups in both subjects
- The three higher-education groups (associate's, bachelor's, master's) generally did not differ significantly from each other
- The only exception was in Language, where the associate's group scored lower than the master's group



Tools Used

- Python (pandas, NumPy, SciPy, statsmodels)
- Jupyter Notebook
- Matplotlib & Seaborn for plots
