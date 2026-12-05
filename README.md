👥 Customer Churn Analysis Dashboard

<div align="center"><img src="https://img.shields.io/badge/PostgreSQL-SQL_Analysis-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL">
<img src="https://img.shields.io/badge/Power_BI-Data_Visualization-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" alt="Power BI">
<img src="https://img.shields.io/badge/Power_Query-Data_Transformation-2673B8?style=for-the-badge" alt="Power Query">
<img src="https://img.shields.io/badge/Project-Customer_Churn_Analysis-17365D?style=for-the-badge" alt="Customer Churn Analysis">
<img src="https://img.shields.io/badge/Dataset-1K_Customers-2E8B57?style=for-the-badge" alt="Dataset"><br><img src="https://readme-typing-svg.demolab.com?font=Poppins&weight=600&size=27&duration=3000&pause=1000&color=17365D&center=true&vCenter=true&width=750&lines=Customer+Churn+Analysis;Turning+Losses+into+Loyalty;Subscription+%26+Retention+Analytics;Customer+Behaviour+Insights" alt="Customer Churn Analytics"></div>An end-to-end data analytics project using PostgreSQL and Power BI to analyze customer behaviour, subscription performance, customer engagement, and churn patterns in fitness and wellness services.

---

📖 Project Overview

Customer Churn Analysis is a business case-based data analytics project designed to understand why customers discontinue subscription-based fitness and wellness services.

The project uses PostgreSQL for data analysis and Power BI for interactive data visualization.

The analysis focuses on customer demographics, subscription types, customer engagement, feedback scores, login activity, and churn rates.

The project transforms customer subscription data into meaningful insights that help businesses identify customers at risk of leaving and develop effective customer retention strategies.

The project covers two major analytical areas:

1. SQL Analysis: Customer segmentation, subscription analysis, feedback analysis, inactivity analysis, churn rate calculation, and age group-wise churn analysis.
2. Power BI Dashboard: Interactive visualization of customer churn, subscription performance, monthly trends, customer engagement, and important business KPIs.

---

---
# 🎥 Project Demo Video

<p align="center">

<a href="https://drive.google.com/file/d/1llUB3q8faLdra6nkfl8alBuZu6tp9jmR/view" target="_blank">

<img src="https://img.shields.io/badge/▶️%20Watch%20Project%20Demo-4285F4?style=for-the-badge&logo=google-drive&logoColor=white"/>

</a>

</p>

> 📺 Click the button above to watch the complete project demonstration and SQL explanation video.
---

🎯 Project Objectives

- Import customer subscription data into PostgreSQL.
- Create database tables and manage customer records.
- Perform data cleaning and validation.
- Analyze active versus churned customers.
- Calculate churn rates by subscription type.
- Analyze average feedback scores by subscription type and gender.
- Identify customers with low session attendance and feedback scores.
- Identify customers who have not logged in for the past 60 days.
- Find the top 10 customers with the longest subscriptions.
- Perform age group-wise customer churn analysis.
- Analyze monthly subscription cohort churn trends.
- Export SQL analysis results into CSV files.
- Connect PostgreSQL data with Power BI.
- Create calculated columns and DAX measures.
- Build interactive charts, KPI cards, and slicers.
- Derive meaningful business insights and customer retention recommendations.

---

🛠️ Technologies Used

Tool / Technology| Purpose
PostgreSQL| Database management and SQL analysis
pgAdmin 4| PostgreSQL database administration
SQL| Data querying, filtering, grouping, and analysis
Microsoft Power BI Desktop| Dashboard creation and data visualization
Power Query| Data transformation and preparation
DAX| Calculated columns and analytical measures
CSV Files| Dataset and SQL analysis result exports
GitHub| Project documentation and version control

---

🗃️ Dataset

The project uses a synthetic customer subscription dataset named:

"CustomerSubscriptions.csv"

