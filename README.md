
# Loan Portfolio & Financial Risk Analytics

## Project Overview

This project focuses on analyzing a loan portfolio using **SQL Server, Power BI Dataflows, and Power BI Desktop** to understand loan distribution, applicant financial profiles, loan default patterns, and financial risk indicators.

The project incorporates **Power BI Dataflows as an additional data preparation and transformation mechanism**, enabling data processing before the prepared data is used for reporting and analysis in Power BI Desktop.

The interactive dashboard provides insights across three major analytical areas:

- Loan Default & Overview
- Applicant Demographics & Financial Profile
- Financial Risk Metrics

The project explores relationships between loan characteristics, applicant demographics, financial attributes, and loan defaults to support better understanding of portfolio behavior and financial risk.

## Dashboard - https://app.powerbi.com/view?r=eyJrIjoiODE5YjI4ODItYTczYy00ZDllLWEzM2QtZDcwYWVhMWIyOWIwIiwidCI6IjBmNjEyZWJkLTJhZWItNGI1MS1iMmU2LThiMzUxODQyZjI0MiJ9

## Project Workflow

```text
CSV Dataset
     |
     v
SQL Server
Database Creation & Data Querying
     |
     v
Power BI Dataflows
Data Preparation & Transformation
     |
     v
Power BI Desktop
Data Modeling & DAX Measures
     |
     v
Interactive Dashboard
Loan Portfolio & Financial Risk Analytics
```

## Tools & Technologies

- **SQL Server** – Database creation and data querying
- **Power BI Dataflows** – Cloud-based data preparation and transformation
- **Power BI Desktop** – Data modeling, dashboard development, and visualization
- **DAX** – Analytical measures and calculations
- **CSV** – Source dataset

## Dataset

The project uses the `Loan_default.csv` dataset containing loan and applicant information.

| Dataset Detail | Description |
|---|---|
| Total Records | 255,347 |
| Total Columns | 19 |
| Unique Identifier | LoanID |
| Target Column | Default |

### Dataset Columns

| Column | Description |
|---|---|
| LoanID | Unique loan identifier |
| Age | Applicant's age |
| Income | Applicant's income |
| LoanAmount | Loan amount |
| CreditScore | Applicant's credit score |
| MonthsEmployed | Number of months employed |
| NumCreditLines | Number of credit lines |
| InterestRate | Loan interest rate |
| LoanTerm | Loan repayment term |
| DTIRatio | Debt-to-income ratio |
| Education | Applicant's education level |
| EmploymentType | Applicant's employment type |
| MaritalStatus | Applicant's marital status |
| HasMortgage | Whether the applicant has a mortgage |
| HasDependents | Whether the applicant has dependents |
| LoanPurpose | Purpose of the loan |
| HasCoSigner | Whether the loan has a co-signer |
| Default | Loan default indicator |
| Loan Date (DD/MM/YYYY) | Loan date field in the source dataset |

## SQL Database Setup

The supplied SQL script creates a database and queries the loan dataset.

```sql
CREATE DATABASE loan;

SELECT *
FROM [dbo].[Loan_default];
```

## Power BI Dataflows

Power BI Dataflows are incorporated into the project as an additional data preparation and transformation layer.

### Purpose of Dataflows

- Prepare source data for analytical reporting
- Perform data transformation before dashboard development
- Separate data preparation from report visualization
- Support reusable data preparation workflows
- Provide prepared data for Power BI reporting

### Dataflow Integration

The project workflow incorporates Dataflows between the source/database layer and Power BI Desktop, allowing data preparation to be handled independently of the report visuals and analytical measures.

## Power BI Dashboard

The Power BI report contains three analytical pages, each focusing on a different aspect of loan portfolio performance and financial risk.

## 1. Loan Default & Overview

This page provides an overview of loan distribution, applicant income, and default patterns across different categories.

### Visualizations

**1. Loan Amount by Loan Purpose**

Compares loan amounts across different loan purposes to understand how the portfolio is distributed among borrowing categories.

**2. Average Income by Employment Type**

Analyzes average applicant income across different employment categories.

**3. Default Rate (%) by Employment Type**

Examines loan default rates across employment types to identify differences in default behavior.

**4. Average Loan Amount by Age Group**

Compares average loan amounts across age groups to understand borrowing patterns.

**5. Default Rate (%) by Year**

