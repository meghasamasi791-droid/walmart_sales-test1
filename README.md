1. Set Up the Environment
Tools Used: Visual Studio Code (VS Code), Python, SQL (MySQL and PostgreSQL)
Goal: Create a structured workspace within VS Code and organize project folders for smooth development and data handling.
2. Set Up Kaggle API
API Setup: Obtain your Kaggle API token from Kaggle by navigating to your profile settings and downloading the JSON file.
Configure Kaggle:
Place the downloaded kaggle.json file in your local .kaggle folder.
Use the command kaggle datasets download -d <dataset-path> to pull datasets directly into your project.
3. Download Walmart Sales Data
Data Source: Use the Kaggle API to download the Walmart sales datasets from Kaggle.
Dataset Link: Walmart Sales Dataset
Storage: Save the data in the data/ folder for easy reference and access.
4. Install Required Libraries and Load Data
Libraries: Install necessary Python libraries using:
pip install pandas numpy sqlalchemy mysql-connector-python psycopg2
Loading Data: Read the data into a Pandas DataFrame for initial analysis and transformations.
5. Explore the Data
Goal: Conduct an initial data exploration to understand data distribution, check column names, types, and identify potential issues.
Analysis: Use functions like .info(), .describe(), and .head() to get a quick overview of the data structure and statistics.
6. Data Cleaning
Remove Duplicates: Identify and remove duplicate entries to avoid skewed results.
Handle Missing Values: Drop rows or columns with missing values if they are insignificant; fill values where essential.
Fix Data Types: Ensure all columns have consistent data types (e.g., dates as datetime, prices as float).
Currency Formatting: Use .replace() to handle and format currency values for analysis.
Validation: Check for any remaining inconsistencies and verify the cleaned data.
7. Feature Engineering
Create New Columns: Calculate the Total Amount for each transaction by multiplying unit_price by quantity and adding this as a new column.
Enhance Dataset: Adding this calculated field will streamline further SQL analysis and aggregation tasks.
8. Load Data into MySQL and PostgreSQL
Set Up Connections: Connect to MySQL and PostgreSQL using sqlalchemy and load the cleaned data into each database.
Table Creation: Set up tables in both MySQL and PostgreSQL using Python SQLAlchemy to automate table creation and data insertion.
Verification: Run initial SQL queries to confirm that the data has been loaded accurately.
9. SQL Analysis: Complex Queries and Business Problem Solving
Business Problem-Solving: Write and execute complex SQL queries to answer critical business questions, such as:
Revenue trends across branches and categories.
Identifying best-selling product categories.
Sales performance by time, city, and payment method.
Analyzing peak sales periods and customer buying patterns.
Profit margin analysis by branch and category.
Documentation: Keep clear notes of each query's objective, approach, and results.
10. Project Publishing and Documentation
Documentation: Maintain well-structured documentation of the entire process in Markdown or a Jupyter Notebook.
Project Publishing: Publish the completed project on GitHub or any other version control platform, including:
The README.md file (this document).
Jupyter Notebooks (if applicable).
SQL query scripts.
Data files (if possible) or steps to access them.
Requirements
Python 3.8+
SQL Databases: MySQL, PostgreSQL
Python Libraries:
pandas, numpy, sqlalchemy, mysql-connector-python, psycopg2
Kaggle API Key (for data downloading)
Getting Started
Clone the repository:
git clone <repo-url>
Install Python libraries:
pip install -r requirements.txt
Set up your Kaggle API, download the data, and follow the steps to load and analyze.
Project Structure
|-- data/                     # Raw data and transformed data
|-- sql_queries/              # SQL scripts for analysis and queries
|-- notebooks/                # Jupyter notebooks for Python analysis
|-- README.md                 # Project documentation
|-- requirements.txt          # List of required Python libraries
|-- main.py                   # Main script for loading, cleaning, and processing data
Results and Insights
This section will include your analysis findings:

Sales Insights: Key categories, branches with highest sales, and preferred payment methods.
Profitability: Insights into the most profitable product categories and locations.
Customer Behavior: Trends in ratings, payment preferences, and peak shopping hours.
Future Enhancements
Possible extensions to this project:
SQL Queries
SELECT * FROM walmart ;
-- Count the total number of transactions
SELECT COUNT(*) FROM walmart;
-- Count the number of distinct payment methods
SELECT DISTINCT payment_method FROM walmart;
-- Count the total number of transactions by payment method
SELECT
    payment_method,
    COUNT(*) AS total_transactions
FROM walmart
GROUP BY payment_method;
-- Count the number of distinct branches
SELECT COUNT(DISTINCT branch) FROM walmart;
-- Count the number of transactions by branch
SELECT MAX(quantity) AS max_quantity FROM walmart;
SELECT MIN(quantity) AS min_quantity FROM walmart; 