The dataset contains 1,000 customer records and 10 important attributes related to customer demographics, subscriptions, engagement, feedback, and churn.

Dataset Columns

Column Name| Description
CustomerID| Unique customer identification number
Name| Customer name
Age| Customer age
Gender| Male, Female, or Other
SubscriptionType| Monthly, Quarterly, or Yearly
SubscriptionDate| Date when the subscription started
LastLoginDate| Last date customer accessed the service
TotalSessions| Total yoga, gym, or consultation sessions attended
FeedbackScore| Customer rating from 1 to 10
IsChurned| 1 = Churned, 0 = Active

Customer Segmentation

The dataset supports analysis across:

- Subscription Types: Monthly, Quarterly, and Yearly.
- Gender: Male, Female, and Other.
- Age Groups: 18–25, 26–35, 36–45, 46–55, and 56–70.
- Customer Status: Active and Churned.

---

⚙️ Database Creation and Data Preparation

PostgreSQL Database

The project uses PostgreSQL to store and analyze customer subscription information.

Database Name: "ChurnAnalysis"

Table Name: "customersubscriptions"

The customer table contains the following fields:

- "customerid"
- "name"
- "age"
- "gender"
- "subscriptiontype"
- "subscriptiondate"
- "lastlogindate"
- "totalsessions"
- "feedbackscore"
- "ischurned"

Data Preparation

The main preparation steps include:

1. Creating a PostgreSQL database.
2. Creating the customer subscription table.
3. Importing the CSV dataset into PostgreSQL.
4. Validating customer records and data types.
5. Checking duplicate customer IDs.
6. Checking missing and invalid values.
7. Performing date and numeric validation.
8. Executing SQL queries for customer churn analysis.
9. Exporting query results into CSV files.
10. Connecting the data with Power BI for visualization.

---

📊 Part 1 — SQL Analysis

PostgreSQL is used to perform seven major analytical queries.

1. Active vs Churned Customers by Subscription Type

Analyzes the number of active and churned customers across Monthly, Quarterly, and Yearly subscriptions.

SQL Concepts Used:

- COUNT()
- FILTER
- GROUP BY
- ORDER BY

2. Average Feedback Score by Subscription Type and Gender

Calculates average customer feedback scores across different subscription types and gender categories.

SQL Concepts Used:

- AVG()
- ROUND()
- GROUP BY

3. Low Attendance and Low Feedback Analysis

Identifies customers who attended fewer than five sessions and provided a feedback score below five.

SQL Concepts Used:

- SELECT
- WHERE
- AND
- ORDER BY

4. Inactive Customer Analysis

Identifies customers who have not logged into the service for the past 60 days.

SQL Concepts Used:

- CURRENT_DATE
- INTERVAL
- Date subtraction
- IS NULL
- ORDER BY

5. Churn Rate by Subscription Type

Calculates customer churn percentages for Monthly, Quarterly, and Yearly subscriptions to identify the subscription category with the highest churn rate.

SQL Concepts Used:

- COUNT()
- SUM()
- GROUP BY
- ROUND()
- NULLIF()
- Type Casting

6. Top 10 Customers with Longest Subscriptions

Identifies the top 10 customers with the longest subscription duration based on their subscription start dates.

SQL Concepts Used:

- ORDER BY
- LIMIT
- Date subtraction

7. Age Group-Wise Churn Analysis

Divides customers into five age groups and calculates the churn percentage for each group.

SQL Concepts Used:

- CASE WHEN
- BETWEEN
- COUNT()
- SUM()
- GROUP BY
- ROUND()

Additional Analysis — Monthly Subscription Cohort Trend

Analyzes monthly subscription cohorts using the subscription start date to calculate total customers, churned customers, and churn percentage.

SQL Concepts Used:

- DATE_TRUNC()
- COUNT()
- SUM()
- GROUP BY
- ROUND()
- ORDER BY

---

📈 Part 2 — Power BI Dashboard

