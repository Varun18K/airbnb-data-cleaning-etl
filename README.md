 
# Airbnb Data Cleaning ETL using Python & Pandas

## 📌 Project Overview

This project demonstrates an end-to-end data cleaning pipeline using Python and Pandas on the Airbnb Open Data dataset.

The objective was to transform raw, inconsistent Airbnb listing data into a clean, structured, and analysis-ready dataset by following ETL (Extract, Transform, Load) principles commonly used in Data Engineering.

---

## 📂 Dataset

### About Airbnb

Airbnb is an online marketplace that connects people looking for accommodation with hosts offering homes, apartments, or rooms for short-term stays.

Founded in 2008, Airbnb operates worldwide and allows users to book unique accommodations and travel experiences.

### Dataset Description

This project uses the **New York City Airbnb Open Data** dataset containing information about Airbnb listings in New York City.

The dataset includes approximately **100000+ listings** with information such as:

- Property name
- Host information
- Neighbourhood
- Room type
- Price
- Service fee
- Minimum nights
- Number of reviews
- Construction year
- Geographic coordinates

The dataset intentionally contains missing values, duplicate records, inconsistent formatting, and incorrect data types, making it suitable for practicing real-world data cleaning techniques.

---

## 🛠 Tools Used

- Python
- Pandas
- Google Colab
- Git
- GitHub

---

## 🧹 Data Cleaning Performed

- Renamed column names
- Removed duplicate records
- Reset DataFrame index
- Standardized text values
- Cleaned currency columns
- Converted data types
- Removed constant columns
- Removed invalid records
- Handled missing values
- Exported cleaned dataset

---

## 📁 Project Structure

```text
airbnb-data-cleaning-etl/
│
├── data/
│   ├── raw/
│   └── cleaned/
│
├── notebooks/
│
├── screenshots/
│
├── README.md
├── requirements.txt
└── .gitignore
```

---

## 🚀 Skills Demonstrated

- Data Cleaning
- Data Validation
- ETL Concepts
- Pandas
- Data Quality
- Git & GitHub

---

## 📈 Future Improvements

- Exploratory Data Analysis (EDA)
- Load cleaned data into MySQL
- SQL analysis
- Power BI Dashboard
- Automated ETL pipeline using Python scripts
