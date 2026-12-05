# Sleep Health and Lifestyle — Data Cleaning Project

## Project Overview

This project focuses on preparing the **Sleep Health and Lifestyle** dataset for further analysis. The dataset contains information about sleep, daily habits, health indicators, and sleep disorders.

The cleaning process was carried out using two tools:

- **Power BI** — data preparation and cleaning with Power Query.
- **Python (Pandas)** — data inspection, cleaning, and export through a Jupyter Notebook.

## Dataset

- **Source:** [Sleep Health and Lifestyle Dataset — Kaggle](https://www.kaggle.com/datasets/uom190346a/sleep-health-and-lifestyle-dataset)
- **Original size:** 374 rows and 13 columns.
- **Main fields:** Gender, Age, Occupation, Sleep Duration, Quality of Sleep, Physical Activity Level, Stress Level, BMI Category, Blood Pressure, Heart Rate, Daily Steps, and Sleep Disorder.

## Cleaning Tasks

The project includes the following preparation steps:

1. Inspected column data types, missing values, and duplicate records.
2. Standardized text fields by trimming extra spaces and cleaning text values.
3. Standardized the `BMI Category` value by replacing `Normal Weight` with `Normal`.
4. Split `Blood Pressure` into two numeric columns: `Systolic Pressure` and `Diastolic Pressure`.
5. Replaced missing values in `Sleep Disorder` with `None`, treating blank entries as no recorded sleep disorder for this cleaning task.
6. Reviewed numeric columns and checked their value ranges.
7. Checked repeated profiles without deleting rows solely because their non-ID attributes matched.

> **Note:** Replacing missing `Sleep Disorder` values with `None` is an assumption made for this project. It should not be interpreted as a medically confirmed diagnosis.

## Repository Contents

| File | Description |
|---|---|
| `Original_Sleep_health_and_lifestyle_dataset.csv` | Original dataset before cleaning |
| `Cleaned_Dataset.csv` | Cleaned dataset |
| `Sleep_Health_Pandas_Cleaning.ipynb` | Python notebook containing the Pandas cleaning workflow |
| `Sleep_Health_Powerbi_Cleaning.pbix` | Power BI project containing the Power Query cleaning work |

## Tools and Libraries

- Power BI Desktop
- Python
- Pandas
- NumPy
- Jupyter Notebook

## Running the Pandas Notebook

1. Download or clone this repository.
2. Make sure Python and Jupyter Notebook are installed.
3. Install the required libraries if they are not already installed:

   ```bash
   pip install pandas numpy
   ```

4. Keep the original CSV file in the same folder as the notebook.
5. Open `Sleep_Health_Pandas_Cleaning.ipynb` and run the cells in order.
6. The notebook exports the cleaned data as `Cleaned_Dataset.csv`.

## Project Purpose

This is an academic data-cleaning project demonstrating two approaches to data preparation: Power Query in Power BI and data manipulation with Python Pandas.

## Data Source and Attribution

The dataset is provided by its original publisher on Kaggle. Please refer to the Kaggle dataset page for its terms of use and licensing information before redistributing the data.
