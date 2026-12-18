# 🛍️ Customer Shopping Behavior Analysis
### End-to-End Data Analytics Project | Python | PostgreSQL | SQL | Power BI

**Analyzing 3,900 customer transactions to uncover shopping patterns, understand customer behavior, and generate actionable business insights.**

---

## 📌 Project Overview

Understanding customer shopping behavior is essential for improving business performance, increasing revenue, and building long-term customer relationships.

This project analyzes a customer shopping dataset containing 3,900 transactions across multiple product categories. The objective is to identify customer spending patterns, evaluate product preferences, understand subscription behavior, and uncover opportunities for business growth.

Using **Python, PostgreSQL, SQL, and Power BI**, this project demonstrates an end-to-end data analytics workflow, from raw data preparation to business intelligence and actionable recommendations.

The project simulates real-world Data Analyst responsibilities, including data cleaning, exploratory data analysis, database integration, SQL-based business analysis, and interactive dashboard development.

### 🎯 Business Objectives

- Analyze customer purchasing and spending patterns.
- Understand revenue contribution across customer demographics.
- Identify top-performing products and product categories.
- Evaluate the relationship between discounts and customer spending.
- Compare subscriber and non-subscriber purchasing behavior.
- Segment customers based on purchase history.
- Identify opportunities to improve customer loyalty and retention.
- Present business insights through an interactive Power BI dashboard.

---

## 📊 Dataset Overview

The project uses a customer shopping behavior dataset containing transactional, demographic, and purchasing information.

| Dataset Information | Details |
|---|---|
| Total Records | 3,900 |
| Total Columns | 18 |
| Missing Values | 37 |
| Missing Value Column | Review Rating |
| Data Type | Customer Transactional Data |

### Key Dataset Attributes

| Category | Features |
|---|---|
| Customer Demographics | Age, Gender, Location, Subscription Status |
| Purchase Details | Item Purchased, Category, Purchase Amount, Season, Size, Color |
| Shopping Behavior | Discount Applied, Promo Code Used, Previous Purchases, Frequency of Purchases |
| Customer Feedback | Review Rating |
| Delivery Information | Shipping Type |

---

## 🛠️ Technology Stack

| Technology | Purpose | Application |
|---|---|---|
| Python | Data Analysis | Data cleaning, transformation, and exploratory analysis |
| Pandas | Data Manipulation | Missing value handling, filtering, grouping, and aggregation |
| NumPy | Numerical Computing | Numerical operations and data processing |
| Jupyter Notebook | Development Environment | Interactive Python coding and analysis |
| PostgreSQL | Database Management | Storing and managing cleaned customer data |
| SQL | Business Analysis | Business queries, aggregations, segmentation, and reporting |
| Power BI | Business Intelligence | Interactive dashboards, KPIs, and visualizations |

### How the Technologies Work Together

- **Python and Pandas:** Inspect, clean, transform, and prepare raw customer data.
- **PostgreSQL:** Store the cleaned dataset in a structured relational database.
- **SQL:** Extract business insights through aggregations, comparisons, customer segmentation, and analytical queries.
- **Power BI:** Convert analytical results into interactive dashboards.
- **Jupyter Notebook:** Execute Python code and document the analytical workflow.

---

## 🔄 End-to-End Project Workflow

### Phase 1: Data Cleaning and Preparation – Python

Python was used to inspect and prepare the raw customer shopping dataset.

**1. Data Loading**
- Imported the CSV dataset using Pandas.
- Examined the dataset dimensions and structure.

**2. Initial Data Exploration**
- Used `df.info()` to inspect column names, data types, and non-null values.
- Used `df.describe()` to understand numerical distributions and summary statistics.
- Identified missing values and data quality issues.

**3. Missing Value Treatment**
- Identified 37 missing values in the `review_rating` column.
- Imputed missing ratings using the median rating of the corresponding product category.
- Validated the cleaned dataset.

**4. Column Standardization**
- Renamed columns into `snake_case` format.
- Improved consistency and readability.

**5. Feature Engineering**

Created additional analytical features:

- `age_group`: Categorized customers into age groups for demographic analysis.
- `purchase_frequency_days`: Created a numerical representation of purchase frequency for further analysis.

**6. Data Consistency**
- Compared `discount_applied` and `promo_code_used` to investigate potential redundancy.
- Dropped `promo_code_used` following the consistency check.

**7. Database Integration**
- Established a Python connection with PostgreSQL.
- Loaded the cleaned Pandas DataFrame into the database.
- Validated the imported records for SQL analysis.

### Phase 2: Business Analysis – PostgreSQL and SQL

PostgreSQL was used to store the cleaned data, while SQL was used to investigate practical business questions.

| No. | Business Question | Business Purpose |
|---|---|---|
| 1 | Revenue by Gender | Compare total revenue generated by male and female customers. |
| 2 | High-Spending Discount Users | Identify customers who used discounts but spent above the average purchase amount. |
| 3 | Top 5 Products by Rating | Identify products with the highest average customer ratings. |
| 4 | Shipping Type Comparison | Compare average purchase amounts between Standard and Express shipping. |
| 5 | Subscribers vs. Non-Subscribers | Compare average spending and total revenue across subscription groups. |
| 6 | Discount-Dependent Products | Identify five products with the highest percentage of discounted purchases. |
| 7 | Customer Segmentation | Classify customers into New, Returning, and Loyal segments based on purchase history. |
| 8 | Top 3 Products per Category | Identify the three most purchased products within each category. |
| 9 | Repeat Buyers and Subscriptions | Examine whether customers with more than five previous purchases are more likely to subscribe. |
| 10 | Revenue by Age Group | Calculate revenue contributions across different age groups. |

