  # Mainflow Test

---

# Question 1: Handling Missing Values in the “Age” Column

When 15% of the values in the **Age** column are missing I would first determine whether the age is important for the insights we want from the data set or not.

## Approach:
- If the data is symmetric I would replace the missing values with mean/average age.
- If the data is skewed or contains outliers I would replace the missing values with the median age.
- If age is not a critical variable removing rows with missing values could be done but with caution.
- I won't consider dropping rows when I have a small dataset as it could affect the overall precision of the insights.
 
## How will I do this
Here I will be using *pandas* which is a python library to implement the filling of missing values
- To check whether the data contains any missing this is the syntax `df['Age'].isnull().sum()`
- To replace it with *mean* value `df['Age'].fillna(df['Age'].mean(), inplace=True)`
- To replace it with *median* value`df['Age'].fillna(df['Age'].median(), inplace=True)`
- To drop the rows `df = df.dropna(subset=['Age'])`
## Reasoning:
This ensures minimal bias while preserving as much information as possible and it leads to more reliable demographic analysis.

---

# Question 2: Identifying Products Frequently Purchased Together

To identify products that are often purchased together I would perform **Market Basket Analysis** to study what items customers put into their “basket” during a purchase and finds frequent combinations.

## Techniques and Tools:
- Algorithms such as **Apriori** or **FP-Growth** are useful as they scan transaction data, find frequent item combinations and then generate association rules

- This analysis evaluates relationships using metrics such as support, confidence and lift to ensure the associations are frequent, strong and meaningful.


## Tools:
- Python libraries such as `mlxtend` and `pandas` 
- SQL for basic co-occurrence analysis
- Visualization tools such as matplotlib for interpreting results

## Reasoning:
This analysis is widely used in recommendation systems, cross-selling strategies and retail optimization.

---

# Question 3: Difference Between a Bar Chart and a Histogram

## Bar Chart:
- It is used for **categorical data** 
- Each bar represents a category
- Bars are separate they have gap in between them
- Example: Number of customers per city

## Histogram:
- Used for **continuous numerical data**
- Data is grouped into ranges (bins)
- Bars touch each other
- Example: Distribution of customer ages

## Insight:
A bar chart compares discrete categories while a histogram shows how data is distributed over a continuous range. The choice depends on the nature of the data.

---

# Question 4: SQL Query for Customers from New York Spending More Than $500 in January

To solve this problem, we need to:
- Filter customers who are from **New York**
- Consider only transactions made in **January**
- Calculate the **total spending per customer**
- Select customers who spent **more than $500**
- Order the results by **highest to lowest spending**

```sql
SELECT customer_id, SUM(amount) AS total_spent
FROM transactions
WHERE city = 'New York'
  AND transaction_date BETWEEN '2024-01-01' AND '2024-01-31'
GROUP BY customer_id
HAVING SUM(amount) > 500
ORDER BY total_spent DESC;
```
---
# Question 5: Increase in Page Load Time with More Than 100 Active Users

When page load times increase significantly after more than 100 users are active it usually indicates a performance bottleneck in the system.

## Possible Reasons:
1. **Server Resource Limitations**  
   The server may reach its CPU, memory or bandwidth limits when handling many simultaneous user requests.

2. **Database Bottlenecks**  
   A high number of concurrent database queries can slow down response times especially if the queries are not optimized or the database lacks proper indexing.

3. **Inefficient Application Logic**  
   The application may not be optimized for high traffic, such as missing caching mechanisms, inefficient algorithms, or synchronous operations that block execution.

## How I Would Investigate Further:
- Monitor server performance metrics like CPU usage, memory consumption and network traffic.
- Analyze database query performance and check for slow or heavy queries.
- Perform load and stress testing using tools such as JMeter or Locust to simulate high traffic.
- Review application logs to identify errors or performance bottlenecks.

## Reasoning:
By systematically monitoring and testing each component of the system, the root cause of the performance issue can be identified and addressed to improve scalability and user experience.

---
