# ApexPlanet Task 4 – Data Storytelling & Statistical Validation

## Project Overview
This project brings together the work completed in Tasks 1–3 of the ApexPlanet 60-Day Data Analytics Internship. It presents a business-focused story using sales analysis, customer segmentation and statistical validation.

**Project title:** Sales Performance & Customer Intelligence: From Data to Business Decisions

## Objectives
- Combine data preparation, exploratory analysis, SQL findings and RFM customer segmentation into one business narrative.
- Formulate a testable business hypothesis.
- Apply an appropriate statistical test and interpret its result.
- Translate findings into practical, evidence-based business recommendations.

## Dataset
The analysis uses the cleaned sales dataset containing 1,000 transaction rows and 12 columns. The observed transaction period is 1 January 2025 to 1 January 2026.

Data quality notes:
- No missing values remained after cleaning.
- No exact duplicate rows remained after cleaning.
- `ORD100050` appears across multiple rows; this anomaly was documented rather than silently corrected.
- RFM Frequency uses transaction-row count as a proxy because of the Order_ID anomaly.

## Work Completed
### Tasks 1–3
- Data cleaning and validation.
- Exploratory data analysis and descriptive statistics.
- SQL-based business questions.
- Power BI sales performance dashboard.
- RFM customer segmentation and customer-level insights.

### Task 4
- Consolidated the earlier analysis into a stakeholder-oriented presentation.
- Tested whether Gender and Category are associated using a Chi-square test of independence.
- Summarised the hypotheses, test results, interpretation, business implications and limitations.

## Hypothesis Test
**Business question:** Is customer gender associated with the product category purchased in the sales dataset?

- **H₀:** Gender and product category are independent.
- **H₁:** Gender and product category are associated.
- **Test:** Chi-square test of independence.
- **Significance level:** α = 0.05.
- **Chi-square statistic:** 9.0936.
- **Degrees of freedom:** 4.
- **P-value:** 0.0588.
- **Cramér's V:** 0.0954.

**Decision:** Do not reject H₀ at the 5% significance level because p = 0.0588 is greater than 0.05.

**Interpretation:** The analysed data do not provide sufficient statistical evidence of an association between gender and product category at the 5% significance level. This does not prove that no association exists.

## Business Recommendations
- Test targeted re-engagement campaigns for customers classified as At Risk / Inactive.
- Encourage second purchases among Recent One-time Customers.
- Explore suitable retention initiatives for Champions and Loyal Customers.
- Measure campaign outcomes using controlled experiments before scaling.

These are recommendations to test, not guaranteed outcomes.

## Limitations
- The analysis covers the observed dataset period only.
- Transaction rows may not represent independent customers.
- RFM segment labels are rule-based classifications, not confirmed churn predictions.
- Transaction-row frequency is a proxy due to the repeated `ORD100050` anomaly.
- Statistical association does not imply causation.
- A non-significant result does not prove the absence of a relationship.

## Files
Suggested repository structure:

```text
ApexPlanet-Task4-Data-Storytelling/
├── README.md
├── presentation/
│   └── ApexPlanet_Task4_Data_Storytelling_Statistical_Validation.pptx
├── hypothesis-testing/
│   └── ApexPlanet_Task4_Hypothesis_Testing_Summary.docx
├── data/
│   └── cleaned_sales_dataset.csv
└── visuals/
    ├── task2_dashboard_screenshot.png
    └── task3_dashboard_screenshot.png
```

Only include the dataset and dashboard screenshots if you are permitted to share them. If the dataset is not permitted for public upload, omit it and explain that it is available upon request.

## Tools & Technologies
Python, Pandas, SciPy, MySQL, Power BI, Microsoft PowerPoint.

## Internship
**ApexPlanet Software Pvt. Ltd. – 60-Day Data Analytics Internship**  
**Task 4 – Data Storytelling & Statistical Validation**

Prepared by: **Dhakshatha Selvaraj**
