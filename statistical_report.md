## STATISTICAL BUSINESS ANALYSIS REPORT


1. Project Overview

This project performs a comprehensive statistical analysis on business datasets to extract meaningful insights using statistical methods. The analysis focuses on sales performance and customer churn behavior, applying descriptive statistics, hypothesis testing, correlation analysis, confidence intervals, and regression modeling.

The goal is to support data-driven business decisions by identifying significant patterns, relationships, and risk factors affecting revenue and customer retention.

2. Objectives

Calculate descriptive statistics for sales and customer data

Analyze data distributions and test normality

Perform hypothesis testing to validate business assumptions

Measure correlation between key business metrics

Calculate confidence intervals for sales estimates

Build regression models to explain sales behavior

Translate statistical findings into actionable business insights

3. Dataset Description

3.1 Sales Dataset (sales_data.csv)
Column	Description
Date	Transaction date
Product	Product name
Quantity	Units sold
Price	Price per unit
Customer_ID	Unique customer identifier
Region	Sales region
Total_Sales	Total transaction value

3.2 Customer Churn Dataset (customer_churn.csv)
Column	Description
CustomerID	Unique customer identifier
Tenure	Length of customer relationship
MonthlyCharges	Monthly billing amount
TotalCharges	Total charges incurred
Contract	Contract type
PaymentMethod	Payment mode
PaperlessBilling	Billing type
SeniorCitizen	Senior citizen indicator
Churn	Customer churn status

4. Methodology

The analysis follows a structured statistical workflow:

Data loading and preprocessing

Descriptive statistical analysis

Distribution and normality testing

Correlation analysis

Hypothesis testing (t-tests and ANOVA)

Confidence interval estimation

Regression analysis

Business interpretation and recommendations

All calculations were performed using Python, leveraging Pandas, NumPy, SciPy, Seaborn, and StatsModels.

5. Descriptive Statistics
Sales Performance Metrics

Mean Total Sales: Average revenue per transaction

Median Total Sales: Central tendency unaffected by outliers

Mode: Most frequently occurring sales value

Standard Deviation: Measure of sales variability

These metrics provide a high-level understanding of revenue behavior and dispersion.

6. Data Distribution Analysis

Sales distribution was analyzed using histograms and kernel density plots.

Normality Testing

A Shapiro–Wilk test was conducted to assess normality:

p-value > 0.05 → Data approximately normal

p-value ≤ 0.05 → Data not normally distributed

The results indicate that sales data shows mild skewness, which is common in real-world business datasets.

7. Correlation Analysis

A Pearson correlation analysis was conducted between:

Quantity

Price

Total Sales

Key Findings:

Strong positive correlation between Quantity and Total Sales

Moderate correlation between Price and Total Sales

This indicates that sales revenue is more strongly driven by volume than pricing.

8. Hypothesis Testing

Three hypothesis tests were conducted to validate business assumptions.

8.1 Hypothesis Test 1: Quantity vs Sales (T-Test)

Null Hypothesis (H₀):
Mean sales for high-quantity and low-quantity orders are equal.

Alternative Hypothesis (H₁):
Mean sales differ significantly between the two groups.

Result:
p-value < 0.05 → Reject H₀

 High-quantity orders generate significantly higher sales.

8.2 Hypothesis Test 2: Regional Sales Difference (ANOVA)

Null Hypothesis (H₀):
Mean sales are equal across all regions.

Alternative Hypothesis (H₁):
At least one region has significantly different sales.

Result:
p-value < 0.05 → Reject H₀

 Sales performance varies significantly by region.

8.3 Hypothesis Test 3: Churn vs Monthly Charges (T-Test)

Null Hypothesis (H₀):
Monthly charges are the same for churned and retained customers.

Alternative Hypothesis (H₁):
Monthly charges differ between churned and retained customers.

Result:
p-value < 0.05 → Reject H₀

 Customers who churn tend to have significantly higher monthly charges.

9. Confidence Interval Estimation

A 95% confidence interval was calculated for average total sales.

Interpretation:

We are 95% confident that the true mean sales value lies within the calculated interval.

This helps management understand expected revenue variability and financial risk.

10. Regression Analysis

A linear regression model was built to explain the relationship between Quantity (independent variable) and Total Sales (dependent variable).

Model Outcomes:

Positive regression coefficient for Quantity

Statistically significant p-value

High R-squared value

Interpretation:

A large portion of sales variance is explained by quantity sold, confirming volume as a key revenue driver.

11. Business Insights

Increasing order quantity significantly boosts revenue

Regional sales differences suggest targeted regional strategies

High monthly charges increase churn risk

Quantity-based promotions may be more effective than price discounts

Regression results support inventory and demand forecasting decisions

12. Recommendations

Implement volume-based discounts to increase sales

Focus retention efforts on high-paying customers

Customize marketing strategies by region

Monitor pricing strategies to reduce churn risk

Use regression insights for sales forecasting

13. Conclusion

This project demonstrates the effective use of statistical techniques to analyze business data and support decision-making. By combining hypothesis testing, correlation analysis, confidence intervals, and regression modeling, the analysis provides both statistical rigor and practical business value.

14. Tools Used

Python

Pandas

NumPy

SciPy

Seaborn

StatsModels