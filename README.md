# module-end-assignment-sql-E-Commerce-Customer-Churn-Analysis
module end assignment sql E-Commerce Customer Churn Analysis
select * from customer_churn;

 
SET SQL_SAFE_UPDATES = 0;

# WarehouseToHome
SELECT ROUND(AVG(WarehouseToHome)) INTO @avg_wth FROM customer_churn;
UPDATE customer_churn 
SET WarehouseToHome = @avg_wth 
WHERE WarehouseToHome IS NULL;

-- 2. HourSpendOnApp
SELECT ROUND(AVG(HourSpendOnApp)) INTO @avg_hour FROM customer_churn;
UPDATE customer_churn 
SET HourSpendOnApp = @avg_hour 
WHERE HourSpendOnApp IS NULL;

-- 3. OrderAmountHikeFromlastYear
SELECT ROUND(AVG(OrderAmountHikeFromlastYear)) INTO @avg_hike FROM customer_churn;
UPDATE customer_churn 
SET OrderAmountHikeFromlastYear = @avg_hike 
WHERE OrderAmountHikeFromlastYear IS NULL;

# DaySinceLastOrder
SELECT ROUND(AVG(DaySinceLastOrder)) INTO @avg_days FROM customer_churn;
UPDATE customer_churn 
SET DaySinceLastOrder = @avg_days 
WHERE DaySinceLastOrder IS NULL;
# Tenure
SELECT Tenure INTO @mode_tenure 
FROM customer_churn 
WHERE Tenure IS NOT NULL 
GROUP BY Tenure 
ORDER BY COUNT(*) DESC 
LIMIT 1;

UPDATE customer_churn 
SET Tenure = @mode_tenure 
WHERE Tenure IS NULL;


SELECT CouponUsed INTO @mode_coupon 
FROM customer_churn 
WHERE CouponUsed IS NOT NULL 
GROUP BY CouponUsed 
ORDER BY COUNT(*) DESC 
LIMIT 1;

UPDATE customer_churn 
SET CouponUsed = @mode_coupon 
WHERE CouponUsed IS NULL;

#OrderCount
SELECT OrderCount INTO @mode_order 
FROM customer_churn 
WHERE OrderCount IS NOT NULL 
GROUP BY OrderCount 
ORDER BY COUNT(*) DESC 
LIMIT 1;

UPDATE customer_churn 
SET OrderCount = @mode_order 
WHERE OrderCount IS NULL;
select * from customer_churn ;
DELETE FROM customer_churn 
WHERE WarehouseToHome > 100;
SELECT 
    SUM(CASE WHEN WarehouseToHome IS NULL THEN 1 ELSE 0 END) AS null_wth,
    SUM(CASE WHEN HourSpendOnApp IS NULL THEN 1 ELSE 0 END) AS null_hour,
    SUM(CASE WHEN OrderAmountHikeFromlastYear IS NULL THEN 1 ELSE 0 END) AS null_hike,
    SUM(CASE WHEN DaySinceLastOrder IS NULL THEN 1 ELSE 0 END) AS null_days,
    SUM(CASE WHEN Tenure IS NULL THEN 1 ELSE 0 END) AS null_tenure,
    SUM(CASE WHEN CouponUsed IS NULL THEN 1 ELSE 0 END) AS null_coupon,
    SUM(CASE WHEN OrderCount IS NULL THEN 1 ELSE 0 END) AS null_order,
    MAX(WarehouseToHome) AS max_wth
FROM customer_churn;

#Update PreferredLoginDevice
UPDATE customer_churn 
SET PreferredLoginDevice = 'Mobile Phone' 
WHERE PreferredLoginDevice = 'Phone';

# Update PreferedOrderCat (note the single 'r' in PreferedOrderCat)
UPDATE customer_churn 
SET PreferedOrderCat = 'Mobile Phone' 
WHERE PreferedOrderCat = 'Mobile';

#Replace COD with Cash on Delivery
UPDATE customer_churn 
SET PreferredPaymentMode = 'Cash on Delivery' 
WHERE PreferredPaymentMode = 'COD';

# replace cc with credit card
UPDATE customer_churn 
SET PreferredPaymentMode = 'Credit Card' 
WHERE PreferredPaymentMode = 'CC';


