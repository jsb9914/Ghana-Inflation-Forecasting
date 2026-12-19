### **Forecasting Inflation in Ghana Using Machine Learning**



### Jay Ben Nassar

### Data Bootcamp, Fall 2026

### Professor Koehler



#### **Project Overview**



This project examines the use of machine learning and time-series forecasting techniques to predict inflation in Ghana. Using monthly macroeconomic data, the project explores the relationship between inflation and several economic indicators, including exchange rates, money supply, policy rates, foreign reserves, and Brent crude oil prices.



The objective is to evaluate different forecasting approaches and determine how effectively they capture changes in Ghana's inflation trends.



#### **Data**



The analysis uses monthly data covering January 2011 to April 2023. The datasets were collected from the following sources:



* [IMF Consumer Price Index Database](https://data.imf.org/Datasets/CPI)
* [IMF Exchange Rates Database](https://data.imf.org/Datasets/ER)
* [Bank of Ghana Time Series](https://www.bog.gov.gh/economic-data/time-series/)
* [World Bank Commodity Markets](https://www.worldbank.org/en/research/commodity-markets)



The repository includes the original datasets and the final cleaned dataset.



#### **Methodology**



The project is organized into three Jupyter notebooks:



**1. Data Cleaning:** Collects, processes, and combines the original macroeconomic datasets into a single monthly dataset.

**2. Exploratory Data Analysis (EDA):** Examines inflation trends and relationships between inflation and other macroeconomic indicators.

**3. Modeling:** Develops and evaluates five forecasting models:

&#x20;  - Linear Regression

&#x20;  - Random Forest

&#x20;  - XGBoost

&#x20;  - Long Short-Term Memory (LSTM)

&#x20;  - Chronos-2



Model performance is evaluated using Mean Absolute Error (MAE) and Root Mean Squared Error (RMSE).



#### **Repository Structure**



Ghana-Inflation-Forecasting/

├── data/

│   ├── raw/

│   └── processed/

├── notebooks/

│   ├── 01\_data\_cleaning.ipynb

│   ├── 02\_EDA.ipynb

│   └── 03\_Modeling.ipynb

└── README.md



#### **Results**



Chronos-2 achieved the lowest forecasting errors among the five models, with an MAE of 2.0699 and an RMSE of 3.1397. Linear Regression was the second-best-performing model. Random Forest, XGBoost, and LSTM produced considerably larger forecasting errors.



These findings suggest that the pretrained Chronos-2 model performed most effectively within the testing period, although the models use different forecasting approaches and information sets.



#### **Limitations and Future Work**



The analysis is limited by the availability of historical monthly data and the relatively small number of observations. Future improvements could include incorporating more recent macroeconomic data, additional economic indicators, and applying the forecasting framework to other African economies.