The Power BI dashboard presents customer subscription and churn information through interactive visualizations.

KPI Cards

The dashboard includes the following key performance indicators:

- Total Customers: Total number of customers.
- Churned Customers: Number of customers who discontinued the service.
- Active Customers: Number of customers currently active.
- Churn Percentage: Overall percentage of churned customers.
- Average Feedback Score: Average customer satisfaction rating.
- Average Days Since Last Login: Average number of days since customers last accessed the service.

Charts and Visualizations

1. Donut Chart — Active vs Churned Customers

Displays the proportion of active and churned customers.

Fields:

- Legend: Customer Status
- Values: CustomerID (Count)

2. Bar Chart — Churn Rate by Subscription Type

Compares churn percentages across Monthly, Quarterly, and Yearly subscription plans.

Fields:

- Axis: SubscriptionType
- Values: Churn Percentage

3. Line Chart — Monthly Churn Trend

Displays monthly subscription cohort churn trends using SubscriptionDate.

Fields:

- X-Axis: Subscription Month
- Y-Axis: Churned Customers

4. Scatter Plot — Feedback Score vs Total Sessions

Analyzes the relationship between customer attendance and feedback scores.

Fields:

- X-Axis: TotalSessions
- Y-Axis: FeedbackScore
- Legend: Customer Status
- Details: CustomerID

The scatter plot helps identify customer engagement patterns and potential churn risks.

Interactive Slicers

The dashboard includes three interactive slicers:

- Subscription Type
- Gender
- Age Group

These filters allow users to explore customer churn patterns across different customer segments.

---

🧮 DAX Calculations

DAX is used to create calculated columns and measures for Power BI analysis.

Calculated Columns

- "Age Group" — Categorizes customers into different age groups.
- "Customer Status" — Identifies customers as Active or Churned.
- "Days Since Last Login" — Calculates the number of days since the customer's last login.

KPI Measures

Important DAX measures include:

- "Total Customers"
- "Churned Customers"
- "Active Customers"
- "Churn Percentage"
- "Average Feedback"
- "Average Days Since Last Login"

These calculations support dynamic KPI cards, charts, and customer segmentation.

# Output Screenshots

### Output 1

![Output 1](Abc.png)
---

📊 Key Business Insights

Based on the SQL analysis results:

1. Overall Customer Churn

- Total Customers: 1,000
- Active Customers: 610
- Churned Customers: 390
- Overall Churn Rate: 39%

2. Subscription-Wise Churn Analysis

Subscription Type| Total Customers| Churned Customers| Churn Rate
Monthly| 563| 258| 45.83%
Quarterly| 265| 100| 37.74%
Yearly| 172| 32| 18.60%

Insight: Monthly subscriptions have the highest churn rate at 45.83%, while Yearly subscriptions have the lowest churn rate at 18.60%.

3. Age Group-Wise Churn Analysis

Age Group| Total Customers| Churned Customers| Churn Rate
18–25| 182| 58| 31.87%
26–35| 183| 75| 40.98%
36–45| 213| 73| 34.27%
46–55| 216| 95| 43.98%
56–70| 206| 89| 43.20%

Insight: The 46–55 age group has the highest churn rate at 43.98%, followed by the 56–70 age group at 43.20%.

4. Customer Engagement

- 364 customers have not logged in for more than 60 days.
- 2 customers have fewer than 5 sessions and feedback scores below 5.

Insight: Customer inactivity and low engagement should be monitored to identify potential retention opportunities.

5. Customer Feedback

- Yearly subscription customers generally show higher average feedback scores.
- The highest average feedback score is 8.24 among Yearly subscription male customers.
- The lowest average feedback score is 7.02 among Monthly subscription male customers.

Insight: Customer satisfaction varies across subscription categories and gender segments.

6. Monthly Churn Cohort Analysis

- The highest observed monthly cohort churn rate is 60% in April 2023.
- The lowest observed monthly cohort churn rate is 21.05% in November 2025.

