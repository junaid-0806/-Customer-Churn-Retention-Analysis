📊 Customer Churn Analysis Project
🚀 Project Overview
This end-to-end Customer Churn Analysis project demonstrates the use of multiple Data Analytics tools — Excel, Python, SQL, and Power BI — to analyze customer behavior and churn patterns.
The goal is to identify key drivers of churn, generate insights, and present them in a professional interactive dashboard.

🗂 Dataset
The dataset contains 442,211 customer records with the following columns:

CustomerID – Unique identifier
Age – Customer age
Gender – Male / Female
Tenure – Subscription duration (months)
Usage Frequency – Number of service uses
Support Calls – Number of support interactions
Payment Delay – Days of delayed payment
Subscription Type – Basic / Standard / Premium
Contract Length – Monthly / Quarterly / Annual
Total Spend – Total money spent
Last Interaction – Days since last activity
Churn – 0 = Active, 1 = Churned
🛠 Tools & Technologies
Excel / Google Sheets → Initial data exploration, removing duplicates, quick checks
Python (NumPy, Pandas, Matplotlib, Seaborn, Plotly) → Data cleaning, preprocessing, EDA
SQL (PostgreSQL/pgAdmin) → Querying dataset for churn insights
Power BI → Interactive dashboard creation
📌 Steps Performed
1 Excel / Google Sheets
Loaded raw data for initial review.
Removed duplicates based on CustomerID.
Checked for missing values.
Verified churn column distribution (0 = active, 1 = churned).
2 Python (Data Cleaning & EDA)
Performed cleaning and exploratory analysis using pandas and visualization libraries.

Code Snippet: python

Load dataset
import pandas as pd import seaborn as sns import matplotlib.pyplot as plt

df = pd.read_csv("customer_churn_clean.csv")

Clean data
df = df.drop_duplicates() df["Churn"] = df["Churn"].astype(int)

Churn rate
churn_rate = df["Churn"].mean() * 100 print(f"Churn Rate: {churn_rate:.2f}%")

Visualization example
sns.countplot(x="Churn", data=df) plt.title("Active vs Churned Customers") plt.show()

3 SQL (PostgreSQL)
Loaded cleaned data into PostgreSQL and ran queries:

sql -- Total Customers SELECT COUNT(*) FROM churn_data;

-- Churned vs Active Customers SELECT Churn, COUNT(*) FROM churn_data GROUP BY Churn;

-- Churn by Subscription Type SELECT Subscription_Type, Churn, COUNT(*) FROM churn_data GROUP BY Subscription_Type, Churn;

4 Power BI Dashboard
Designed an interactive Customer Churn Dashboard with KPIs and visuals:

KPIs (Top Cards):

Total Customers
Active Customers
Churned Customers
Churn Rate (%)
Total Spend
Visuals:

Donut chart → Active vs Churned
Bar charts → Churn by Contract Length, Subscription Type, Gender
Column charts → Average Tenure by Churn, Average Spend by Churn
Slicers → Age range, Gender, Subscription Type, Contract Length
Dashboard Preview:
Dashboard

📊 Key Insights
Churn Rate ~49% → Almost half of customers are leaving.
Monthly contracts show the highest churn compared to Annual.
Basic plan users churn more frequently than Premium/Standard.
New/Low-tenure customers churn more often → onboarding experience needs improvement.
High-spending customers are more loyal with lower churn rates.
Male churn is slightly higher than Female.
🎯 Business Recommendations
Encourage customers to shift to Annual contracts for better retention.
Improve onboarding & engagement programs for new customers.
Provide loyalty rewards for Premium/High-spend customers.
Address issues faced by Basic plan customers (add features, improve value).
📌 Project Files
customer_churn_dataset-testing-master.csv → Original dataset
customer_churn_dataset-training-master.csv → Original dataset
customer_churn_clean.csv → Cleaned dataset
python_analysis.py → Python EDA & cleaning script
churn.sql → SQL queries used
dashboard_screenshot.png → Power BI dashboard screenshot
README.md → Project documentation
👨‍💻 Created by: junaid shaikh
