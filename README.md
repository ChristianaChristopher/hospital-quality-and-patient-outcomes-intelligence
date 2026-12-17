# Hospital Quality and Patient Outcomes Intelligence

### **Analyzing Hospital Quality Dimensions, Patient Outcomes and Their Relationship with Overall Hospital Ratings**

## Project Overview

Hospital quality is influenced by multiple dimensions of healthcare delivery, patient experiences and clinical performance. However, overall hospital ratings alone may not fully explain differences in quality performance across states, ownership categories and hospital types.

This project explores the relationship between seven hospital quality dimensions and overall hospital ratings, evaluates hospital performance against national benchmarks, and examines the potential of quality indicators to explain and predict overall hospital performance.

Using Microsoft Excel and Power BI, the analysis combines data preparation, exploratory analysis, benchmark comparisons, correlation analysis and predictive modelling to identify important quality indicators, highlight performance gaps and support data-driven hospital quality improvement decisions.

The project also investigates the extent to which individual quality dimensions are associated with overall hospital ratings, with particular attention to identifying the strongest relationships.

---

## Project Objectives

The primary objectives of this project were to:

1. Assess overall hospital performance using hospital ratings and key performance indicators.
2. Compare average overall hospital ratings across states and ownership categories.
3. Examine the distribution of hospital ratings across different hospital types.
4. Evaluate hospital performance across seven quality dimensions using national benchmark comparisons.
5. Identify hospitals demonstrating stronger benchmark performance based on available quality results.
6. Examine the relationships between individual quality dimensions and overall hospital ratings.
7. Explore the potential of hospital quality indicators to explain and predict overall hospital performance.
8. Communicate analytical findings and provide recommendations for addressing identified performance gaps.

---

## Dataset Description

The project dataset initially contained:

| Dataset Attribute | Details |
|---|---:|
| Initial Records | 4,818 |
| Initial Columns | 30 |
| Columns After Data Preparation | 28 |
| Geographic Coverage | 56 states |
| Quality Dimensions | 7 |

The dataset contains hospital information, hospital characteristics, overall hospital ratings and benchmark performance results across seven healthcare quality dimensions.

### Seven Quality Dimensions Examined

1. **Mortality:** Examines hospital performance relating to mortality outcomes.
2. **Safety of Care:** Evaluates aspects of hospital safety performance.
3. **Readmission:** Examines hospital readmission performance.
4. **Patient Experience:** Evaluates patients' experiences with hospital care.
5. **Effectiveness of Care:** Examines the effectiveness of healthcare delivery.
6. **Timeliness of Care:** Evaluates the timeliness of healthcare services.
7. **Efficient Use of Medical Imaging:** Examines hospital performance relating to medical imaging.

*Note: The original dataset is not included in this repository. The repository contains the analytical workbooks, Power BI report and project presentation.*

---

## Tools and Technologies

| Tool | Application |
|---|---|
| Microsoft Excel | Data analysis, correlation analysis and regression modelling |
| Power Query | Data cleaning and transformation |
| Microsoft Power BI | Data modelling, DAX calculations, interactive visualizations and dashboard development |
| DAX | Analytical measures and performance calculations |

---

## Data Preparation and Transformation

Data preparation was performed using Power Query to improve data consistency and prepare the dataset for analysis.

The preparation process included:

- Removing an unnecessary index column.
- Removing an entirely empty column, reducing the dataset from 30 to 28 columns.
- Shortening column headings for clarity.
- Trimming unwanted leading and trailing spaces from text fields.
- Applying Clean Text transformations to address unwanted characters.
- Replacing blank values with nulls where appropriate.
- Retaining relevant hospital identifiers, hospital characteristics, overall ratings, footnotes and quality dimensions.
- Restructuring benchmark data by unpivoting the quality dimension columns into a long format.

### Benchmark Performance Scoring

Benchmark performance categories were retained as:

| Benchmark Category | Assigned Score |
|---|---:|
| Above | +1 |
| Same | 0 |
| Below | -1 |
| Not Available | Null |

The numerical scoring system supported the comparison of benchmark performance across the seven quality dimensions.

Results classified as Not Available were treated as missing values rather than assigned numerical scores.

The cleaned and transformed data was subsequently used to support the Power BI analysis and correlation investigation.

---

## Exploratory Data Analysis

The exploratory analysis examined hospital performance from several perspectives.

### 1. Overall Hospital Performance

Key performance indicators were developed to provide an overview of hospital performance.

| KPI | Reported Value |
|---|---:|
| Total Hospitals | 5K |
| States Covered | 56 |
| Average Hospital Rating | 3.1 |
| High-Rated Hospitals | 1K |
| Overall Benchmark Performance | 79.8% |

### 2. Hospital Ratings Across States

Average overall hospital ratings were compared across states to identify geographical differences in hospital performance.

