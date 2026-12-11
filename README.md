# E-Commerce-Retail-Transaction 
The E-Commerce Retail Sales Analysis project focuses on analysing retail transaction data to understand sales performance, customer purchasing behaviour, product demand and business trends.  
E-Commerce Data Preprocessing 
## 1. Overview
  Preprocessing steps applied to the E-Commerce Retail Transactions dataset .
### Data Source: Kaggle - E-Commerce Retail Transactions Dataset
### Columns in raw file :   Order_ID ,Customer_ID, Customer_Name, Order_Date, Product_Category, Product_Name, Quantity, Unit_Price, Discount_Percent, Payment_Method, Shipping_City, Country, Customer_Rating.

| Item | Raw File | Cleaned File |
| --- | --- | --- |
| File Name | ecommerce_retail_transactions_raw.csv | E-Commerce_Cleaned.xlsx |
| Rows | 12,180 | 12,000 |
| Columns | 13 | 14 (Total Price Added) |
| Duplicate Rows | 180 | 0 |
| Date Column | mixed text formats | proper date values |
## 2. Issues Found in the Raw Data
| Issue Found | Column | Details |
| --- | --- | --- |
| Duplicate rows | Order_ID and all columns | 180 duplicate rows found |
| Mixed date formats | Order_Date | 03/04/2026, 10-15-2024, 17-Jun-24 |
| Inconsistent spellings | Payment_Method | COD, cod, Cash on Delivery |
| Inconsistent names and codes | Country | USA, US, United States |
| Missing values | Discount_Percent | blank values |
| Missing values | Shipping_City | blank  |
| Missing values | Customer_Rating | blank / No rating |
| Invalid values | Quantity | 0, negative |
| Column naming | All columns | spaces, small / capital mix |

## Preprocessing Steps
1. **Removed duplicates:** 180 exact duplicate rows removed. Every Order ID is now unique.
2. **Standardised dates:** all Order_Date values converted to a proper date format (2024-01-01 to 2026-12-06).
3. **Standardised Payment Method:** 20 spellings reduced to 6 values (Cash on Delivery, Credit Card, Debit Card, Net Banking, PayPal, UPI).
4. **Standardised Country:** 24 variants reduced to 7 country names (Australia, Canada, Germany, India, United Arab Emirates, United Kingdom, United States).
5. **Handled missing values:**
   - Discount_Percent: filled with 0
   - Shipping_City: filled with "Unknown"
   - Customer_Rating: filled with "No rating"
6. **Fixed invalid quantities:** rows with negative Quantity removed (cleaned range is 1 to 5).
7. **Renamed columns:** for example Order_ID became Order ID and Discount_Percent became Discount %.
8. **Added Total Price $:** `Unit Price $ x Quantity x (1 - Discount % / 100)`, checked against all 12,000 rows.

## Validation
| Check | Result |
|---|---|
| Duplicate rows | 0 |
| Duplicate Order IDs | 0 |
| Negative or zero quantity | 0 |
| Payment methods | 6 consistent values |
| Countries | 7 consistent values |
| Total Price $ formula check | 0 mismatches |


## Tools Used
Microsoft Excel