#Column Renaming:
ALTER TABLE customer_churn 
RENAME COLUMN PreferedOrderCat TO PreferredOrderCat;

#Creating New Columns:
ALTER TABLE customer_churn 
RENAME COLUMN HourSpendOnApp TO HoursSpentOnApp;
ALTER TABLE customer_churn 
ADD COLUMN ComplaintReceived VARCHAR(10),
ADD COLUMN ChurnStatus VARCHAR(10);

SELECT
    CASE WHEN Churn = 1 THEN 'Churned' ELSE 'Active' END AS customer_status,
    COUNT(*) AS customer_count
FROM customer_churn
GROUP BY Churn;

SELECT
    AVG(Tenure) AS avg_tenure,
    SUM(CashbackAmount) AS total_cashback
FROM customer_churn
WHERE Churn = 1;

USE ecomm;
DESCRIBE customer_churn;
USE ecomm;

SELECT
    CASE WHEN Churn = 1 THEN 'Churned' ELSE 'Active' END AS customer_status,
    COUNT(*) AS customer_count
FROM customer_churn
GROUP BY Churn;

SELECT
    AVG(Tenure) AS avg_tenure,
    SUM(CashbackAmount) AS total_cashback
FROM customer_churn
WHERE Churn = 1;

UPDATE customer_churn 
SET ComplaintReceived = CASE 
    WHEN Complain = 1 THEN 'Yes'
    ELSE 'No'
END;


UPDATE customer_churn 
SET ChurnStatus = CASE 
    WHEN Churn = 1 THEN 'Churned'
    ELSE 'Active'
END;

#Column Dropping
ALTER TABLE customer_churn 
DROP COLUMN Churn,
DROP COLUMN Complain;

USE ecomm;
DESCRIBE customer_churn;
USE ecomm;

SELECT
    CASE WHEN Churn = 1 THEN 'Churned' ELSE 'Active' END AS customer_status,
    COUNT(*) AS customer_count
FROM customer_churn
GROUP BY Churn;

SELECT
    AVG(Tenure) AS avg_tenure,
    SUM(CashbackAmount) AS total_cashback
FROM customer_churn
WHERE Churn = 1;

USE ecomm;
DESCRIBE customer_churn;
USE ecomm;

USE ecomm;

-- Step 0: Verify the exact text values stored in these columns
SELECT DISTINCT ChurnStatus FROM customer_churn;
SELECT DISTINCT ComplaintReceived FROM customer_churn;

# count of churned and active customers
SELECT ChurnStatus, COUNT(*) AS customer_count
FROM customer_churn
GROUP BY ChurnStatus;

# Average tenure and total cashback of churned customers
SELECT AVG(Tenure) AS avg_tenure, SUM(CashbackAmount) AS total_cashback
FROM customer_churn
WHERE ChurnStatus IN ('Churned', '1', 'Yes');

# Percentage of churned customers who complained
SELECT
    ROUND(
        100.0 * SUM(CASE WHEN ComplaintReceived IN ('Yes', '1', 'True') THEN 1 ELSE 0 END) / COUNT(*),
        2
    ) AS pct_churned_complained
FROM customer_churn
WHERE ChurnStatus IN ('Churned', '1', 'Yes');

# City tier with highest churned customers (Laptop & Accessory)
SELECT CityTier, COUNT(*) AS churned_customers
FROM customer_churn
WHERE ChurnStatus IN ('Churned', '1', 'Yes')
  AND PreferedOrderCat = 'Laptop & Accessory'
GROUP BY CityTier
ORDER BY churned_customers DESC
LIMIT 1;

# Most preferred payment mode among active customers
SELECT PreferredPaymentMode, COUNT(*) AS customer_count
FROM customer_churn
WHERE ChurnStatus IN ('Active', 'Stayed', '0', 'No')
GROUP BY PreferredPaymentMode
ORDER BY customer_count DESC
LIMIT 1;

# Total order amount hike (Single + Mobile phone)
SELECT SUM(OrderAmountHikeFromlastYear) AS total_order_hike
FROM customer_churn
WHERE MaritalStatus = 'Single'
  AND PreferredLoginDevice IN ('Mobile', 'Mobile Phone');

