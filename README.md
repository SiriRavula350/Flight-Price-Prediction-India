
# Flight Price Prediction in India

## Project Overview

The objective of this project is to understand the factors that influence domestic flight ticket prices in India and identify how far in advance travelers should book to find lower fares.

## Research Question

How do days before departure, airline, travel class, flight duration, and number of stops affect flight ticket prices in India, and how far in advance should travelers book to find lower fares?

## Dataset

The dataset was obtained from Kaggle and contains 300,153 flight pricing records covering six major cities in India.

[Flight Price Prediction Dataset](https://www.kaggle.com/datasets/shubhambathwal/flight-price-prediction)

The downloaded ZIP file contains three CSV files: business.csv, Clean_Dataset.csv, and economy.csv. Only Clean_Dataset.csv was used for this project.

### Instructions to Run the Notebook

1. Download and extract the ZIP file from the Kaggle link above.
2. Create a folder named `data` in the working directory.
3. Place `Clean_Dataset.csv` inside the data folder.
4. Open the notebook in Google Colab or Jupyter Notebook and run all cells.

## Methodology

- Data cleaning and preparation
- Outlier analysis
- Feature engineering
- Exploratory data analysis (EDA)
- Baseline modeling using Linear Regression
- Model evaluation using MAE, RMSE, and R²

## Key Findings

- Business-class tickets were approximately eight times more expensive than Economy-class tickets on average.
- Ticket prices generally increased as the departure date approached.
- Economy-class tickets observed 31–49 days before departure were approximately 57.72% cheaper on average than those observed 1–7 days before departure.
- AirAsia had the lowest average Economy-class ticket price among the airlines in the dataset.
- Ticket prices varied depending on the airline, route, flight duration, and number of stops.

## Baseline Model Results

A Linear Regression model was developed and compared with a Dummy Regressor that predicts the average ticket price.

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| Dummy Regressor | INR 19,768.69 | INR 22,704.24 | 0.0000 |
| Linear Regression | INR 4,553.35 | INR 6,761.72 | 0.9113 |

The Linear Regression model performed better than the mean-price benchmark and explained approximately 91.13% of the variation in ticket prices in the testing dataset.

## Business Recommendations

- Travelers, especially families and students with limited budgets, should consider booking Economy-class tickets more than 14 days in advance, preferably more than 30 days before departure.
- Travelers should compare prices across airlines and available flight options.
- Avoid last-minute bookings whenever possible.

These recommendations are based on historical pricing patterns and do not guarantee future savings.

## Limitations and Next Steps

The dataset covers six Indian cities and approximately 50 days of historical pricing data from a single booking platform. The Linear Regression model also generated some non-positive price predictions.

In the next phase of the project, I plan to explore additional regression models and compare their performance with the baseline model.

## Jupyter Notebook

[View the Capstone Project Notebook](CapstoneProject.ipynb)

## Instructions to Run the Notebook

Download Clean_Dataset.csv from the Kaggle dataset link provided above and place it in the data folder before running the notebook.

## Tools and Libraries

Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, and Google Colab.

