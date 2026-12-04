# Financial-Performance-and-Customer-Insights-Dashboard

Analyze customer and transaction data to evaluate financial performance, customer behavior, transaction trends, and key business KPIs through an interactive Power BI dashboard.


## 1. Project Overview

This Finance Analysis project leverages Power BI to analyze customer and transaction data, providing a comprehensive view of financial performance, customer behavior, and transaction trends. The dashboard combines customer demographics, transaction activities, payment methods, spending categories, and financial KPIs to help stakeholders monitor business performance and identify growth opportunities. Through interactive visualizations users can explore insights across customer segments, locations, account types, and financial metrics.This project demonstrates end-to-end Power BI capabilities, including data modeling, DAX calculations, KPI development, financial analysis, customer segmentation, and dashboard design.


## 2. Project Objectives

- Analyze customer demographics, segments, and spending behavior to identify high-value customer groups.
- Evaluate transaction patterns across payment methods, account types, categories, and locations.
- Monitor key financial metrics such as transaction value, cash flow, fees, and profitability.
- Identify trends in customer activity, revenue growth, and cash flow performance over time.
- Measure the contribution of customer segments, cities, and spending categories to overall business performance.
- Support data-driven decision-making through interactive dashboards and actionable insights.
- Provide executives and stakeholders with a clear overview of financial health, customer engagement, and growth opportunities.


## 3. Tools & Technologies

- Power BI Desktop – Dashboard development and data visualization.
- DAX – Measures and KPI calculations.


## 4. Dataset Overview

The project uses a dataset consists of 1,000 customers and 20,000 financial transactions. The data model is built using three related tables:

## Customers Table: 
- Customer demographics, income, location, and segment information.
## Finance Transactions Table: 
- Transaction details including amount, type, account, payment method, category, and status.
## Date Table: 
- Date Table includes details of Date, Month, Quarter and Year.

A one-to-many relationship is established between Customers and Finance Transactions using CustomerID and between Date Table and Finance Transactions using TransactionDate. This star schema supports customer analysis, transaction reporting, and time intelligence calculations.

<img width="977" height="108" alt="image" src="https://github.com/user-attachments/assets/d56c8520-c1c8-4988-bd2e-1b027baaa41a" />


## 5. Key Performance Indicators (KPIs)

The dashboard tracks the following key metrics:
- Total Transaction Amount
- Total Transactions
- Total Fees
- Average Transaction
- Net Cash Flow
- Total Customers
- VIP Customers
- Premium Customers
- Average Customers Income
- Total Deposits
- Total Withdrawals
- Total Transfers
- Failed Transaction %
- Revenue Growth %
- Fee Revenue %
- Profitability Index
- Average Revenue per Customer


## 6. Key Business Questions & Findings

1.	Which customer segment contributes the largest share of customers?

  	Standard customer segment contributes the largest share of customers of 603.

2.  Which age group has the highest number of customers?

    Age group of 46-55 has the highest number of customers of 228.

3.  Which cities have the most customers?

    Cardiff have the most customers of 113.

4.  Who are the top 5 highest-value customers based on transaction amount?

    Customer_997(99K), Customer_996(94K), Customer_995(93K), Customer_998(90K) and Customer_999(73K) are top 5 highest-value customers based on transaction amount.

5.  How does average customer income vary across different account types?

    Average customer income is same across different types.

6.  Which transaction types generate the highest volume?

    Deposit transaction type generates the highest volume of 25.38M(25.22%).

7.  Which branches process the most transactions?

    Liverpool branches process the most transactions of 138K.

8.  What are the most common spending categories?

    Luxury(17.1M) followed by Bills(16.9M) and Travels(16.7M) are most common spending categories.

9.  Which customer segment contributes the highest total transaction amount?

    Standard customer segment contributes the highest total transaction amount of 61M.

10.  Which payment method is used most frequently?

     Online payment method is used most frequently with total transaction amount of 25.73M.

11.  Which account types generate the most transaction amount?

     Saving account types generate the most transaction amount of 25.9M(25.74%).

