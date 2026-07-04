🏥 Patient Profile & Diagnosis Trends Analysis

📌 Project Overview

This project analyzes a patient visit dataset using **SQL** to extract meaningful healthcare insights. The analysis focuses on patient demographics, diagnosis trends, visit frequency, and procedure utilization to demonstrate SQL skills commonly required in healthcare data analytics.

The dataset contains information about patient visits, including patient demographics, diagnosis codes (ICD), procedure codes (CPT), and visit dates.


📂 Dataset Information

The dataset contains the following columns:

| Column        | Description                               |
| ------------- | ----------------------------------------- |
| Visit ID      | Unique identifier for each patient visit  |
| Patient ID    | Unique identifier for each patient        |
| Visit Date    | Date of hospital visit                    |
| Date of Birth | Patient's birth date                      |
| Patient Age   | Age of the patient                        |
| Patient Sex   | Gender of the patient                     |
| ICD Code      | Diagnosis code assigned to the visit      |
| CPT Code      | Procedure code performed during the visit |

---

🎯 Project Objectives

The primary goals of this project are to:

* Analyze patient visit patterns.
* Study diagnosis frequency using ICD codes.
* Identify the most commonly performed medical procedures.
* Understand patient demographics.
* Calculate patient visit statistics.
* Practice SQL querying for healthcare analytics.


🛠️ Technologies Used

* PostgreSQL
* SQL
* CSV Dataset
* pgAdmin 4

---

📊 SQL Analysis Performed

Patient Demographics

* Count total patients
* Analyze patient age distribution
* Compare male vs female patient counts
* Calculate average patient age


Visit Analysis

* Count total patient visits
* Find the average visits per patient
* Identify patients with multiple visits
* Determine high-utilizer patients


Diagnosis Analysis

* Count occurrences of each ICD diagnosis code
* Rank diagnoses by frequency
* Identify the most common diagnoses


Procedure Analysis

* Count occurrences of each CPT procedure code
* Rank procedures by frequency
* Identify the most frequently performed procedures


Patient Utilization

* Find patients with the highest number of visits
* Calculate visit frequency for every patient
* Identify repeat patients


📈 Key Insights Generated

The analysis helps answer questions such as:

* Which diagnoses occur most frequently?
* Which procedures are performed most often?
* How many visits does each patient make?
* What is the average patient age?
* What is the gender distribution of patients?
* Which patients require frequent medical attention?


📚 SQL Concepts Demonstrated

* SELECT
* WHERE
* ORDER BY
* GROUP BY
* HAVING
* COUNT()
* AVG()
* MIN()
* MAX()
* CASE Statements
* Aggregate Functions
* UPDATE
* ALTER TABLE
* Data Cleaning
* Data Transformation


📁 Project Structure


Patient-Profile-Diagnosis-Trends/
│
├── patient_visits.csv
├── SQL_Queries.sql
├── README.md


🚀 Learning Outcomes

Through this project, the following SQL skills were strengthened:

* Healthcare data analysis
* Data aggregation
* Patient utilization analysis
* Diagnosis trend analysis
* Procedure frequency analysis
* SQL query optimization
* Healthcare reporting


📌 Future Improvements

* Build an interactive Power BI dashboard.
* Create patient trend visualizations.
* Perform monthly and yearly visit analysis.
* Analyze diagnosis trends over time.
* Predict high-utilizer patients using machine learning.


👨‍💻 Author

Nehal Gudage

Aspiring Data Analyst passionate about transforming healthcare data into actionable insights using SQL, Python, Excel, and Tableau.