# Average registered devices for UPI users
SELECT AVG(NumberOfDeviceRegistered) AS avg_devices_registered
FROM customer_churn
WHERE PreferredPaymentMode = 'UPI';

# City tier with highest number of customers
SELECT CityTier, COUNT(*) AS customer_count
FROM customer_churn
GROUP BY CityTier
ORDER BY customer_count DESC
LIMIT 1;

# Gender with highest number of coupons used
SELECT Gender, SUM(CouponUsed) AS total_coupons_used
FROM customer_churn
GROUP BY Gender
ORDER BY total_coupons_used DESC
LIMIT 1;

# Customer count and max hours spent on app per category
SELECT
    PreferedOrderCat,
    COUNT(*) AS customer_count,
    MAX(HoursSpentOnApp) AS max_hours_on_app
FROM customer_churn
GROUP BY PreferedOrderCat
ORDER BY customer_count DESC;

#Total order count (Credit Card + max satisfaction score)
SELECT SUM(OrderCount) AS total_order_count
FROM customer_churn
WHERE PreferredPaymentMode IN ('CC', 'Credit Card')
  AND SatisfactionScore = (SELECT MAX(SatisfactionScore) FROM customer_churn);

# Average satisfaction score of customers who complained
SELECT AVG(SatisfactionScore) AS avg_satisfaction_score
FROM customer_churn
WHERE ComplaintReceived IN ('Yes', '1', 'True');

-- 13. Preferred order categories for customers who used > 5 coupons
SELECT PreferedOrderCat, COUNT(*) AS customer_count
FROM customer_churn
WHERE CouponUsed > 5
GROUP BY PreferedOrderCat
ORDER BY customer_count DESC;

# Top 3 preferred order categories by average cashback
SELECT PreferedOrderCat, AVG(CashbackAmount) AS avg_cashback
FROM customer_churn
GROUP BY PreferedOrderCat
ORDER BY avg_cashback DESC
LIMIT 3;

# Payment modes with avg tenure = 10 and total orders > 500
SELECT
    PreferredPaymentMode,
    AVG(Tenure) AS avg_tenure,
    SUM(OrderCount) AS total_orders
FROM customer_churn
GROUP BY PreferredPaymentMode
HAVING AVG(Tenure) = 10
   AND SUM(OrderCount) > 500;

# Warehouse-to-home distance buckets & churn breakdown
SELECT
    CASE
        WHEN WarehouseToHome <= 5 THEN 'Very Close Distance'
        WHEN WarehouseToHome <= 10 THEN 'Close Distance'
        WHEN WarehouseToHome <= 15 THEN 'Moderate Distance'
        ELSE 'Far Distance'
    END AS distance_category,
    ChurnStatus,
    COUNT(*) AS customer_count
FROM customer_churn
GROUP BY distance_category, ChurnStatus
ORDER BY distance_category, ChurnStatus;

#Married, City Tier 1 customers with orders > overall average
SELECT *
FROM customer_churn
WHERE MaritalStatus = 'Married'
  AND CityTier = 1
  AND OrderCount > (SELECT AVG(OrderCount) FROM customer_churn);

-- 18a. Create customer_returns table & insert first row (add date/refund if you have them)
CREATE TABLE IF NOT EXISTS customer_returns (
    ReturnID INT PRIMARY KEY,
    CustomerID INT,
    ReturnDate DATE,
    RefundAmount DECIMAL(10, 2)
);

INSERT INTO customer_returns (ReturnID, CustomerID, ReturnDate, RefundAmount)
VALUES (1001, 50022, NULL, NULL);


SELECT
    CASE WHEN CAST(Churn AS UNSIGNED) = 1 THEN 'Churned' ELSE 'Active' END AS customer_status,
    COUNT(*) AS customer_count
FROM customer_churn
GROUP BY ChurnStatus;

USE ecomm;

SELECT
    ChurnStatus AS customer_status,
    COUNT(*) AS customer_count
FROM customer_churn
GROUP BY ChurnStatus;

USE ecomm;

ALTER TABLE customer_churn
RENAME COLUMN ChurnStatus TO Churn;