Insight: Monthly subscription cohorts show variations in churn percentage, highlighting the importance of continuous customer retention analysis.

---

💡 Business Recommendations

Based on the analysis, the following strategies can help improve customer retention:

- Improve Monthly Subscription Retention: Introduce loyalty rewards, attractive renewal offers, and long-term subscription discounts.
- Target Inactive Customers: Contact customers who have not logged in for more than 60 days through personalized emails and notifications.
- Improve Customer Engagement: Encourage customers to attend more yoga, gym, and consultation sessions.
- Focus on High-Churn Age Groups: Develop suitable fitness programs and personalized engagement strategies for customers aged 46–70.
- Improve Customer Satisfaction: Collect regular feedback and improve service quality based on customer suggestions.
- Monitor Churn Regularly: Use SQL reports and Power BI dashboards to track customer churn patterns and retention performance.

---

🎨 Dashboard Design

The dashboard focuses on a professional and easy-to-understand analytical layout.

- Clear dashboard title and section headings.
- KPI cards for important customer metrics.
- Donut chart for customer status distribution.
- Bar chart for subscription-wise churn comparison.
- Line chart for monthly churn cohort trends.
- Scatter plot for customer engagement analysis.
- Interactive slicers for subscription type, gender, and age group.
- Consistent formatting and readable visualizations.
- Interactive filtering for customer segmentation.

---

📁 Project Structure

Customer-Churn-Analysis/
│
├── ActiveChurned.csv
├── AgeGroupChurn.csv
├── AverageFeedback.csv
├── ChurnRate.csv
├── FeedbackAnalysis.csv
├── InactiveCustomers.csv
├── LowEngagement.csv
├── MonthlyChurnTrend.csv
├── Top10Customers.csv
│
├── SQL_Queries/
│   ├── SubscriptionType.sql
│   ├── AverageFeedback.sql
│   ├── LowAttendance.sql
│   ├── LastLogin.sql
│   ├── HighestChurnRate.sql
│   ├── LongestSubscription.sql
│   ├── AgewiseChurn.sql
│   └── SubscriptionStartMonth.sql
│
├── ChurnAnalysis.pbix
└── README.md

---

🚀 How to Open the Project

PostgreSQL

1. Install PostgreSQL and pgAdmin 4.
2. Create a database named "ChurnAnalysis".
3. Create the "customersubscriptions" table.
4. Import the "CustomerSubscriptions.csv" dataset.
5. Execute the SQL queries to perform customer churn analysis.
6. Export the SQL results into CSV files.

Power BI

1. Install Microsoft Power BI Desktop.
2. Download or clone this GitHub repository.
3. Open "ChurnAnalysis.pbix".
4. If the original dataset or SQL output files are not found, update the data source paths through Transform Data → Data Source Settings.
5. Select Close & Apply if source changes are required.
6. Explore the dashboard using the available charts and slicers.

---

🎓 Learning Outcomes

Through this project, I practiced:

- Database creation and management using PostgreSQL.
- Importing and validating CSV datasets.
- Writing SQL queries for business analysis.
- Using aggregate functions and conditional filtering.
- Working with GROUP BY and ORDER BY.
- Performing date-based calculations.
- Using CASE WHEN for customer segmentation.
- Calculating customer churn rates.
- Analyzing customer behaviour and subscription performance.
- Identifying inactive and low-engagement customers.
- Exporting SQL query results into CSV files.
- Connecting PostgreSQL with Power BI.
- Cleaning and transforming data using Power Query.
- Creating calculated columns and DAX measures.
- Designing KPI cards, donut charts, bar charts, line charts, and scatter plots.
- Building interactive dashboards with slicers.
- Converting analytical results into business insights and recommendations.

---

👨‍💻 Author

Sarth Thakar

Project: Customer Churn Analysis Dashboard

Technologies: PostgreSQL | SQL | Power BI | Power Query | DAX
