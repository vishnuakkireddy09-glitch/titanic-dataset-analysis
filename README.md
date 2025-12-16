# Titanic Dataset: Data Cleaning and Exploratory Data Analysis (EDA)

## Project Overview
This project performs **data cleaning and exploratory data analysis (EDA)** on the **Titanic dataset** from Kaggle. The goal is to understand the dataset, identify patterns and trends, and visualize relationships between variables that influenced passenger survival during the Titanic disaster.

- **Dataset source:** [Kaggle Titanic Dataset](https://www.kaggle.com/c/titanic/data)
- **Objective:** Analyze which factors affected survival and extract insights from the data.

---

## Features
- Handle missing values in key columns (`Age`, `Embarked`, `Cabin`)  
- Convert categorical variables (`Sex`, `Embarked`) into numeric form for analysis  
- Visualize data using:
  - Bar charts for survival counts, survival by gender, and passenger class
  - Histograms for age distribution
  - Average fare vs survival
- Perform correlation analysis to identify relationships between numeric variables and survival
- Extract insights into the key factors affecting survival

---

## Dataset
The Titanic dataset contains passenger information including:
- `Survived` – Survival status (0 = No, 1 = Yes)
- `Pclass` – Passenger class (1, 2, 3)
- `Sex` – Gender
- `Age` – Age in years
- `SibSp` – Number of siblings/spouses aboard
- `Parch` – Number of parents/children aboard
- `Ticket` – Ticket number
- `Fare` – Passenger fare
- `Cabin` – Cabin number
- `Embarked` – Port of embarkation (C = Cherbourg, Q = Queenstown, S = Southampton)

---

## Installation
Make sure Python 3.x is installed. Install the required libraries:

```bash
pip install pandas matplotlib seaborn numpy
