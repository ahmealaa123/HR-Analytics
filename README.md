# Human Resources Data Analytics and Predictive Modeling

**DEPI Graduation Project 2026**  
**Team 4 — HR — YA69**

An end-to-end Human Resources analytics project that transforms HR datasets into workforce insights, attrition analysis, employee-experience metrics, and an initial machine-learning model. Results are communicated through interactive Power BI dashboards.

**Project Files Google Drive:** https://drive.google.com/drive/folders/1fo996VNcCS7mq2tnJ1RLv8GcnuY1TgT0?usp=sharing
---

## 1. Project Name

**Human Resources Data Analytics and Predictive Modeling**

## 2. Project Idea

The project analyzes Human Resources data to understand workforce composition, employee demographics, compensation, performance, satisfaction, training, and employee attrition.

The team follows an end-to-end analytics workflow: relational data modeling, data preparation and validation, exploratory data analysis (EDA), predictive modeling, and business intelligence reporting. The goal is to turn HR records into clear, evidence-based insights that help HR stakeholders understand workforce patterns and investigate areas that may require attention.

### Business Problem

HR stakeholders need a consistent view of workforce composition, employee exits, satisfaction, performance, and development. Without organized data and clear metrics, it is difficult to compare departments, identify patterns associated with attrition, or communicate workforce insights consistently.

### Project Objectives

- Build and document a structured relational HR database.
- Inspect, clean, preprocess, and validate the available datasets.
- Analyze employee demographics, departments, job roles, salary, and tenure.
- Explore attrition and retention patterns.
- Examine employee satisfaction, performance ratings, and training information.
- Build and evaluate an initial employee-attrition classification model.
- Present key findings through interactive Power BI dashboards.
- Communicate responsible, data-informed recommendations and project limitations.

### Main Analytical Themes

1. **Workforce Overview:** employee distribution by department, job role, age group, salary, and tenure.
2. **Attrition & Retention:** employee exits, attrition rates, department comparisons, overtime patterns, and geographic analysis where available.
3. **Employee Experience & Performance:** job satisfaction, work-environment satisfaction, manager ratings, self ratings, and training participation.

---

## 3. Dataset Overview

The project uses five related CSV datasets: one main employee dataset, one performance-review dataset, and three supporting lookup datasets.

| Dataset | Rows | Columns | Purpose |
|---|---:|---:|---|
| `Employee` | 1,470 | 23 | Employee-level attributes, including the existing Attrition label |
| `PerformanceRating` | 6,709 | 11 | Performance-review records associated with employees |
| `EducationLevel` | 5 | 2 | Reference values for education levels |
| `RatingLevel` | 5 | 2 | Reference values for rating levels |
| `SatisfiedLevel` | 5 | 2 | Reference values for satisfaction levels |

### Why are the row counts different?

The tables represent different kinds of information, so they are not expected to have equal row counts.

- The employee table contains one employee-level record for each of the 1,470 employees.
- The performance table contains 6,709 review records. An employee can have more than one performance-review record, so an employee identifier can appear multiple times.
- The three supporting tables are lookup/reference tables. Each contains five reference records that describe coded levels or categories used by the main data.
- The supporting tables do not represent additional employees. They help interpret coded values and support clearer analysis when correctly related to the relevant data fields.

### Data Relationships

The employee and performance datasets are connected through the employee identifier (`EmployeeID`). Conceptually, this is a one-to-many relationship: one employee can be associated with multiple performance-review records.

The education, rating, and satisfaction lookup tables provide reference descriptions for the relevant coded values. Their exact relationship fields and cardinality should be read from the implemented database/Power BI model rather than inferred from row counts.

**Important modeling note:** review-level measures and employee-level measures must remain distinct. Repeated performance reviews should not be summed as if each review were a different employee. Use a documented aggregation rule such as an average, distribution, or latest valid review, depending on the analytical question.

### Dataset Date / Period

The supplied project materials identify the datasets and their record counts, but do not establish a reliable date range for all five source files. Therefore, this README does not assume a start or end date. Add the dataset period only after confirming it from the original source files or metadata.

---

## 4. Team Members

**Team 4 — HR — YA69**

| No. | Team Member |
|---:|---|
| 1 | Ahmed Alaa |
| 2 | Fady Waheed |
| 3 | Youssef Hamdy |
| 4 | Mohamed Awad |
| 5 | Abdulrahman Hossam |

---

## 5. Work Plan