Tracks default rate trends over time to analyze changes in portfolio risk.

### Analysis Focus

- Loan distribution across loan purposes
- Applicant income across employment categories
- Default patterns by employment type
- Average loan amount by age group
- Default rate trends over time

## 2. Applicant Demographics & Financial Profile

This page analyzes applicant characteristics and financial profiles to understand how demographic and financial factors relate to loan distribution.

### Visualizations

**1. Total Loan Amount (Adults) by Credit Score Categories**

Analyzes loan amounts across credit score categories for adult applicants.

**2. Average Loan Amount (High Credit) by Age Group & Marital Status**

Compares average loan amounts across age groups and marital status for the high-credit group.

**3. Median Loan Amount by Credit Score Category**

Compares median loan amounts across credit score categories to understand loan distribution.

**4. Total Loan Amount (Middle Age Adults) by Has Mortgage/Dependents**

Examines loan amounts based on mortgage and dependent status among middle-aged adult applicants.

**5. Number of Loans by Education Type**

Shows loan distribution across education categories.

### Analysis Focus

- Applicant demographics
- Loan distribution by credit score
- Average and median loan amount comparisons
- Marital status and financial characteristics
- Mortgage and dependent status
- Loan distribution across education categories

## 3. Financial Risk Metrics

This page focuses on time-based analysis and financial risk indicators to understand changes in loan amounts and default behavior.

### Visualizations

**1. Year on Year Loan Amount Change**

Tracks changes in loan amounts across years to analyze portfolio growth or decline.

**2. Year on Year Default Loans Change**

Tracks changes in defaulted loans over time.

**3. Year to Date Default Loans by Marital Status & Credit Score Categories**

Analyzes year-to-date default loan patterns across marital status and credit score categories.

**4. Decomposition Tree**

Provides interactive exploration of loan amount patterns using dimensions such as income bracket and employment type.

### Analysis Focus

- Year-over-year loan amount changes
- Year-over-year default loan changes
- Year-to-date default analysis
- Risk patterns across applicant categories
- Interactive breakdown of loan amount metrics

## DAX Measures & Analytical Fields

DAX is used in Power BI to support analytical calculations and report measures.

### Measures Referenced in the Dashboard

- Loan Amount by Purpose
- Average Income by Employment Type
- Default Rate by Employment Type
- Default Rate by Year
- Average Loan by Age Group
- Year on Year Loan Amount Change (YOY)
- Year on Year Default Loans Change
- Year Till Date Loan Amount

### Analytical Fields

- Age Groups
- Credit Score Bins
- Income Bracket
- Employment Type
- Loan Purpose
- Marital Status
- Year
- Loan Amount

*The exact DAX expressions are not documented here because they could not be reliably extracted from the supplied report structure. The listed measures and analytical fields are based on the dashboard visual descriptions.*

## Key Analysis Areas

- Loan amount distribution by purpose
- Applicant income by employment type
- Loan default patterns across employment categories
- Default rate trends over time
- Loan distribution by age group
- Loan amount comparisons across credit score categories
- Applicant demographic and financial profiling
- Mortgage and dependent status analysis
- Year-over-year loan and default analysis
- Year-to-date default analysis
- Financial risk exploration using a decomposition tree

## Dashboard Screenshots

### Loan Default & Overview

<img width="900" height="498" alt="image" src="https://github.com/user-attachments/assets/3dd0502e-7406-485e-bd3c-ee74b214a418" />

### Applicant Demographics & Financial Profile

<img width="894" height="500" alt="image" src="https://github.com/user-attachments/assets/c41c91e8-c506-4df1-8e26-a08368eda970" />

### Financial Risk Metrics

<img width="900" height="495" alt="image" src="https://github.com/user-attachments/assets/e67cce13-6758-4481-84a3-ac3aa955652d" />

## Conclusion

This project demonstrates an integrated analytics workflow using **SQL Server, Power BI Dataflows, and Power BI Desktop**.

SQL Server supports database creation and querying, Power BI Dataflows provide an additional data preparation and transformation layer, and Power BI Desktop enables data modeling, DAX-based analysis, and interactive dashboard development.

The resulting dashboard brings together loan distribution, applicant demographics, financial characteristics, and default trends to provide a structured view of loan portfolio behavior and financial risk.

---

**Tools Used:** SQL Server | Power BI Dataflows | Power BI Desktop | DAX | CSV
