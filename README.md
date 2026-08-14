# EDA-Cab_Data_Analysis-
[README.md](https://github.com/user-attachments/files/31072783/README.md)
# Cab Data EDA --- Cab Service Business Analysis

## Project Overview

This project performs Exploratory Data Analysis (EDA) on cab service
data to understand trip behavior, cab company performance, customer
characteristics, payment patterns, and city-level market potential.

The project combines four datasets:

-   `Cab_Data.csv` --- trip-level information such as company, city,
    distance, fare, and trip cost.
-   `Transaction_ID.csv` --- connects transactions with customers and
    contains payment information.
-   `Customer_ID.csv` --- customer demographic information such as
    gender, age, and monthly income.
-   `City.csv` --- city population and registered-user information.

The analysis uses Python, Pandas, NumPy, Matplotlib, and Seaborn to
transform raw data into meaningful business insights.

## Business Objectives

The EDA aims to answer:

1.  Which cab company performs better in trips, revenue, cost, and
    profit?
2.  Which cities generate the highest number of trips and revenue?
3.  How does travel distance affect fare and profitability?
4.  What customer demographics are represented?
5.  What payment methods are most commonly used?
6.  How do age and income relate to cab usage?
7.  Which cities have strong population/user potential?
8.  Are there time-based demand patterns?
9.  What business opportunities and data limitations can be identified?

## Dataset Structure

### Cab_Data.csv

Contains trip-level operational data:

-   `Transaction ID`
-   `Date of Travel`
-   `Company`
-   `City`
-   `KM Travelled`
-   `Price Charged`
-   `Cost of Trip`

### Transaction_ID.csv

Contains transaction/customer mapping:

-   `Transaction ID`
-   `Customer ID`
-   `Payment_Mode`

### Customer_ID.csv

Contains customer demographics:

-   `Customer ID`
-   `Gender`
-   `Age`
-   `Income (USD/Month)`

### City.csv

Contains city-level information:

-   `City`
-   `Population`
-   `Users`

## Data Relationships

``` text
Cab_Data
    |
    | Transaction ID
    v
Transaction_ID
    |
    | Customer ID
    v
Customer_ID

Cab_Data
    |
    | City
    v
City
```

The analytical flow is:

**Trip → Transaction → Customer → City**

## Technologies Used

-   Python
-   Jupyter Notebook
-   Pandas
-   NumPy
-   Matplotlib
-   Seaborn

## EDA Workflow

### 1. Data Loading

Load all four CSV files into Pandas DataFrames.

### 2. Data Understanding

Check:

-   Shape
-   Columns
-   Data types
-   Statistical summaries
-   Unique values
-   Missing values
-   Duplicate records

### 3. Data Cleaning

The project includes:

-   Date conversion
-   Numeric conversion
-   Removing commas from population/user values before numeric
    conversion
-   Standardizing city names
-   Checking dataset relationships
-   Identifying unmatched records

### 4. Feature Engineering

#### Profit

``` text
Profit = Price Charged - Cost of Trip
```

#### Profit Margin

``` text
Profit Margin = (Profit / Price Charged) × 100
```

#### Revenue per KM

``` text
Revenue per KM = Price Charged / KM Travelled
```

#### Profit per KM

``` text
Profit per KM = Profit / KM Travelled
```

#### User Penetration

``` text
User Penetration = (Users / Population) × 100
```

## Analysis Performed

### Company Analysis

Compare cab companies using:

-   Number of trips
-   Revenue
-   Cost
-   Profit
-   Profit margin
-   Average trip distance
-   Revenue per trip
-   Profit per trip

### City Analysis

Analyze:

-   Trips by city
-   Revenue by city
-   Profit by city
-   Population
-   Registered users
-   User penetration

### Customer Analysis

Analyze:

-   Gender
-   Age
-   Income
-   Customer segments

### Payment Analysis

Analyze:

-   Payment mode distribution
-   Revenue by payment mode
-   Company-wise payment behavior

### Time Analysis

Analyze:

-   Yearly trip trends
-   Monthly trip trends
-   Day-of-week patterns

### Distance & Revenue Analysis

Study relationships between:

-   KM travelled and price charged
-   KM travelled and cost
-   KM travelled and profit

### Correlation Analysis

Use a correlation matrix/heatmap to identify relationships between
numerical variables.

### Outlier Analysis

Use box plots to investigate unusual values in distance, price, cost,
profit, and customer variables.

Outliers are investigated rather than automatically deleted.

## Data Quality Considerations

The datasets do not represent one perfectly complete transaction-level
population. Some transaction records do not have corresponding cab
records, and some cab records do not have corresponding
transaction/customer information.

The project avoids artificially creating records and documents missing
relationships when integrating the datasets.

`City.csv` can also contain cities that have city-level information but
no corresponding trip records. Those records are retained as reference
information rather than being treated as trips.

## Project Structure

``` text
Cab-Data-EDA/
│
├── data/
│   ├── Cab_Data.csv
│   ├── City.csv
│   ├── Customer_ID.csv
│   └── Transaction_ID.csv
│
├── notebooks/
│   └── Cab_Data_EDA.ipynb
│
├── README.md
│
└── requirements.txt
```

## Installation

``` bash
git clone <your-repository-url>
cd Cab-Data-EDA
pip install pandas numpy matplotlib seaborn jupyter
```

Or:

``` bash
pip install -r requirements.txt
```

Start Jupyter Notebook:

``` bash
jupyter notebook
```

## Example Imports

``` python
import pandas as pd
import numpy as np

import matplotlib.pyplot as plt
import seaborn as sns

import warnings
warnings.filterwarnings("ignore")

%matplotlib inline
```

## Expected Outcomes

The project is designed to generate insights about:

-   Cab company performance
-   Revenue and profitability
-   Customer demographics
-   Payment preferences
-   City-level performance
-   Market penetration
-   Distance and fare relationships
-   Time-based demand patterns
-   Potential business growth opportunities

## EDA Process

``` text
Raw CSV Data
      ↓
Data Understanding
      ↓
Data Cleaning
      ↓
Data Integration
      ↓
Feature Engineering
      ↓
Univariate Analysis
      ↓
Bivariate Analysis
      ↓
Multivariate Analysis
      ↓
Business Insights
      ↓
Conclusion
```

The goal is not only to create visualizations, but to use EDA to
understand what is happening in the cab business and why the observed
patterns matter from a business perspective.

## Author

**Soham Pokharkar**

B.Tech Artificial Intelligence

### Skills Demonstrated

`Python` `Pandas` `NumPy` `Matplotlib` `Seaborn` `EDA` `Data Cleaning`
`Data Visualization` `Business Analytics`
