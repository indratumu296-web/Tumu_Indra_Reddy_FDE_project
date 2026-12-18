# ETL Pipeline Through Web Scraping and API Calling

### Foundations of Data Engineering | Python | Pandas | Supabase PostgreSQL

A Python-based ETL (Extract, Transform, Load) project that collects data from multiple websites using Web Scraping and retrieves weather information through API Calling. The extracted data is cleaned, transformed and stored in an online Supabase PostgreSQL database.

---

## 1. Project Overview

This project demonstrates the implementation of a complete ETL pipeline using Python. It combines web scraping techniques and API integration to collect data from different sources.

The project covers five datasets:

1. Used Cars
2. Watches for Men
3. Smart TVs
4. Hotels in Chennai
5. Weather Data using RapidAPI

The collected data is processed using Pandas and loaded into Supabase PostgreSQL for structured storage and further analysis.

## 2. Project Objectives

- Develop a complete ETL pipeline using Python.
- Extract information from multiple websites using Web Scraping.
- Retrieve weather information using API Calling.
- Clean and transform extracted data using Pandas.
- Remove duplicate records and handle missing values where required.
- Store processed datasets in Supabase PostgreSQL.
- Verify the successful insertion of records using SQL queries.

## 3. Datasets and Data Sources

| No. | Dataset | Source | Extraction Method |
|---|---|---|---|
| 1 | Used Cars | CarDekho | Web Scraping |
| 2 | Watches for Men | JustWatches | Web Scraping |
| 3 | Smart TVs Under ₹30,000 | Flipkart | Web Scraping |
| 4 | Hotels in Chennai | OYO Rooms | Web Scraping |
| 5 | Weather Data | RapidAPI | API Calling |

### Dataset Attributes

**1. Used Cars**
- Car title
- Price
- Manufacturing year
- Kilometres driven
- Model name
- Address

**2. Watches for Men**
- Watch title
- Brand
- Price
- Star rating
- Number of reviews

**3. Smart TVs**
- TV title
- Model ID
- Launch year
- Total sound output
- Warranty
- Ratings
- Reviews
- Price

**4. Hotels in Chennai**
- Hotel name
- Address
- Price per night
- Star rating
- Rating count

**5. Weather Data**
- City name
- Latitude and longitude
- Extraction time
- Weather API response in JSON format
- Response size in KB

## 4. ETL Pipeline Architecture

The project follows three main ETL stages:

### Extract
- Collect data from websites using Requests and BeautifulSoup.
- Retrieve weather information through the RapidAPI weather endpoint.
- Convert extracted information into Pandas DataFrames.

### Transform
- Clean and organize the extracted datasets.
- Handle missing values and duplicate records where required.
- Rename columns and modify data types.
- Prepare structured DataFrames for database storage.

### Load
- Establish a database connection using SQLAlchemy and psycopg2.
- Store transformed datasets in Supabase PostgreSQL.
- Use APPEND mode to insert records.
- Verify the inserted records using SQL queries.

**Workflow:**

`Websites / Weather API → Extract → Transform → Load → Supabase PostgreSQL`

## 5. Technologies and Libraries

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Google Colab | Development environment |
| Requests | HTTP requests and API communication |
| BeautifulSoup | HTML parsing and web scraping |
| Pandas | Data cleaning and transformation |
| JSON | Handling API responses |
| SQLAlchemy | Database connectivity |
| psycopg2 | PostgreSQL database driver |
| Supabase | Online PostgreSQL database |
| SQL | Database queries and verification |

## 6. Project Structure

```text
ETL-Pipeline/
│
├── ETL_Pipeline.ipynb
│
├── README.md
│
└── requirements.txt
```

## 7. Installation and Setup

### Step 1: Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### Step 2: Install Required Libraries

```bash
pip install requests
pip install beautifulsoup4
pip install pandas
pip install sqlalchemy
pip install psycopg2-binary
```

### Step 3: Configure Credentials

Configure the following credentials securely in Google Colab Secrets or environment variables:

- RapidAPI Key
- Supabase PostgreSQL connection details
- Database password

Do not upload API keys, passwords or database credentials to GitHub.

### Step 4: Run the Notebook

1. Open the `.ipynb` file in Google Colab.
2. Configure the required credentials.
3. Execute the notebook cells sequentially.
4. Review the extracted DataFrames.
5. Check the transformed datasets.
6. Verify the records in Supabase PostgreSQL.

## 8. Database Integration

Supabase PostgreSQL is used to store the processed datasets.

Database operations include:

- Creating database tables.
- Connecting Python with PostgreSQL.
- Inserting transformed records using APPEND mode.
- Verifying stored records.

Example SQL queries:

```sql
SELECT * FROM your_table_name;
```

```sql
SELECT COUNT(*) FROM your_table_name;
```

## 9. Expected Outcomes

- Successful extraction of data from multiple websites.
- Weather information retrieved through API integration.
- Cleaned and structured datasets using Pandas.
- Successful data insertion into Supabase PostgreSQL.
- Database record verification using SQL queries.

## 10. Learning Outcomes

Through this project, I gained practical experience in:

- Python programming and data engineering.
- Web scraping and API integration.
- Data cleaning and transformation.
- Working with Pandas DataFrames.
- PostgreSQL database connectivity.
- Building an end-to-end ETL pipeline.

## 11. Conclusion

This project demonstrates the practical implementation of an ETL pipeline using Python, Web Scraping and API Calling. It provides hands-on experience in collecting data from different sources, transforming raw information into structured datasets and storing the processed data in Supabase PostgreSQL.

---

**Project Domain:** Foundations of Data Engineering

**Tools:** Python, Google Colab, Pandas, BeautifulSoup, Requests, SQLAlchemy and Supabase PostgreSQL.
