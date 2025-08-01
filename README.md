# Analyzing How Socioeconomic Variables Affect Voting Trends

## Project Overview
This project explores the relationship between socioeconomic factors and voting patterns in the U.S., focusing on the 2012 Presidential Election. Data at the county level was analyzed to examine how various demographic elements influence voting outcomes.

## Required Libraries
To run this project, the following Python libraries are required:

- numpy
- pandas
- sklearn
- keras
- tensorflow

Additionally, a Jupyter notebook or compatible environment is required for running the notebooks.

## Dataset
The primary datasets used in this analysis come from the U.S. Census Bureau's American Community Survey (ACS) 5-Year Data, which includes county-level demographic, economic, and social information. County-level election results from MIT Election Lab (https://electionlab.mit.edu/data) were also used.

Key features in the dataset include:

- **Demographics**: Population size, race/ethnicity, age groups, gender.
- **Economic Factors**: Poverty levels, income, education, employment, urban/rural distribution.
- **Voting Data**: Percentage of votes for Democratic and Republican candidates.

For detailed feature descriptions, refer to `aggregate.csv` which contains an aggregated dataset of selected variables.

<details>
    <summary>Click here to view the features in aggregate.csv</summary>
    
* GEO_ID: Unique identifier for each county
* NAME: County name
* total_pop: Total population
* pop_18_30_pc: Percentage of population aged 18–30
* pop_60_up_pc: Percentage of population aged 60+
* pop_male_pc: Percentage of male population
* afr_amer_pc: Percentage of African American population
* amer_ind_pc: Percentage of American Indian population
* asian_pc: Percentage of Asian population
* latino_pc: Percentage of Latino population
* white_pc: Percentage of White population
* _delta: Percentage change from 2009 to 2012 for selected demographics
* pov_pc: Percentage of people living below the poverty line
* pov_pc_delta: Change in poverty percentage from 2009 to 2012
* unemp_rate: Unemployment rate
* unemp_delta: Change in unemployment rate from 2009 to 2012
* mean_hhi: Mean household income
* med_hhi: Median household income
* urban: Percentage of urban population
* rural: Percentage of rural population
* hs_deg: Percentage of adults with a high school diploma
* bac_deg: Percentage of adults with a bachelor’s degree or higher
* democrat: Percentage of votes for the Democratic candidate
* republican: Percentage of votes for the Republican candidate
</details>

## Objective
The goal is to model the election outcomes and predict the percentage of votes received by the Democratic candidate (which can be derived from the total percentage of votes for both candidates).

## Data Exploration
After cleaning the data, relationships between various factors and the voting outcomes were explored. Key variables that exhibited interesting correlations with the Democratic vote share include:

- **log_pop**: Log-transformed population size.
- **white_pc**: Percentage of White population.
- **urban**: Percentage of population in urban areas.
- **unemp_rate**: Unemployment rate.
- **bac_deg**: Percentage of adults with a bachelor’s degree or higher.
- **hs_deg**: Percentage of adults with a high school diploma.
- **pop_18_30_pc**: Percentage of the young adult population (18–30).
- **pop_60_up_pc**: Percentage of the senior population (60+).
- **pov_pc**: Percentage of people living under the poverty line.
- **unemp_bac**: Interaction term between unemployment rate and bachelor’s degree percentage.

Below are some key plots that illustrate these relationships:

![pairplot](./assets/pairplot1.png)

<div align="center">
<img src="./assets/scatterplot2.png" alt="scatterplot2" style="width:250px">
<img src="./assets/scatterplot1.png" alt="scatterplot1" style="width:250px">
<img src="./assets/scatterplot3.png" alt="scatterplot3" style="width:250px">
</div>

## Modeling
Both regression and classification models were used to predict voting outcomes.

### Regression (Predicting Vote Percentage):
Stratified 5-fold cross-validation was used for all models:

- **Baseline**: Predict the average vote percentage for each county.
- **Linear Regression**: Selected the best feature subset using a powerset approach.
- **Random Forest Regressor**: With 500 trees and bootstrapping.
- **XGBoost**: Tuned hyperparameters using GridSearchCV.
- **Neural Network**: A feed-forward neural network with two hidden layers (15 units each).

Model evaluation metrics (on validation data) include:

| Model         | RMSE          |  R^2  |
| ------------- |:-------------:| -----:|
| Baseline      | 15.96         |      0|
| LinearReg     | 9.19          |   0.50|
| RandomForest  | 9.15          |   0.33|
| XGBoost       | 8.21          |   0.63|
| NeuralNetwork | 8.27          |   0.63|

The XGBoost model performed the best, with final RMSE of 8.35 and R² of 0.63.

#### Feature Importance from XGBoost:
![Feature Importance](./assets/feature_importance.png)

### Classification (Predicting County Winner):
5-fold cross-validation was used and the following classifiers were evaluated:

- **Baseline**: Predict the winner based on the proportion of counties voting Democrat.
- **Logistic Regression**: Thresholds at 0.4, 0.5, and 0.6; highest accuracy at 0.5.
- **Random Forest Classifier**: Hyperparameter tuning with GridSearchCV.
- **SVC**: Support Vector Classifier with GridSearchCV for hyperparameter tuning.

Model performance (on validation data):

| Model         | Accuracy Score|
| ------------- |:-------------:|
| Baseline      | 0.7127        |
| LogisticReg   | 0.9061        |
| RandomForest  | 0.9226        |
| SVC           | 0.9266        |

The **SVC** model was the best performer, with final accuracy of 0.9197.

## Conclusion and Future Work
The results show that classification models outperform regression models, suggesting that predicting exact vote percentages is more challenging due to fluctuating electoral dynamics. For future work, it suggests that integrating **sentiment analysis** from local news and **political campaign data** to enhance voting predictions.