12.  Which months are most profitable?

     August month is most profitable.

13.  How has revenue growth changed over time?

     Revenue growth fluctuates over time, with negative growth periods in months May(0.53%), Nov(-1.06%), Apr(-3.35%), Jun(-4.16%), Feb(-10.74%) and Sep(-12.15%) indicating a decline in revenue compared to the previous month.

14.  How does net cash flow vary across months?

     The months Jan(898.66 GBP), Oct(-34,592.62 GBP), Mar(-36,401.21 GBP), Aug(-61,962.21 GBP), Nov(-64,646.77 GBP) and Sep(-418,574.74 GBP) shows negative cash flows. This may reflect increased customer spending, withdrawals, or transfer activity.



## 7. **Dashboard Pages**

1.	KPI Overview

Provides a high-level overview of overall financial performance using key metrics to help stakeholders monitor business performance and identify growth opportunities.

<img width="979" height="551" alt="image" src="https://github.com/user-attachments/assets/8da003b0-c40c-4abd-a913-5c7e465a526f" />

2.  Customer Analysis
Analyzes customer demographics, segments, income levels, and spending behavior to identify high-value customers and key customer trends.

<img width="975" height="548" alt="image" src="https://github.com/user-attachments/assets/3917d1df-d191-40d3-a1f2-2a402023ce3e" />

3.	Transactional Analysis
Analyzes transaction patterns, payment methods, transaction types, and category performance to identify trends and understand customer transaction behavior.

<img width="978" height="554" alt="image" src="https://github.com/user-attachments/assets/0ac5fd61-9cf3-4b6a-a474-ffd40c434e31" />

4.	Financial Performance
Evaluates revenue growth, profitability, Net cash flow, and financial trends to measure overall business performance and growth.

<img width="974" height="548" alt="image" src="https://github.com/user-attachments/assets/4dbd0958-820d-4082-86b0-a145319e0f51" />

5. Executive Summary 

Provides an executive-level overview and Business Insights.

<img width="976" height="524" alt="image" src="https://github.com/user-attachments/assets/dc85b591-70fe-49cf-b0eb-1f99b8be1013" />


## 8. DAX Measures

DAX was used to create key business calculations and performance indicators.

**Total Transaction Amount**
```dax
Total Transcation Amount = SUM('Finance Transactions'[Amount])
```

**Total Transactions**
```dax
Total Transactions = COUNT('Finance Transactions'[TransactionID])
```

**Total Fees**
```dax
Total Fees = SUM('Finance Transactions'[Fee])
```

**Average Transaction**
```dax
Average Transaction Value = AVERAGE('Finance Transactions'[Amount])
```

**Net Cash Flow**
```dax
Net Cash Flow = [Total Deposits] - [Total Withdrawals]
```

**Total Customers**
```dax
Total Customers = COUNT(Customers[CustomerID])
```

**VIP Customers**
```dax
VIP Customers = 
CALCULATE(
    DISTINCTCOUNT(Customers[CustomerID]),
    Customers[CustomerSegment] = "VIP"
)
```

**Premium Customers**
```dax
Premium Customers = 
CALCULATE(
    DISTINCTCOUNT(Customers[CustomerID]),
    Customers[CustomerSegment] = "Premium"
)
```

**Average Customers Income**
```dax
Average Customer Income = AVERAGE(Customers[Annual Income])
```

**Total Deposits**
```dax
Total Deposits = 
CALCULATE(
    SUM('Finance Transactions'[Amount]),
    'Finance Transactions'[TransactionType] = "Deposit"
)
```

**Total Withdrawals**
```dax
Total Withdrawals = 
CALCULATE(
    SUM('Finance Transactions'[Amount]),
    'Finance Transactions'[TransactionType] = "Withdrawal"
)
```

**Total Transfers**
```dax
Total Transfers = 
CALCULATE(
    SUM('Finance Transactions'[Amount]),
    'Finance Transactions'[TransactionType] = "Transfer"
)
```

