
# Smart Inventory & Supply Chain Management System

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat&logo=streamlit&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=flat&logo=plotly&logoColor=white)
![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?style=flat&logo=pytest&logoColor=white)
![Kaggle](https://img.shields.io/badge/Kaggle-20BEFF?style=flat&logo=kaggle&logoColor=white)
![DBeaver](https://img.shields.io/badge/DBeaver-382923?style=flat&logo=dbeaver&logoColor=white)
![Jupyter Notebook](https://img.shields.io/badge/Jupyter-F37626?style=flat&logo=jupyter&logoColor=white)

## Project Overview

Smart Inventory & Supply Chain Management System is a
data-driven application designed to analyse retail sales,
monitor inventory performance, identify stockout risks,
and support replenishment planning.

The project combines relational database management,
object-oriented programming, data analytics, business
intelligence, and interactive data visualisation.

The application processes 73,100 historical retail
inventory records across five stores and 20 products,
using the [Retail Store Inventory Forecasting Dataset](https://www.kaggle.com/datasets/anirudhchauhan/retail-store-inventory-forecasting-dataset)
obtained from Kaggle.

The system transforms this data into actionable insights
that support inventory management and business
decision-making.

## Business Problem

Retail businesses need to maintain sufficient inventory
to meet customer demand while avoiding unnecessary
overstocking and inventory costs.

Poor inventory management can lead to:

- Product shortages and potential lost sales.
- Excess inventory and increased storage costs.
- Inefficient replenishment decisions.
- Limited visibility into store performance.
- Difficulty identifying products at risk of stockouts.

This project addresses these challenges by transforming
historical retail data into actionable business insights
and replenishment recommendations.

## Project Objectives

- Design and implement a relational PostgreSQL database.
- Develop a structured data cleaning and loading pipeline.
- Apply object-oriented programming to inventory management.
- Analyse sales and inventory performance using SQL and Python.
- Calculate business performance indicators (KPIs).
- Identify products with a high risk of stockouts.
- Generate data-driven replenishment recommendations.
- Develop an interactive business analytics dashboard.
- Implement automated testing and data quality validation.

## Key Features

### 1. Sales Analytics

- Estimated total revenue.
- Total units sold.
- Number of stores.
- Monthly revenue trends.
- Revenue comparison across stores.
- Revenue analysis by product category.
- Interactive charts and data tables.
- Exclusion of incomplete months from monthly trend analysis.

### 2. Inventory Management

- Inventory record retrieval by product, store, and date.
- Stock coverage calculation.
- Low-stock identification.
- Stockout risk classification.
- Historical inventory performance analysis.
- Stock coverage comparison across stores.
- Configurable low-stock thresholds.

### 3. Replenishment Planning

- Identification of high-risk products.
- Recommended replenishment quantities.
- Configurable supplier lead time.
- Configurable safety stock coverage.
- Store and date selection.
- Replenishment summary metrics.
- CSV export of replenishment recommendations.

### 4. Data Quality Validation

- Missing critical values detection.
- Negative inventory detection.
- Negative sales detection.
- Invalid price detection.
- Duplicate record verification.
- Automated data quality reporting.

### 5. Software Testing

- Unit testing with pytest.
- PostgreSQL integration testing.
- Mock database connections.
- Input validation.
- Edge case testing.
- Manual verification of analytical results.
- Error handling and logging.

## Dashboard Preview

### Sales Analytics

The Sales Analytics dashboard provides an overview
of retail sales performance, estimated revenue,
units sold, and historical sales trends.

![Sales Analytics dashboard showing estimated revenue, units sold, store count, and monthly revenue trends](screenshots/sales_dashboard.png)

### Inventory Performance

The Inventory Performance dashboard compares historical
stock coverage across stores and identifies locations
that may require additional inventory monitoring.

![Inventory Performance dashboard showing average stock coverage and coverage comparisons across five stores](screenshots/inventory_dashboard.png)

### Replenishment Planning

The Replenishment Planning dashboard identifies high-risk
products and calculates recommended order quantities
using forecast demand and configurable replenishment
parameters.

![Replenishment Planning dashboard showing store and date selection, lead time, safety stock, high-risk products, and recommended order quantities](screenshots/replenishment_dashboard.png)

## Technology Stack

| Technology | Purpose |
|------------|---------|
| Python | Application development and business logic |
| PostgreSQL | Relational database management |
| SQL | Data retrieval, aggregation, and analytics |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical operations and data processing |
| Streamlit | Interactive web application |
| Plotly | Interactive data visualisation |
| Psycopg2 | Python and PostgreSQL integration |
| Pytest | Automated software testing |
| Python-dotenv | Environment variable management |
| Jupyter Notebook | Data exploration and preparation |
| DBeaver | Database development and management |
| Git & GitHub | Version control |

## Dataset

The project uses a publicly available retail inventory
dataset obtained from Kaggle.

- **Dataset:** Retail Store Inventory Forecasting Dataset
- **Source:** Kaggle
- **Dataset Publisher:** Anirudh Chauhan
- **Original Dataset:** [View on Kaggle](https://www.kaggle.com/datasets/anirudhchauhan/retail-store-inventory-forecasting-dataset)

The dataset was used for exploratory data analysis,
data cleaning, feature engineering, relational database
design, sales analytics, inventory risk assessment,
and replenishment planning.

The demand forecast values were provided by the original
dataset rather than generated by an independently trained
machine learning model.

### Dataset Overview

| Attribute | Value |
|-----------|-------|
| Total records | 73,100 |
| Stores | 5 |
| Products | 20 |
| Product categories | 5 |
| Regions | 4 |
| Start date | January 2022 |
| End date | January 2024 |
| Data frequency | Daily |

### Main Dataset Features

| Feature | Description |
|---------|-------------|
| Date | Date of the inventory observation |
| Store ID | Unique store identifier |
| Product ID | Unique product identifier |
| Category | Product category |
| Region | Geographical region |
| Inventory Level | Recorded inventory quantity |
| Units Sold | Number of units sold |
| Units Ordered | Number of units ordered |
| Demand Forecast | Expected product demand |
| Price | Recorded product price |
| Discount | Product discount |
| Weather Condition | Recorded weather conditions |
| Holiday/Promotion | Holiday or promotional indicator |
| Competitor Pricing | Competitor product price |
| Seasonality | Seasonal classification |

The original dataset is not included in the repository.
It can be downloaded directly from Kaggle.

## System Architecture

The application follows a modular architecture that
separates data storage, business logic, analytics,
visualisation, and the user interface.

```mermaid
flowchart TD
    A[Raw CSV Dataset] --> B[Data Exploration]
    B --> C[Data Cleaning and Feature Engineering]
    C --> D[Cleaned Dataset]
    D --> E[ETL Pipeline]
    E --> F[(PostgreSQL Database)]
    F --> G[Python Database Connection]
    G --> H[OOP Models and Services]
    G --> I[SQL Analytics]
    I --> J[Pandas DataFrames]
    H --> K[Streamlit Dashboard]
    J --> L[Plotly Visualisations]
    L --> K
    K --> M[Business Insights]
    K --> N[CSV Export]
```

### Architecture Layers

| Layer | Responsibility |
|-------|----------------|
| Data Layer | Raw and processed datasets |
| Database Layer | PostgreSQL schema, connections, and data loading |
| Model Layer | Object-oriented inventory entities and business rules |
| Service Layer | Inventory retrieval and replenishment logic |
| Analytics Layer | SQL queries, aggregation, and data analysis |
| Visualisation Layer | Interactive Plotly charts |
| Presentation Layer | Streamlit application |
| Testing Layer | Unit, integration, and manual tests |

## Database Design

The PostgreSQL database consists of five related tables.

DBeaver was used to design and manage the PostgreSQL
database, execute SQL queries, validate data integrity,
and verify the results of sales and inventory analysis.

### Database Tables

| Table | Description |
|-------|-------------|
| products | Product identifiers |
| stores | Store identifiers |
| categories | Product category information |
| regions | Geographical region information |
| daily_inventory | Daily inventory and sales observations |

### Entity Relationship Diagram

```mermaid
erDiagram
    PRODUCTS ||--o{ DAILY_INVENTORY : contains
    STORES ||--o{ DAILY_INVENTORY : records
    CATEGORIES ||--o{ DAILY_INVENTORY : classifies
    REGIONS ||--o{ DAILY_INVENTORY : describes

    PRODUCTS {
        varchar product_id PK
    }

    STORES {
        varchar store_id PK
    }

    CATEGORIES {
        int category_id PK
        varchar category_name
    }

    REGIONS {
        int region_id PK
        varchar region_name
    }

    DAILY_INVENTORY {
        date date PK
        varchar product_id PK, FK
        varchar store_id PK, FK
        int category_id FK
        int region_id FK
        int inventory_level
        int units_sold
        int units_ordered
        numeric demand_forecast
        numeric price
        numeric discount
        varchar weather_condition
        int holiday_promotion
        numeric competitor_pricing
        varchar seasonality
    }
```

The daily_inventory table uses a composite primary key:

`(date, product_id, store_id)`

This ensures that each product has only one inventory
observation per store and date.

Foreign keys maintain referential integrity between
the inventory table and its related tables.

### Database Design Considerations

During data exploration, inconsistent relationships
were identified between products and categories,
as well as stores and regions.

To preserve the original dataset without introducing
incorrect assumptions, category and region identifiers
are associated with individual daily inventory records
rather than permanently assigned to products or stores.

## Data Processing Pipeline

The data preparation process includes the following stages:

1. Loading the original CSV dataset.
2. Exploring dataset structure and feature types.
3. Checking for missing values and duplicate records.
4. Validating data consistency.
5. Converting columns into appropriate data types.
6. Creating additional date-related features.
7. Preparing relational database tables.
8. Exporting the cleaned dataset.
9. Loading processed data into PostgreSQL.
10. Verifying database records and relationships.

Jupyter Notebooks are used to document the data
exploration, cleaning, and database preparation stages.

## Object-Oriented Programming

The project uses object-oriented programming to
separate inventory entities, business rules,
and database operations.

### InventoryRecord

Represents an individual inventory observation.

Responsibilities:

- Store inventory-related attributes.
- Identify low-stock observations.
- Calculate estimated stock coverage.
- Classify stockout risk.
- Calculate recommended replenishment quantities.

### InventoryService

Manages inventory-related database operations
and business workflows.

Responsibilities:

- Retrieve individual inventory records.
- Identify high-risk inventory.
- Generate replenishment recommendations.
- Connect inventory models with PostgreSQL data.

### SalesAnalytics

Handles sales-related analytical operations.

Responsibilities:

- Calculate estimated revenue by store.
- Calculate estimated revenue by category.
- Analyse monthly sales trends.
- Return analytical results as Pandas DataFrames.

### InventoryAnalytics

Handles historical inventory performance analysis.

Responsibilities:

- Calculate average stock coverage by store.
- Analyse zero-stock observations.
- Calculate low-stock rates.
- Support configurable inventory thresholds.

## Business Metrics and Calculations

### Estimated Revenue

Estimated revenue is calculated using recorded
sales quantities and product prices.

```text
Estimated Revenue = Units Sold × Price
```

The total estimated revenue is calculated by
aggregating revenue across inventory records.

This metric represents an estimated sales value,
not audited financial revenue.

### Stock Coverage

Stock coverage estimates how many days the current
inventory can satisfy forecast demand.

```text
Stock Coverage = Inventory Level / Daily Demand Forecast
```

Example:

```text
Inventory Level = 150 units
Daily Demand Forecast = 100 units

Stock Coverage = 150 / 100
               = 1.5 days
```

If forecast demand is zero or negative, stock
coverage is treated as unavailable.

### Stockout Risk Classification

Products are classified according to their
estimated stock coverage.

| Risk Level | Stock Coverage |
|------------|----------------|
| High | Less than 2 days |
| Medium | From 2 to less than 5 days |
| Low | 5 days or more |
| Unknown | Non-positive demand forecast |

These thresholds are configurable business assumptions
within the project design rather than universally
applicable inventory management standards.

### Recommended Replenishment Quantity

The replenishment calculation estimates the quantity
required to cover expected demand during supplier
lead time and an additional safety stock period.

```text
Target Stock =
    Daily Demand Forecast ×
    (Lead Time + Safety Stock Days)

Recommended Order =
    max(0, ceil(Target Stock - Current Inventory))
```

Example:

```text
Daily Demand Forecast = 100 units
Lead Time = 3 days
Safety Stock = 2 days
Current Inventory = 150 units

Target Stock = 100 × (3 + 2)
             = 500 units

Recommended Order = 500 - 150
                  = 350 units
```

The current replenishment workflow focuses on
products classified as high risk.

### Low Stock Rate

The low-stock rate measures the percentage of
inventory observations below a selected threshold.

```text
Low Stock Rate (%) =
    (Low Stock Records / Total Records) × 100
```

The threshold can be adjusted through the
Streamlit dashboard.

### Zero-Stock Rate

The zero-stock rate measures the percentage of
observations where recorded inventory equals zero.

```text
Zero-Stock Rate (%) =
    (Zero-Stock Records / Total Records) × 100
```

This metric describes recorded inventory observations
and does not directly measure lost sales.

## SQL Analytics

PostgreSQL performs data aggregation and business
metric calculations before the results are transferred
to Python for further analysis and visualisation.

The project demonstrates the use of:

- Aggregate functions.
- GROUP BY and ORDER BY.
- JOIN operations.
- Conditional aggregation.
- Date functions.
- HAVING clauses.
- Parameterised SQL queries.
- Primary and foreign keys.
- Referential integrity.
- Relational database design.

### Example: Revenue by Store

```sql
select
    store_id,
    sum(units_sold) as total_units_sold,
    round(
        sum(units_sold * price),
        2
    ) as estimated_revenue
from daily_inventory
group by store_id
order by estimated_revenue desc;
```

### Example: Average Stock Coverage

```sql
select
    store_id,
    round(
        avg(
            inventory_level::numeric /
            nullif(demand_forecast, 0)
        ),
        2
    ) as avg_stock_coverage_days
from daily_inventory
where demand_forecast > 0
group by store_id
order by avg_stock_coverage_days;
```

## Key Analytical Findings

### Sales Performance

| Metric | Result |
|--------|--------|
| Estimated revenue | 550.23 million |
| Total units sold | 9,975,582 |
| Stores analysed | 5 |

These figures represent the historical dataset
used in the application.

### Inventory Performance

The dashboard identifies differences in historical
average stock coverage across stores.

| Store | Average Stock Coverage |
|-------|------------------------|
| S002 | 2.91 days |
| S004 | 3.85 days |
| S003 | 3.95 days |
| S001 | 5.72 days |
| S005 | 6.30 days |

Store S002 has the lowest historical average stock
coverage and may benefit from further inventory
monitoring and replenishment analysis.

The average of the five store-level coverage
indicators is approximately 4.55 days.

### Replenishment Analysis

Example analysis for Store S001:

| Parameter | Value |
|-----------|-------|
| Selected date | 2022-01-01 |
| Lead time | 3 days |
| Safety stock | 2 days |
| High-risk products | 12 |
| Recommended order quantity | 9,053 units |
| Average coverage of high-risk products | 1.34 days |

These recommendations demonstrate how forecast
demand and current inventory levels can support
replenishment decisions.

### Incomplete Period Detection

During monthly revenue analysis, January 2024
appeared to have a significant decline in revenue.

Further SQL investigation showed that the dataset
contained only one day of observations for that month.

Incomplete months were therefore excluded from
the monthly revenue trend to prevent misleading
comparisons.

The overall sales KPIs include all available records,
while the monthly trend includes complete months only.

## Project Structure

```text
Smart-Inventory-System/
│
├── analytics/
│   ├── inventory_analytics.py
│   ├── sales_analytics.py
│   └── visualizations.py
│
├── assets/
│   └── theme.py
│
├── data/
│   ├── raw/
│   └── processed/
│
├── database/
│   ├── connection.py
│   ├── schema.sql
│   ├── load_data.py
│   └── data_quality.py
│
├── models/
│   ├── product.py
│   └── inventory.py
│
├── notebooks/
│   ├── 01_data_exploration.ipynb
│   ├── 02_data_cleaning.ipynb
│   └── 03_database_design.ipynb
│
├── pages/
│   ├── 1_Sales_Analytics.py
│   └── 2_Inventory_Management.py
│
├── screenshots/
│   ├── sales_dashboard.png
│   ├── inventory_dashboard.png
│   ├── replenishment_dashboard.png
│   └── automated_tests.png
│
├── services/
│   └── inventory_service.py
│
├── tests/
│   ├── test_inventory.py
│   ├── test_inventory_service.py
│   ├── test_replenishment_service.py
│   ├── test_inventory_analytics.py
│   ├── test_inventory_integration.py
│   ├── test_data_quality.py
│   └── manual verification scripts
│
├── .env.example
├── .gitignore
├── .gitattributes
├── app.py
├── main.py
├── pytest.ini
├── requirements.txt
└── README.md
```

## Installation and Usage

### Prerequisites

- Python 3.12
- PostgreSQL
- Git
- Retail Store Inventory Forecasting Dataset

### 1. Clone the Repository

```bash
git clone https://github.com/Askada21/pr.git
cd pr
```

Repository access is required if the repository
is private.

### 2. Create a Virtual Environment

```bash
python3 -m venv .venv
```

Activate the virtual environment on macOS or Linux:

```bash
source .venv/bin/activate
```

On Windows:

```bash
.venv\Scripts\activate
```

### 3. Install Dependencies

```bash
python -m pip install -r requirements.txt
```

### 4. Download the Dataset

Download the original dataset from Kaggle:

https://www.kaggle.com/datasets/anirudhchauhan/retail-store-inventory-forecasting-dataset

Place the CSV file in:

```text
data/raw/retail_store_inventory.csv
```

### 5. Prepare the Dataset

Run the data preparation notebooks in the
following order:

```text
01_data_exploration.ipynb
02_data_cleaning.ipynb
03_database_design.ipynb
```

The processed dataset should be available at:

```text
data/processed/inventory_cleaned.csv
```

### 6. Create the PostgreSQL Database

Start PostgreSQL and connect using DBeaver
or the PostgreSQL command-line interface.

Create the database:

```sql
create database smart_inventory;
```

Connect to the newly created database and execute:

```text
database/schema.sql
```

Alternatively, use the PostgreSQL command-line tool:

```bash
psql -U postgres -d smart_inventory -f database/schema.sql
```

### 7. Configure Environment Variables

Create a local `.env` file using the provided template:

```bash
cp .env.example .env
```

Update the environment variables in `.env`
with your local PostgreSQL connection details.

Use the variable names defined in `.env.example`.

The `.env` file is excluded from version control
to prevent database credentials from being published.

### 8. Load Data into PostgreSQL

```bash
python -m database.load_data
```

The initial data-loading process populates the
database tables with the processed dataset.

Run this command against a newly prepared database.
Repeated loading into an already populated database
may cause duplicate primary key errors.

### 9. Validate Data Quality

```bash
python -m database.data_quality
```

The command generates a report containing record
counts and detected data quality issues.

### 10. Run the Application

```bash
python -m streamlit run app.py
```

Open the application in your browser:

http://localhost:8501

PostgreSQL must remain running while the
application is being used.

## Testing

The project uses pytest to verify inventory
calculations, service behaviour, analytical
operations, and database integration.

### Run All Tests

```bash
python -m pytest tests/ -v
```

### Run Unit Tests Only

```bash
python -m pytest tests/ -v -m "not integration"
```

### Run Integration Tests

```bash
python -m pytest tests/ -v -m integration
```

Integration tests require a running PostgreSQL
instance and a populated project database.

### Example Test Results

The screenshot below shows a recorded pytest run
with all 27 collected tests passing.

![Pytest terminal output showing all 27 collected tests passing](screenshots/automated_tests.png)

### Testing Coverage

The test suite includes checks for:

- Low-stock identification.
- Stock coverage calculations.
- Stockout risk classification.
- Recommended replenishment quantities.
- Invalid replenishment parameters.
- Inventory service operations.
- Empty analytical results.
- Parameterised SQL execution.
- PostgreSQL integration.
- Data quality result processing.
- Database connection management.

Mock-based tests verify Python behaviour without
requiring an active database connection.

Integration tests verify interaction between
the application and PostgreSQL.

## Security and Reliability

The project incorporates several practices
to improve application reliability:

- Environment variables for database credentials.
- Parameterised SQL queries.
- Database integrity constraints.
- Input validation.
- Database connection cleanup.
- Exception handling and error logging.
- Automated testing.
- Data quality checks.

## Project Limitations

- The application uses a historical retail dataset
  rather than live inventory data.

- Revenue is estimated using recorded prices and
  sales quantities. The calculation does not
  independently account for taxes, returns, or
  discount interpretation.

- The replenishment model assumes forecast demand
  represents expected daily demand.

- Existing purchase orders, supplier capacity,
  transportation costs, and storage constraints
  are not included in replenishment calculations.

- Risk classification thresholds are simplified
  business assumptions.

- The dataset contains inconsistent product-category
  and store-region relationships.

- The application uses the demand forecast provided
  by the dataset rather than a separately trained
  machine learning forecasting model.

- The current system provides recommendations
  and does not automatically place supplier orders.

## Future Improvements

Potential extensions include:

- Machine learning-based demand forecasting.
- Time series forecasting and model evaluation.
- Product-specific reorder points.
- Dynamic safety stock calculations.
- ABC inventory classification.
- Economic Order Quantity (EOQ) analysis.
- Inventory turnover analysis.
- Supplier performance monitoring.
- Inventory cost optimisation.
- Automated and repeatable ETL pipelines.
- REST API development.
- Docker containerisation.
- Continuous integration with GitHub Actions.
- Cloud database and application deployment.

## Skills Demonstrated

### Programming and Software Development

- Python programming.
- Object-oriented programming.
- Modular application architecture.
- Exception handling.
- Debugging and automated testing.
- Git version control.

### Data Science and Analytics

- Exploratory data analysis.
- Data cleaning and preprocessing.
- Feature engineering.
- Business metric calculation.
- Data quality validation.
- Analytical interpretation.
- Interactive data visualisation.

### Database Engineering

- Relational database design.
- PostgreSQL development.
- SQL aggregation and analytical queries.
- Primary and foreign key relationships.
- Database integrity constraints.
- Python database integration.

### Business Intelligence

- KPI development.
- Sales performance analysis.
- Inventory performance monitoring.
- Stockout risk assessment.
- Replenishment planning.
- Interactive dashboard development.
- Data-driven decision support.

## Acknowledgements

- Kaggle for providing the retail inventory dataset.
- PostgreSQL, Python, Pandas, Plotly, Streamlit,
  and pytest open-source communities.

This project was developed as an independent
learning and portfolio project to demonstrate
the practical application of programming,
database management, data analytics,
and business intelligence to retail inventory
and supply chain management.