**SQL Concepts Applied**

- SELECT, WHERE, ORDER BY, GROUP BY
- Aggregate Functions: `SUM()`, `AVG()`, `COUNT()`
- CASE Statements
- JOIN Operations
- Subqueries
- Common Table Expressions (CTEs)
- Window Functions
- Ranking and Percentage Calculations
- Conditional Aggregation

### Phase 3: Interactive Dashboard – Power BI

Power BI was used to present customer shopping insights through an interactive dashboard.

**Key Dashboard Metrics and Analysis**

- Total Revenue
- Total Customers
- Average Purchase Amount
- Average Review Rating
- Revenue by Gender
- Revenue by Age Group
- Product Category Performance
- Subscription Analysis
- Shipping Type Comparison
- Discount Usage Analysis
- Customer Segmentation
- Product Ratings and Purchase Performance

**Dashboard Capabilities**

- Interactive charts and visualizations.
- KPI cards for business performance monitoring.
- Slicers and filters for customer and product analysis.
- Easy exploration of purchasing patterns and business metrics.

---

## 💡 Business Recommendations

The following strategies can support business improvement based on the analytical areas investigated in this project.

**1. Boost Subscription Adoption**

Promote exclusive subscriber benefits, personalized offers, and loyalty rewards to encourage more customers to subscribe.

**2. Strengthen Customer Loyalty**

Introduce reward programs for repeat buyers and encourage returning customers to become loyal customers.

**3. Optimize Discount Strategies**

Evaluate discount-dependent products and balance promotional campaigns with revenue and profit margin objectives.

**4. Improve Product Positioning**

Highlight highly rated and frequently purchased products in targeted marketing campaigns.

**5. Implement Targeted Marketing**

Focus marketing efforts on customer age groups and segments with strong purchasing potential.

**6. Improve Customer Experience**

Use customer preferences and shipping behavior to identify opportunities to improve delivery options and customer satisfaction.

---

## 📁 Project Structure

```text
Customer-Shopping-Behavior-Analysis/
│
├── Customer_Shopping_Behavior_Analysis.ipynb
├── Customer_Shopping_Behaviour_Analysis.ipynb
│
├── customer_shopping_behavior.csv
│
├── customer_behavior_sql_queries.sql
│
├── customer_behavior_dashboard.pbix
│
├── Business Problem Document.pdf
├── Customer Shopping Behavior Analysis.pdf
│
├── Customer-Shopping-Behavior-Analysis.pptx
│
└── README.md
```

---

## ⚙️ Project Setup and Execution

### Prerequisites

- Python 3.x
- Jupyter Notebook
- PostgreSQL
- pgAdmin
- Power BI Desktop

### Step 1: Clone the Repository

```bash
git clone https://github.com/GaneshReddyReddem/Customer-Shopping-Behavior-Analysis.git

cd Customer-Shopping-Behavior-Analysis
```

### Step 2: Install Required Python Libraries

```bash
pip install pandas numpy matplotlib seaborn sqlalchemy psycopg2-binary jupyter
```

### Step 3: Run Python Analysis

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open `Customer_Shopping_Behavior_Analysis.ipynb` and execute the notebook cells sequentially.

### Step 4: Configure PostgreSQL

- Create a PostgreSQL database.
- Configure the database connection in Python.
- Execute the database integration code.
- Load the cleaned dataset into PostgreSQL.
- Validate the imported data.

### Step 5: Execute SQL Business Queries

Open `customer_behavior_sql_queries.sql` using pgAdmin and execute the queries to explore the business questions.

### Step 6: Open the Power BI Dashboard

Open `customer_behavior_dashboard.pbix` in Power BI Desktop.

Configure the PostgreSQL connection if required, refresh the data, and explore the interactive dashboard.

---

## 🚀 Skills Demonstrated

### Technical Skills

- Python Programming
- Data Cleaning and Preprocessing
- Exploratory Data Analysis (EDA)
- Pandas and NumPy
- PostgreSQL Database Integration
- SQL Querying and Business Analysis
- Data Aggregation and Transformation
- Customer Segmentation
- CTEs and Window Functions
- Power BI Dashboard Development
- Data Visualization and Reporting

### Analytical Skills

- Business Problem Understanding
- Customer Behavior Analysis
- Revenue Analysis
- Product Performance Analysis
- Customer Retention Analysis
- Data Interpretation
- Business Recommendations
- Data-Driven Decision Making

---

## 👨‍💻 About Me

**Reddem Ganesh Reddy**

Computer Science and Engineering graduate specializing in Artificial Intelligence and Machine Learning, with a strong academic background and a keen interest in Data Analytics and Business Intelligence.

I enjoy exploring datasets, identifying meaningful patterns, and transforming raw information into actionable business insights.

Through hands-on projects, I am continuously developing my technical expertise in Python, SQL, PostgreSQL, Pandas, NumPy, and Power BI, with a focus on solving real-world business problems.

**Technical Interests:** Data Analytics | Business Intelligence | Python | SQL | PostgreSQL | Power BI

**Location:** Bengaluru, India

**GitHub:** [Reddem Ganesh Reddy](https://github.com/GaneshReddyReddem)

---

⭐ If you find this project useful, feel free to explore the repository and share your feedback.

**Turning Data into Insights. Transforming Insights into Decisions.**