The analysis identified Wisconsin (WI) and Delaware (DE) among the states with the highest average ratings in the reported comparison.

- Wisconsin recorded an average rating of 3.58.
- Delaware followed closely with an average rating of 3.57.

These figures describe the state-level averages observed in this analysis. They should not, on their own, be interpreted as evidence that these states have the best hospital practices.

### 3. Hospital Ratings by Ownership

Hospital ownership categories were examined to identify differences in average overall ratings.

Key observations included:

- Physician-owned hospitals recorded the highest average rating of 3.52.
- Government-State hospitals recorded the lowest average rating of 2.76.
- Most ownership categories recorded average ratings between 2.88 and 3.15.

### 4. Hospital Ratings by Hospital Type

The distribution of overall ratings was examined across Acute Care, Critical Access and Children's Hospitals.

The analysis revealed:

- Acute Care Hospitals had a mixed rating distribution, with 51.66% receiving a rating of 3 and 22.15% receiving a rating of 4.
- Critical Access Hospitals were predominantly rated 3, representing 81.97% of evaluations.
- Children's Hospitals recorded 100% of evaluations at rating 3.

These comparisons highlighted differences in rating distributions across hospital categories.

---

## Benchmark Performance Analysis

Hospital performance was evaluated across the seven quality dimensions using benchmark comparisons.

The analysis examined the proportions of hospitals performing Above, Same or Below their respective benchmarks, alongside the availability of benchmark information.

### Selected Benchmark Findings

| Quality Dimension | Key Observation |
|---|---|
| Mortality | 56.79% of hospitals were rated the same as the benchmark. |
| Safety of Care | 39.27% of hospitals had unavailable benchmark data. |
| Patient Experience | 24.95% performed above and 22.83% below the benchmark. |
| Medical Imaging | 42.74% performed the same as the benchmark, while 42.05% had unavailable data. |

The findings highlighted the importance of considering data availability when interpreting hospital benchmark performance.

### Hospital Benchmark Performance Comparison

The project also examined hospitals with stronger benchmark performance.

Kansas Heart Hospital recorded approximately 100% benchmark performance among the hospitals highlighted in the presentation. This comparison included hospitals assessed across at least five available quality dimensions.

The result should be interpreted within the scope of this selected comparison and should not be treated as an overall ranking of hospitals or proof that Kansas Heart Hospital is the best hospital overall.

The comparison provided an opportunity to examine benchmark performance among hospitals with sufficient available quality-dimension results.

---

## Correlation Analysis

Correlation analysis was conducted to examine the strength and direction of the relationships between the seven hospital quality dimensions and overall hospital ratings.

The analysis used benchmark performance scores and overall hospital ratings to calculate correlation coefficients for each quality dimension.

### Correlation Results

| Rank | Quality Dimension | Correlation Coefficient | Relationship |
|---:|---|---:|---|
| 1 | Patient Experience | 0.5939 | Moderate Positive |
| 2 | Readmission | 0.5070 | Moderate Positive |
| 3 | Safety of Care | 0.4288 | Moderate Positive |
| 4 | Timeliness of Care | 0.2758 | Weak Positive |
| 5 | Mortality | 0.2262 | Weak Positive |
| 6 | Effectiveness of Care | 0.0875 | Very Weak Positive |
| 7 | Efficient Use of Medical Imaging | 0.0454 | Very Weak Positive |

### Key Correlation Insight

Patient Experience recorded the strongest positive correlation with overall hospital ratings, with a coefficient of 0.5939.

Readmission followed with a coefficient of 0.5070, while Safety of Care recorded 0.4288.

These findings suggest that Patient Experience, Readmission and Safety of Care had stronger individual linear relationships with overall hospital ratings than the other quality dimensions examined.

The results also highlight that correlation measures association and does not independently establish causation.

---

## Predictive Analysis and Regression Modelling

Regression analysis was conducted to examine the relationship between hospital quality indicators and overall hospital ratings.

The predictive analysis explored the extent to which quality-related variables could explain variations in overall hospital ratings.

### Model Performance

The reported regression model produced the following results:

| Evaluation Metric | Result |
|---|---:|
| R-squared (R²) | 0.70832 |
| Explained Variation | 70.83% |
| Mean Absolute Error (MAE) | 0.36884 |
| Relative Error | 12.31% |
| Acceptable Performance Threshold | 2.9 |

### Interpretation

The R-squared value of 0.70832 indicates that the reported regression model explained approximately 70.83% of the variation in overall hospital ratings.

The Mean Absolute Error of 0.36884 represents the average absolute difference between predicted and actual ratings.

The analysis also applied 2.9 as the study's threshold for acceptable hospital performance.

Further examination highlighted Patient Experience as the quality dimension with the strongest individual relationship with overall hospital ratings.

These results demonstrate the potential value of hospital quality indicators in understanding and predicting overall hospital performance.