The project is organized into four weeks, moving from data preparation to analysis, modeling, and final communication.

### Week 1 — Data Modeling, Cleaning, and Preprocessing

**Objective:** Prepare reliable, structured, analysis-ready HR data.

**Main activities:**
- Understand the datasets, fields, and business context.
- Inspect data types, missing values, duplicate records, and data quality.
- Design the relational database using PostgreSQL.
- Define primary keys, foreign keys, and table relationships.
- Import the five CSV datasets and validate imported records.
- Clean and preprocess data using Python and pandas.
- Document the data model and data quality checks.

**Deliverables:**
- PostgreSQL database and SQL scripts.
- Entity Relationship Diagram (ERD).
- Cleaned datasets.
- Data quality report and cleaning log.
- Data preprocessing notebook.

### Week 2 — Exploratory Data Analysis (EDA)

**Objective:** Discover workforce patterns and answer HR business questions.

**Main activities:**
- Analyze employee demographics and workforce distribution.
- Explore departments, job roles, salary, and years of service.
- Examine performance ratings and satisfaction indicators.
- Investigate attrition patterns across relevant employee groups.
- Use SQL and Python to answer analytical questions.
- Create visualizations and document findings.

**Deliverables:**
- SQL analysis queries.
- EDA notebook.
- Charts, findings, and analytical summaries.

### Week 3 — Predictive Modeling and Evaluation

**Objective:** Build and evaluate an initial model for employee attrition classification.

**Main activities:**
- Use the existing `Attrition` field as the target variable.
- Prepare features and the modeling dataset.
- Split the data into training and testing sets.
- Build a preprocessing and Logistic Regression pipeline.
- Evaluate the model using accuracy and class-level metrics.
- Interpret results and document model limitations.

**Current model implementation and reported results:**
- Model: `StandardScaler` + `LogisticRegression(max_iter=1000)`.
- Test accuracy: **84.35%**.
- Minority-class recall: approximately **0.23**, based on **27** minority-class test cases.

The model is an initial baseline. Accuracy alone is not sufficient because the target classes are imbalanced. The low minority-class recall means the model misses a substantial proportion of minority-class cases. Confirm the class-label mapping from the notebook before describing class `1` as Attrition = Yes.

**Deliverables:**
- Predictive modeling notebook.
- Trained and evaluated baseline model.
- Evaluation metrics and visualizations.
- Model interpretation and limitations.

### Week 4 — Power BI Dashboard and Final Presentation

**Objective:** Communicate the analysis through interactive dashboards and a clear final presentation.

**Main activities:**
- Select and validate HR KPIs.
- Prepare analysis-ready data for reporting.
- Build three Power BI dashboard pages.
- Validate calculations, chart aggregations, and filters.
- Summarize main findings and recommendations.
- Prepare the final report and presentation.

**Dashboard pages:**
1. **Workforce Overview** — workforce structure and demographics.
2. **Attrition & Retention** — employee exits and attrition insights.
3. **Employee Experience & Performance** — satisfaction, ratings, and training indicators.

**Deliverables:**
- Power BI dashboard.
- Final project report.
- Final presentation.
- Project documentation and organized GitHub repository.

---

## 6. Roles & Responsibilities

The following table provides a proposed functional division for the five-person team. Update it if the team has an officially agreed allocation that differs from this proposal.

| Team Member | Proposed Role | Main Responsibilities |
|---|---|---|
| Ahmed Alaa | Data Analytics & Machine Learning | Analytical workflow, EDA support, feature preparation, model development/evaluation, and technical documentation |
| Fady Waheed | Data Engineering & Database | PostgreSQL database, table design, SQL scripts, keys, relationships, and data integrity checks |
| Youssef Hamdy | Data Cleaning & Preprocessing | Dataset profiling, missing-value and duplicate checks, preprocessing, and data quality documentation |
| Mohamed Awad | Business Intelligence & Visualization | Power BI dashboard development, visual design, KPI presentation, and dashboard validation |
| Abdulrahman Hossam | Analysis, Documentation & Presentation | Business-question documentation, findings, report preparation, presentation support, and repository organization |

### Shared Responsibilities

All team members contribute to:
- Understanding the project objectives and data.
- Reviewing and validating analytical results.
- Maintaining clear documentation.
- Coordinating integration of project deliverables.
- Using version control and maintaining the GitHub repository.
- Handling employee-related data responsibly and protecting privacy.

---

## 7. Key Performance Indicators (KPIs)

