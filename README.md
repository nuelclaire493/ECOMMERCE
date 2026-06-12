# E-Commerce Sales Analysis
Power BI Project | Retail Sales Data | From Raw Data to Business Insights

## Table Of Contents
* [Project overview](#project-overview)
* [Tools & Technologies](#tools--technologies) 
* [Dataset overview](#dataset-overview)
* [Data cleaning process](#data-cleaning-process)
* [Key Questions](#key-questions)
* [Power BI dashboard](#power-bi-dashboard)
* [Key Insights](#key-insights)
* [Recommendations](#recommendations)
* [Conclusion](#consulsions)


### Project Overview
An E-Commerce company needed to analyze its sales performance across the year to identify trends, how sales were made. The goal was to create an interactive dashboard that allows easy exploration of data to drive business decisions.

### Tools and  Technologies
* Power query for cleaning the data
* Power Bi for data visualization

### Dataset Overview
Columns:
OrderID, OrderDate, CustomerID, CustomerName, Country, State, ProductID, Category, ProductName, Quantity, UnitPrice, CostPrice, TotalPrice, TotalCost, Profit, PaymentMethod, Age, Gender, Generation

Sample Preview

| OrderID | OrderDate | CustomerID | CustomerName | Country | State|
|---------|-----------|------------|--------------|----------|-----|
| 100033 | 06/16/2024 | 2134 | Nicholas Flores | USA | New York |
| 100097 | 06/26/2024 | 2358 | Mark King | Canada | British Columbia |

### Data Cleaning Processes:
* This data was imported into power query for cleaning. 
* Firstly, I removed the duplicates. 
* Seperated the country-state column and turning it to two columns “Country” and “State” columns.
* Filled in the “Null” in the quantity, cost price, unit price with their average.
* Created another column using the “Custom Column” and calculated for the cost price and total price.
* In the Payment method column, I fill in the rows with the appropriate format.
* Created another Column using the conditional column for segmentation and I named it “Generation”.
* Lastly, I fixed the columns in their appropriate format.
* Then I applied the “Close & Apply” and loaded it back to Power Bi.

### Key Questions:
* What is the trend of sales over the past year?
* Which country is our biggest sales market?
* Which category drives the most sales?
* Which generation is driving sales growth?
* Which payment method drives the most sales?

### Power BI dashboard
#### Charts
* Payment method contributing to sales
* Generation contributing to sales
* Monthly sales trend
* Product category generating sales
* Country generating sales

#### Slicers
  * Generation
  * Months
  * Category
  * Country
  * Year

#### Key Performance Indicators
* Total Sales
* Average Age
* Total Profit
* Quantities Sold
  
<img width="982" height="544" alt="E COMMERCE GITHUB" src="https://github.com/user-attachments/assets/2dc1de8e-19ed-42f7-b000-bfb990ae411c" />

### Key Insight
* Sales started in 2023 ( $575,579) and increased in 2024 (2,250,834) but later reduced in 2025 ($1,589,819). High sales was mostly recorded in 2024 with March and May ($218,292 & $214,629 respectively) contributing to the high sales made in that year. 
* Nigeria recorded the highest sales ($1,196,399) followed by Canada ($1,077,362) with USA ($1,063,317) making the least sales.
* Sales was mostly made in the "Clothing" Category ($950,266) followed by the "Beauty" category ($896,983) while the "Electronic" category ($822,199) made the least sales.
* Millennials drive the highest sales volume and percentage, making them the most valuable segment followed by the Gen X.  Boomers and Gen Z has the smallest share indicating either lower purchasing power or less engagement with the current offering.
* Cash on delivery and credit card drives the biggest shares on sales (51.24%) indicating which payment method customers preferred using, while debit card and bank transfer made the least share (24.07%) .Profit made from sales in 2023,2024,and 2025 are $115,523, $452,245 and $319,878 respectively.
* In 2024, Nigeria made a total quantity sold of 2425goods, profit of $136,815 with "Beauty" category contributing to the highest profit of $29,421.

 ### Recommendation
* Sales promotion like end of month clearance sales, mid month flash sales ,early bird discounts should be introduced in order to boost monthly sales.
* More goods should be supplied to Nigeria while advertising strategies like referral programs, content marketing, influencer marketing, referral bonus should be introduced to the less sales performing countries like U.S.A.
* More of clothing and beauty products should always be made available for customers while the production of electronic products should be reduced . sales promotion like advertising, free installation, discounts, free coupons, should be introduced to the less performing categories products like electronics.
* Focus marketing spending on Millennial and Gen X, tailor messaging and channels that resonate with these age group to protect and grow their share. Boost Gen Z and Boomers engagement with digital campaigns, trendy products for the age group, or influencer partnership to lift their contribution.
* Offer discounts or loyalty points for bank transfer and debit card transactions to leverage the dominant segment. Improve logistics and communication for cash on delivery to retain its strong market share. Run targeted campaigns for paypal or bank transfer to grow the smaller segment.

### Conclusion
This projects highlight my ability to attend to business problems, providing strong actionable insight and recommendation by leveraging slicers, interactive visuals, exploring sales data effortlessly leading to better business decisions.

### Dataset Source
[Download Here](https://github.com)
