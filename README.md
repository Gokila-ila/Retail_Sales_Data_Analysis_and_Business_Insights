# Retail Sales Data Analysis and Business Insights

An end-to-end data analytics project that uses **Python** for data cleaning and exploratory analysis and **Power BI** for interactive dashboards, to understand retail sales performance, customer behaviour and product trends.

## 1. Project Overview

This project focuses on analyzing retail sales data to understand sales performance, customer purchasing behavior, product trends, and business insights. Python is used for data cleaning, preprocessing, and exploratory data analysis (EDA), while Power BI is used to create interactive dashboards and visualizations.

## 2. Project Objective

     To analyze retail sales performance.

     To identify top-performing products and categories.

     To understand customer purchasing patterns.

     To identify sales trends and business opportunities.

     To provide meaningful insights for better business decisions.

## 3. Domain

    Retail / Sales Analytics
    Focus areas: sales performance, customer behaviour, product performance and regional analysis.

## 4. Dataset Information
- **Source:** Hugging Face (the CSV file is hosted in this repository): [Raw dataset](https://raw.githubusercontent.com/Gokila-ila/Retail_Sales_Data_Analysis_and_Business_Insights/refs/heads/main/Retail%20Sales%20Data%20Analysis%20and%20Business%20Insights_Raw_Dataset.csv)
- **Size:** 15,786 rows × 29 columns.
- **Period:** orders placed between 2023 and 2025.
- **Content:** sales transactions, customers, products, quantities, prices, discounts, order status, delivery and payment details.
- **Raw data quality:** 22,982 missing cells; no fully duplicate rows; 87 repeated Transaction IDs.

**Dataset columns / features**


     The project uses a Retail Sales dataset containing information about sales transactions, customers, products, quantities, prices, and order details.
           Dataset Column/features Description:
                   Transaction ID-Unique identification number of each Transaction
                   Order_Date-Date on which the customer placed the order
                   Customer Id -Unique identification number of the customer
                   Customer_Name-Name of the customer
                   Gender-Gender of the costomer
                   Age-Age of the customer
                   Email-Customer's email address
                   Phone-Customer's contact number
                   City-City where the customer is located
                   State-State where the customer is located
                   store_id-Unique identification of the store
                   Product_id-Unique identification of the product
                   Product_name-Name of the purchased product
                   Category-Category of the purchased product
                   Brand-Brand of the purchased product
                   Quantity-Number of units purchased
                   Unit_price-Price of one unit of the product
                   Discount_pct-Discount percentage applied to the purchase
                   Total_amount-Total transaction amount after discount
                   Order_status-Current status of the order
                   Delivery_date-Date on which the order was delivered
                   Rating-Customer rating given for the purchase
                   Payment-Payment method used by the customer
                   Month-Month in which the transaction occurred
                   Season-Season associated with the transaction
                   Order_year-Year in which the order was placed
                   Day_name-Name of the day on which the order was placed
                   Day_type-Indicates whether the order was placed on a weekday or weekend
                   Age_group-Customer age classification into different groups.

## 5. Tools and Technologies Used
- **Python** – data cleaning, preprocessing, exploratory data analysis and visualization.
- **Google Colab** – writing and running the Python code in notebooks.
- **Pandas** – data manipulation, group-by summaries and analysis.
- **NumPy** – numerical operations.
- **Matplotlib** – chart setup and the monthly sales line chart.
- **Seaborn** – statistical charts (histogram, count plot, box plot, bar plot, scatter plot, heatmap).
- **Power BI** – interactive dashboard creation and data visualization.

## 6. Project Workflow

1. **Dataset collection** – loaded the raw CSV (15,786 rows × 29 columns) into Pandas.
2. **Initial EDA** – checked head, tail, shape, data types, summary statistics, missing values and duplicates.
3. **Data cleaning** – handled missing values, duplicate checks and unusable rows.
4. **Data preprocessing** – converted data types, renamed columns and created new fields such as age group.
5. **EDA and visualization** – univariate, bivariate and multivariate analysis with 11 charts and group-by summaries.
6. **Power BI dashboard development** – built interactive dashboards from the cleaned dataset.
7. **Business insights and conclusion** – summarised findings and recommendations.


## 7. Data Cleaning and Preprocessing

   
**Identifying missing values**

- 22,982 missing cells were found across the dataset.
- Highest gaps: Phone (17.1%), Rating (15.6%), Order Date (11.6%), Email (10.7%), Delivery Date (10.5%), Brand (9.1%) and Age (7.2%).

**Handling null values**

- Age filled with the mean (rounded to 44).
- Rating, Discount %, Quantity and Total Amount filled with the median.
- Brand, Payment method, City and State filled with the most frequent value (mode).
- Phone, Email, Customer Name, Store ID and Transaction ID filled with "Unknown".
- Missing Order Date estimated as Delivery Date − 5 days, and missing Delivery Date as Order Date + 6 days.
- 188 rows with both dates missing were removed, leaving **15,598 rows**.

**Checking duplicate records**

- No fully duplicate rows were found.
- 87 repeated Transaction IDs were identified during the check.

**Correcting data types**

- Order_Date and Delivery_Date converted to datetime format (dd-mm-yyyy).

**Handling inconsistent values and preparing data for analysis**

- Column names renamed to a consistent style (for example `total_amount` → `Total_Sales_Amount`, `payment` → `Payment_Method`).
- New fields created: Age_Group (18-25, 26-35, 36-50, 51+), plus month, year and day extracted from Order_Date.
- Cleaned dataset exported as `Cleaned_Dataset.csv` and used for the Power BI dashboards.


## 8. Exploratory Data Analysis (EDA)

- **Univariate analysis:** customer age distribution (histogram), transactions by product category (count plot), total sales amount (box plot).
- **Bivariate analysis:** product category vs total sales (bar plot), payment method usage (count plot), quantity vs total amount (scatter plot), monthly sales trend (line plot).
- **Multivariate analysis:** correlation heatmap of numerical features, sales by state and product category (grouped bar chart).
- **Group-by analysis:** category-wise, state-wise, year-wise, order-status and top 10 product summaries.
- Every chart is followed by an interpretation and a business insight.


## 9. Key Insights
Total sales across 15,598 transactions: **about 58.59 million** (in the dataset's currency units).

**Category performance**

| Category | Total sales (million) | Share of sales |
| --- | --- | --- |
| Electronics | 36.53 | 62.3% |
| Home & Kitchen | 7.06 | 12.1% |
| Sports | 5.79 | 9.9% |
| Clothing | 5.65 | 9.6% |
| Beauty | 2.15 | 3.7% |
| Grocery | 1.41 | 2.4% |

- Units sold are similar across categories (4,732 to 5,225), so the gap in revenue comes from price: the average Electronics sale is about 13,852 versus about 535 for Grocery.
- LED TV 43in (19.31 million) and Smartphone (11.59 million) together make up 52.7% of all sales. Next are Smartwatch, Mixer Grinder and Dinner Set.

**Regional performance**

- Madhya Pradesh (7.79 million) and Maharashtra (7.32 million) are the top states, together about 25.8% of sales.
- West Bengal, Rajasthan and Telangana follow; West Bengal has the highest average sale per transaction (about 4,477).
- Uttar Pradesh (3.45 million) has the lowest sales.

**Sales trend**

- 2023: 20.99 million (5,292 transactions); 2024: 18.49 million (5,119); 2025: 19.12 million (5,185).
- Sales fell about 11.9% in 2024 and recovered about 3.4% in 2025.

**Order status**

- Delivered: 10,798 orders (69.2%); Shipped: 1,286 (8.2%); Pending: 1,084 (6.9%).
- Cancelled: 1,352 (8.7%) and Returned: 1,078 (6.9%) together make up 15.6% of orders and about 16.1% of sales value.

**Customers and payments**

- Customers are almost evenly split between female (7,842) and male (7,664), with 92 in the other category.
- UPI is the most frequently used payment method.

**Business takeaways**

- Focus stock planning and promotions on Electronics, especially LED TVs and smartphones.
- Look into the reasons behind cancellations and returns to protect revenue.
- Study the 2024 sales dip and the strong states to plan regional campaigns.

## 10. Project Outcome

- A cleaned, analysis-ready retail dataset of 15,598 transactions.
- 11 EDA charts, group-by summaries and interactive Power BI dashboards that show sales performance, customer behaviour and product trends.
- Clear, data-backed insights on top categories, products, states, yearly trends and order completion that support better business decisions.
- Demonstrates the full analytics workflow with Python and Power BI: data cleaning, EDA, visualization, dashboarding and reporting.



## 11. Author

**Gokila A** – Entry-level Data Analyst

- GitHub: [github.com/Gokila-ila](https://github.com/Gokila-ila)
- LinkedIn: [linkedin.com/in/gokila-a-dataanalyst](https://linkedin.com/in/gokila-a-dataanalyst)

