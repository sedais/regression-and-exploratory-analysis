# Austrian Microcensus (2012) – Project Documentation

Project documentation and reports based on the Austrian microcensus (2012).

---

## Table of Contents
1. [Introduction](#introduction)  
2. [Data Description](#data-description)  
3. [Methodology](#methodology)  
   - [Regression Analysis](#regression-analysis)  
   - [Cluster Analysis](#cluster-analysis)  
4. [Results & Insights](#results-insights)  
5. [Limitations](#limitations)  
6. [Conclusion](#conclusion)  

---

## 1. Introduction
This project explores employment-related characteristics using Austrian microcensus data (2012). Two complementary approaches were applied:

- **Regression Analysis** – identify factors influencing the likelihood of work interruptions longer than three months.  
- **Cluster Analysis** – uncover patterns in employment characteristics by grouping individuals with similar profiles.  

The aim is to provide insights into workforce dynamics, focusing on work hours, career duration, education, and interruptions.

---

## 2. Data Description
- **Dataset**: Austrian microcensus 2012  
- **Size**: 9,287 respondents, 216 variables  
- **Final Sample**: ~292 respondents after cleaning and filtering  
- **Data Collection Methods**: Telephone interviews, face-to-face surveys, self-administered questionnaires  

### Variables Used
**Metric**
- Desired Work Hours  
- Current Work Duration (months)  
- Years Since Graduation  
- Weekly Work Hours  

**Categorical**
- Gender (male/female)  
- Age Group (15–29, 30–44, 45–59, 60–74)  
- Work Interruption > 3 Months (yes/no)  

---

## 3. Methodology

### 3.1 Regression Analysis
**Objective**: Predict probability of work interruptions (> 3 months).  
**Model**: Logistic regression (with stepwise selection).  

**Key Findings**
- **Desired Work Hours** – fewer desired hours increased likelihood of interruptions.  
- **Current Work Duration** – longer tenure correlated with higher probability of interruptions.  
- **Age & Gender** – not statistically significant in final models.  

📄 [Download Regression Report (PDF)](reports/regression_report.pdf)

---

### 3.2 Cluster Analysis
**Objective**: Identify workforce patterns using hierarchical clustering (Ward’s method, Gower distance).  
**Optimal Clusters**: 4 groups selected.  

**Cluster Profiles**
- **Experienced Full-Timers** – standard hours, long work histories.  
- **Reduced-Hours Workers** – fewer hours, shorter current job tenure.  
- **Early-Career Workers** – standard hours, short experience.  
- **Stable Long-Timers** – standard hours, very long careers and tenure.  

📄 [Download Cluster Analysis Report (PDF)](reports/exploratory_report.pdf)

---

## 4. Results & Insights
- Work interruptions longer than three months were rare (~1%), making them difficult to model with high accuracy.  
- Desired work hours and job tenure emerged as the most consistent predictors of interruptions.  
- Cluster analysis revealed meaningful employment archetypes that highlight diversity in the workforce.  

---

## 5. Limitations
- Small number of interruption cases (only 3 out of 292) limited statistical power.  
- Self-reported data may include reporting bias.  
- Results are descriptive and exploratory, not generalizable to the entire Austrian workforce.  

---

## 6. Conclusion
By combining regression and clustering, the project provided both predictive insights (factors linked to work interruptions) and descriptive insights (patterns of workforce characteristics). These results can inform policymakers and organizations about employment stability, working hour preferences, and long-term workforce planning.

