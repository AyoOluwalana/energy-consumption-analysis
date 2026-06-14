# Energy Consumption Analysis

## Project Overview

This project helps analyze building energy consumption data to identify the main factors associated with energy usage. The analysis helps explore temperature, humidity, square footage, occupancy, HVAC usage, lighting usage, renewable energy, holiday status and time-based pattern.

The goal of the project is to understand which variables are most responsible for energy consumption and to build a simple regression model that estimates energy usage based on selected features.

## Dataset

The dataset used for this project was obtained from Kaggle. It contains 1000 records of building's energy consumption with variables such as temperature, humidity, square footage, occupancy, HVAC usage, lighting usage, renewable energy, day of the week, holiday staus and energy consumption.

Dataset source: [Energy Consumption Dataset](https://www.kaggle.com/datasets/mrsimple07/energy-consumption-prediction?resource=download)

Note: The dataset does not specify the exact unit of measurement for the 'EnergyConsumption' column, so energy consumption is reported in the dataset as 'units' throughout this analysis.

## Tools Used

- Python
- Pandas
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Project Questions

The project focuses on the following questions:
1. How does energy consumption change over time?
2. How is energy consumption distributed?
3. How much does the energy consumption vary by hour of the day?
4. What is the relationship between temperature and energy consumption?
5. How does HVAC usage, lighting usage, and holiday status affect average energy consumption?
6. Which variables are strongly associated with energy consumption?
7. How well can the regression model estimate the energy consumption?

## Analysis Steps

1. Loaded and inspected dataset.
2. Checked column types, missing values and summary statistics.
3. Converted the timestamp column into a date/time format.
4. Created time-based features including hour, date and month.
5. Explored energy consumption trends using visualizations.
6. Compared average energy consumption across HVAC usage, lighting usage and holiday status.
7. Calculated correlations between numeric variables and energy consumption.
8. Built a simple linear regression model to estimate energy consumption.
9. Evaluated the model using R2 score and mean absolute error.

## Key Insights

- Energy consumption fluctuated over time, mostly staying between 60 and 90 units.
- Temperature had the strongest relationship with energy consumption among the numeric variables, with a correlation of approximately 0.696.
- HVAC usage showed the largest difference among the categorical comparisons. Average energy consumption increased from about 74.76 units when HVAC was off to about 79.43 units when HVAC was on.
- Lighting usage and holiday status showed smaller differences in average energy consumption as opposed to HVAC usage.
- Occupancy had a weak positive relationship with energy consumption, with a correlation of approximately 0.187.
- The simple linear regression model explained about 61% of the energy consumption variation.
- The regression model had a mean absolute error of 4.02 units, meaning the predictions were off by about 4.02 units on average.

## Project Files

- 'data/Energy_consumption.csv' - original dataset used for analysis
- 'data/01_energy_consumption_analysis.ipynb' - Jupyter Notebook containing the full analysis, visualizations and regression model
- 'README.md' - project documentation