--Business problems
-- 1. Find different payment method and number of transaction,number of qty sold?
SELECT
    payment_method,
    COUNT(*) AS total_transactions,
    SUM(quantity) AS total_quantity_sold
FROM walmart
GROUP BY payment_method;

-- 2.Identify the highest -rated category in each branch ,displaying the branch ,category, average rating.
WITH avg_ratings AS (
    SELECT
        branch,
        category,
        AVG(rating) AS average_rating
    FROM walmart
    GROUP BY branch, category
)
SELECT
    branch,
    category,
    average_rating,
    RANK() OVER (PARTITION BY branch ORDER BY average_rating DESC) AS rating_rank
FROM avg_ratings
ORDER BY branch, rating_rank;

--3. Identify the busiest day for each branch based on the number of transaction .
WITH daily_transactions AS (
    SELECT
        branch,
        TO_DATE(date, 'DD/MM/YY') AS transaction_day,
        COUNT(*) AS total_transactions
    FROM walmart
    GROUP BY branch, TO_DATE(date, 'DD/MM/YY')
)
SELECT
    branch,
    transaction_day,
    total_transactions,
    RANK() OVER (PARTITION BY branch ORDER BY total_transactions DESC) AS transaction_rank
FROM daily_transactions
ORDER BY branch, transaction_rank;

-- 4. Calculate the total quantity of item sold per payment method .list payment method and total quantity .
SELECT
    payment_method,
    SUM(quantity) AS total_quantity_sold
FROM walmart
GROUP BY payment_method;

--5. Determine the average ,minimum and maximum rating of products for each city .
----list the city ,average rating ,minimum rating and maximum rating .
SELECT
    city,
    category,
    AVG(rating) AS average_rating,
    MIN(rating) AS minimum_rating,
    MAX(rating) AS maximum_rating
FROM walmart
GROUP BY city, category;

-- 6. Calculate the total profit for each category by considering total profit as (unit price  * quantity * profit margin).list category and total profit ,ordered from highest to lowest profit .
SELECT
    category,
    SUM(unit_price * quantity * profit_margin) AS total_profit
FROM walmart
GROUP BY category
ORDER BY total_profit DESC;

--7. Determine the most common payment method for each branch .Display branch and each preferred payment method .
WITH payment_counts AS (
    SELECT
        branch,
        payment_method,
        COUNT(*) AS transaction_count
    FROM walmart
    GROUP BY branch, payment_method
),
ranked_payments AS (
    SELECT
        branch,
        payment_method,
        transaction_count,
        ROW_NUMBER() OVER (PARTITION BY branch ORDER BY transaction_count DESC) AS rn
    FROM payment_counts
)
SELECT
    branch,
    payment_method,
    transaction_count
FROM ranked_payments
WHERE rn = 1;

-- 8.Categories sales into 3 group  MORNING ,AFTERNOON AND EVENING based on the time of transaction .Display category and total sales for each group .
--Find out which of the shift and number of invoices .
WITH sales_shifts AS (
    SELECT
        category,
        SUM(CASE
            WHEN CAST(time AS TIME) BETWEEN TIME '06:00:00' AND TIME '11:59:59' THEN total
            ELSE 0
        END) AS morning_sales,
        SUM(CASE
            WHEN CAST(time AS TIME) BETWEEN TIME '12:00:00' AND TIME '17:59:59' THEN total
            ELSE 0
        END) AS afternoon_sales,
        SUM(CASE
            WHEN CAST(time AS TIME) BETWEEN TIME '18:00:00' AND TIME '23:59:59' THEN total
            ELSE 0
        END) AS evening_sales
    FROM walmart
    GROUP BY category
)
SELECT
    category,
    morning_sales,
    afternoon_sales,
    evening_sales
FROM sales_shifts;

-- 9. Identify 5 branches with the highest decrease ratio in
-- revenue compare to last year(current year 2023and last year 2022).
WITH yearly_revenue AS (
    SELECT
        branch,
        EXTRACT(YEAR FROM TO_DATE(date, 'DD/MM/YY')) AS year,
        SUM(unit_price * quantity) AS total_revenue
    FROM walmart
    GROUP BY branch, EXTRACT(YEAR FROM TO_DATE(date, 'DD/MM/YY'))
) AS yearly_revenue
SELECT
    current.branch,
    (current.total_revenue - COALESCE(previous.total_revenue, 0)) / NULLIF(previous.total_revenue, 0) AS decrease_ratio
FROM yearly_revenue current
LEFT JOIN yearly_revenue previous ON current.branch = previous.branch AND previous.year = 2022
WHERE current.year = 2023
ORDER BY decrease_ratio DESC
LIMIT 5;



Acknowledgments
Data Source: Kaggle’s Walmart Sales Dataset
Inspiration: Walmart’s business case studies on sales and supply chain optimization.