The project uses workforce, attrition, and employee-experience indicators. KPI definitions should remain consistent across the analysis and dashboard.

| KPI | Definition | Business Purpose |
|---|---|---|
| Total Employees | Count of unique employee IDs | Understand workforce size |
| Employees Left | Count of employees whose Attrition status is `Yes` | Quantify employee exits |
| Active Employees | Count of employees whose Attrition status is `No` | Understand the remaining workforce |
| Attrition Rate | Employees who left ÷ total eligible employees × 100 | Measure the share of employees who left |
| Department Headcount | Number of employees in each department | Compare workforce distribution |
| Average Salary | Mean salary, subject to confirming currency and pay period | Understand compensation patterns |
| Average Age | Mean employee age | Describe workforce demographics |
| Average Tenure | Mean years at the company | Understand employee experience and retention |
| Average Job Satisfaction | Mean job satisfaction score | Understand reported job satisfaction |
| Average Environment Satisfaction | Mean environment satisfaction score | Examine perceptions of the work environment |
| Average Manager Rating | Mean of the selected manager-rating measure | Summarize manager assessments |
| Average Self Rating | Mean of the selected self-rating measure | Summarize employee self-assessments |
| Training Participation | Training participation measured using a clearly defined employee-level denominator | Understand training engagement |

### Confirmed Headline Results

The following figures are visible in the project's final presentation and dashboard screenshots:

| Metric | Reported Result |
|---|---:|
| Total employees | 1,470 |
| Employees who left | 237 |
| Active employees | 1,233 |
| Overall attrition rate | 16.12% |
| Technology department headcount | 961 |
| Average tenure | 4.56 |
| Average job satisfaction | 3.43 |
| Average environment satisfaction | 3.87 |
| Average manager rating | 3.47 |
| Average self rating | 3.98 |
| Average training opportunities taken | 1.02 |

**Department attrition rates reported in the presentation:**
- Sales: **20.63%**
- Human Resources: **19.05%**
- Technology: **13.84%**

**Overtime-related attrition rates reported in the presentation:**
- Overtime = Yes: **30.53%**
- Overtime = No: **10.44%**

These are descriptive results from the analyzed dataset. They show associations and differences in the available records; they do not prove that a particular factor caused an employee to leave.

### KPI Calculation Notes

- Overall attrition rate: `237 / 1470 × 100 = 16.12%`.
- Department attrition rates should use employees in each department as the denominator, not the total workforce.
- Satisfaction and rating scores must be interpreted according to the source dataset's scale and metadata.
- Performance data contains repeated reviews. Use a documented aggregation rule; do not sum rating values as though they were employee counts.
- Training participation should use an explicit denominator and distinguish employee-level from review-level records.
- Confirm salary currency and pay period before presenting salary values as business conclusions.
- KPIs describe the available dataset and do not establish causation.
- Descriptive KPIs and predictive-model metrics answer different questions and should not be conflated.

---

## 8. Instructor

- **Instructor:** Mohmoud Emad
- **Program:** DEPI — Digital Egypt Pioneers Initiative
- **Project Type:** Graduation Project
- **Cohort / Group:** HR — YA69
- **Team:** Team 4

---

## 9. Project Files

The repository should contain project assets in a clear and reproducible structure. The tree below is a documentation target; retain only folders and files that actually exist in the GitHub repository.

```text
DEPI_HR_Analysis/
│
├── data/
│   ├── raw/
│   │   ├── Employee.csv
│   │   ├── PerformanceRating.csv
│   │   ├── EducationLevel.csv
│   │   ├── RatingLevel.csv
│   │   └── SatisfiedLevel.csv
│   │
│   ├── processed/
│   │   ├── Employee_Cleaned.csv
│   │   ├── PerformanceRating_Cleaned.csv
│   │   ├── EducationLevel_Cleaned.csv
│   │   ├── RatingLevel_Cleaned.csv
│   │   └── SatisfiedLevel_Cleaned.csv
│   │
│   └── reports/
│       ├── Data_Quality_Report.csv
│       └── Cleaning_Log.csv
│
├── notebooks/
│   ├── 01_Data_Model_Cleaning_Preprocessing.ipynb
│   ├── 02_Exploratory_Data_Analysis.ipynb
│   └── 03_Predictive_Modeling.ipynb
│
├── sql/
│   ├── 01_Create_Tables.sql
│   └── 02_Data_Quality_Checks.sql
│
├── docs/
│   ├── Data_Dictionary.xlsx
│   └── Data_Model_Documentation.md
│
├── visualizations/
│   └── HR_Data_Model_ERD.png
│
├── dashboard/
│   └── HR_Analytics_Dashboard.pbix
│
├── reports/
│   └── Final_Project_Report.pdf
│
├── presentation/
│   └── Final_Presentation.pptx
│
├── TEAM.txt
└── README.md
```