---

## Key Findings

The combined analysis produced several important findings:

1. Patient Experience recorded the strongest correlation with overall hospital ratings at 0.5939.
2. Readmission and Safety of Care also demonstrated notable positive relationships with overall ratings.
3. Hospital ratings varied across states, ownership categories and hospital types.
4. Physician-owned hospitals recorded the highest average rating among the ownership categories examined, while Government-State hospitals recorded the lowest.
5. Mortality and Medical Imaging recorded substantial proportions of hospitals performing at the same level as their benchmarks.
6. Missing benchmark information limited the assessment of certain hospital quality dimensions.
7. The regression model explained approximately 70.83% of the variation in overall hospital ratings.
8. The study applied 2.9 as its threshold for acceptable hospital performance.

---

## Recommendations

Based on the findings, the following recommendations were developed:

**1. Improve Patient Experience**

Hospitals should prioritize patient satisfaction, communication and the overall patient experience, given its strongest correlation with overall hospital ratings.

**2. Strengthen Patient Outcomes**

Hospitals should investigate opportunities to improve patient outcomes, considering the relationships between quality indicators and overall ratings.

**3. Review Readmission Performance**

Hospitals should evaluate discharge planning and follow-up care to help reduce avoidable readmissions.

**4. Strengthen Hospital Safety**

Continuous monitoring and improvement of hospital safety practices should remain important priorities.

**5. Investigate State-Level Performance Differences**

Differences in average hospital ratings across states should be examined further to understand possible variations in hospital performance. The state-level averages identified in this analysis are descriptive findings and should not, on their own, be treated as evidence of best practices.

**6. Evaluate Ownership-Related Performance Gaps**

Further investigation should be conducted into the lower average ratings recorded by Government-State hospitals.

**7. Examine Differences Across Hospital Types**

Hospitals should investigate rating patterns across Acute Care, Critical Access and Children's Hospitals to identify opportunities for improvement.

**8. Review Hospital Benchmark Performance**

Hospitals with strong benchmark results in the selected comparison can be examined further, while taking into account the number and availability of quality dimensions assessed. The Kansas Heart Hospital result should be interpreted within this comparison rather than as an overall hospital ranking.

**9. Apply Predictive Insights to Performance Monitoring**

Regression findings can support hospital performance monitoring. Further testing on new data is important to evaluate the model's predictive reliability.

**10. Monitor Mortality Performance**

Hospitals should regularly monitor mortality-related performance and identify opportunities to strengthen the quality of care and patient outcomes.

---

## Power BI Dashboard

An interactive Power BI report was developed to communicate the analytical findings through visualizations and performance indicators.

The dashboard contains four report pages:

### Page 1: Overall Hospital Quality and Benchmark Performance

Provides an overview of hospital performance using key performance indicators and benchmark measures.

### Page 2: State and Hospital Characteristics

Examines hospital ratings across states, ownership categories and hospital types.

### Page 3: Quality Benchmark Performance

Visualizes hospital performance across the seven quality dimensions using benchmark comparisons.

### Page 4: Performance, Quality Drivers and Relationships

Presents hospital benchmark comparisons and the relationships between hospital quality dimensions and overall ratings.

The dashboard brings together the major analytical components of the project and supports the exploration of hospital performance patterns.

---

## Project Structure

The repository is organized as follows:

```text
hospital-quality-and-patient-outcomes-intelligence/
│
├── Excel/
│   ├── Hospital Quality Correlation.xlsx
│   └── Predictive Analysis.xlsx
│
├── Dashboard/
│   └── Hospital quality visuals.pbix
│
├── Presentation/
│   └── Hospital Quality Project REPORT.pptx
│
├── Dataset/
│   └── Original dataset not included
│
└── README.md
```

---

## Conclusion

This project demonstrates how data analytics can be applied to evaluate hospital quality, examine patient outcomes and understand differences in overall hospital performance.

The analysis identified Patient Experience as the quality dimension with the strongest individual correlation with overall hospital ratings, while Readmission and Safety of Care also demonstrated notable relationships.

The regression analysis further demonstrated the potential of hospital quality indicators to explain variations in overall ratings, with the reported model accounting for approximately 70.83% of the variation.

However, missing benchmark information remains an important consideration when evaluating hospital performance.

Overall, the project highlights the value of combining exploratory analysis, benchmark evaluation, correlation analysis, predictive modelling and interactive data visualization to generate insights that can support healthcare quality improvement and evidence-based decision-making.

---

**Project Category:** Data Analytics | Healthcare Analytics | Business Intelligence

**Tools:** Microsoft Excel | Power Query | Microsoft Power BI | DAX

**Focus Areas:** Healthcare Quality | Patient Outcomes | Benchmark Analysis | Correlation Analysis | Predictive Analytics | Data Visualization