**Failed Transaction %**
```dax
Failed Transaction % = 
DIVIDE(
    [Failed Transactions],
    [Total Transactions],
    0
)
```

**Revenue Growth %**
```dax
Revenue Growth % = 
VAR CurrentRevenue = 
    [Total Transcation Amount]
VAR PreviousRevenue =
    CALCULATE(
        [Total Transcation Amount],
        DATEADD('Date Table'[Date], -1, MONTH)
    )
    RETURN
    DIVIDE(
        CurrentRevenue - PreviousRevenue,
        PreviousRevenue,
        0
    )
```

**Fee Revenue %**
```dax
Fee Revenue % = 
DIVIDE(
    [Total Fees],
    [Total Transcation Amount],
    0
)
```

**Profitability Index**
```dax
Profitability Index = 
DIVIDE(
    [Total Transcation Amount],
    [Total Fees],
    0
)
```

**Average Revenue per Customer**
```dax
Average Revenue per Customer = 
DIVIDE(
    [Total Transcation Amount],
    [Total Customers],
    0
)
```


## 9. Key Business Insights & Recommendation

Based on the analysis, the following business insights were identified:
1.  The Standard customer segment has the largest customer base with 603 customers and contributes the highest total transaction amount of £61M, making it the primary driver of overall transaction activity and revenue.
2.	Online based transactions account for the majority of transaction volume, indicating that customers prefer online payments as their primary method for conducting financial transactions.
3.	Customers aged 46-55 contributed the highest transaction volume of 228.
4.	Cardiff leads in customer count with 113 customers, followed by Newcastle(109), Glasgow(105), and Liverpool(102). However, transaction activity is significantly higher in Cardiff(6.8M) and Newcastle(5.8M), while Glasgow(5.4M) and Liverpool(5.2M) generate lower transaction volumes despite their sizeable customer bases.
5.	Luxury is the top-performing category with £17.1M in transaction amount, followed by Bills (16.9M) and Travel (16.7M), making them the largest contributors to overall transaction value.
6.	Revenue growth fluctuates over time, with negative growth periods in months May, Nov, Apr, Jun, Feb and Sep indicating a decline in revenue compared to the previous month and signaling potential opportunities for performance improvement.
7.	The months Jan, Oct, Mar, Aug, Nov and Sep shows negative cash flows. Periods of negative net cash flow indicate that withdrawals exceeded deposits, resulting in a greater outflow of funds than inflows during those months. This may reflect increased customer spending, withdrawals, or transfer activity.



### Business Recommendations

1.	Focus on retaining Standard customers through loyalty programs and personalized offerings. Introduce targeted campaigns to encourage Standard customers to upgrade to Premium or VIP segments.
2.	Develop targeted financial products and services for age group 46-55. Strengthen customer retention strategies to maximize the lifetime value of this high-activity segment.
3.	Investigate the factors contributing to stronger customer engagement in Cardiff and Newcastle. Focus on increasing transaction activity in lower-performing cities through targeted promotions and localized marketing efforts.
4.	Create tailored offers and rewards programs for high-spending categories such as luxury, Bills and Travels. Monitor spending patterns to identify emerging trends and opportunities for revenue growth.
5.	Investigate the underlying causes of declining revenue during May, Nov, Apr, Jun, Feb and Sep months. Monitor revenue trends proactively to mitigate future declines and improve business stability.
6.	Monitor cash flow trends regularly to identify potential liquidity risks. Analyze withdrawal patterns to understand customer behavior and reduce periods of sustained cash outflows.



## 10. Project Conclusion

This project showcases how Power BI can be utilized to convert financial and customer data into actionable business insights. By leveraging data transformation, DAX measures, interactive visualizations, and analytical techniques, the project uncovers key metrics and the resulting dashboard offers a comprehensive view of business performance, enabling informed and data-driven decision-making. The business should prioritize customer retention, expand digital banking adoption, enhance engagement in lower-performing regions, and optimize high-value spending categories while closely monitoring revenue growth and cash flow trends to ensure sustainable financial performance.