### File and Folder Descriptions

- **`data/raw/`** — Original source CSV datasets. Keep these unchanged.
- **`data/processed/`** — Cleaned datasets prepared for analysis.
- **`data/reports/`** — Data quality results and documented cleaning actions.
- **`notebooks/`** — Jupyter notebooks for preprocessing, EDA, and predictive modeling.
- **`sql/`** — SQL scripts for database creation and data validation.
- **`docs/`** — Data dictionary and data model documentation.
- **`visualizations/`** — ERD and other project visuals.
- **`dashboard/`** — Power BI dashboard file.
- **`reports/`** — Final written report.
- **`presentation/`** — Final presentation slides.
- **`TEAM.txt`** — Team member details and role assignments.

**Repository note:** File names in the tree are illustrative. If the actual repository uses different folder names, notebook names, or dashboard filenames, update this section to match the committed files. Do not commit private employee data or sensitive records unless sharing is explicitly authorized.

---

## 10. Tools and Technologies

| Category | Tools |
|---|---|
| Database Management | PostgreSQL, pgAdmin 4 |
| Programming | Python |
| Data Cleaning and Analysis | pandas, NumPy |
| Data Visualization | Matplotlib |
| Machine Learning | scikit-learn |
| Business Intelligence | Microsoft Power BI |
| Development Environment | Jupyter Notebook |
| Version Control | Git, GitHub |
| Documentation | Markdown, Excel, PowerPoint |

---

## 11. Expected Outcomes

The project aims to deliver:

1. A structured and validated relational HR database.
2. Documented data cleaning and preprocessing workflows.
3. Exploratory analysis of workforce, attrition, satisfaction, and performance.
4. An evaluated baseline model for attrition classification, with limitations clearly reported.
5. Three interactive Power BI dashboard pages.
6. A final report containing findings, limitations, and data-informed recommendations.
7. A well-organized GitHub repository containing reproducible project files.

---

## 12. Project Status

Update this checklist to reflect the files and work actually committed to the repository.

- [x] Create PostgreSQL database and five relational tables.
- [x] Import the five CSV datasets.
- [x] Verify imported row counts.
- [x] Verify eight foreign-key constraints.
- [x] Generate the initial ERD in pgAdmin.
- [x] Complete workforce and attrition analysis used in the final presentation.
- [x] Build and evaluate an initial Logistic Regression attrition model.
- [x] Prepare three Power BI dashboard pages for the final presentation.
- [x] Confirm all final notebooks, SQL scripts, cleaned datasets, and documentation are committed to GitHub.
- [x] Finalize the data quality report and cleaning log in the repository.
- [x] Review metric definitions, salary units, review aggregation, and training denominators.
- [x] Improve minority-class recall and evaluate model fairness before any operational use.
- [x] Finalize and commit the written report and presentation.

---

## 13. Limitations and Responsible Interpretation

- The datasets represent the available records and may not include every factor that influences employee decisions.
- Observed relationships are not proof of causation.
- The performance dataset contains repeated reviews, so review-level and employee-level analyses require different aggregation rules.
- The initial classification model reports 84.35% test accuracy but approximately 0.23 recall for the minority class. This is a significant limitation; the model should not be used as a standalone decision-making tool.
- The target-class encoding must be checked before interpreting a numeric class label as `Attrition = Yes` or `No`.
- Salary currency and pay period should be confirmed before drawing compensation conclusions.
- Employee-level information should be handled with appropriate privacy and access controls.

---

## 14. Conclusion

The **Human Resources Data Analytics and Predictive Modeling** project demonstrates an end-to-end HR analytics workflow, from relational database design and data preparation to exploratory analysis, predictive modeling, and Power BI reporting.

By bringing together employee records, performance reviews, and supporting reference tables, the project provides a structured view of workforce composition, attrition, satisfaction, and performance. The dashboards communicate key indicators and findings, while the predictive model serves as an initial baseline whose limitations are explicitly documented.

The overall goal is to transform HR data into reliable, understandable insights that support better workforce analysis and more informed HR discussions.
