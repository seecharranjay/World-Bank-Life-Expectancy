# Predicting Global Life Expectancy: The Role of Economic Development and Infrastructure

## Project Overview

Life expectancy is an important indicator of population health, economic development, and access to essential services. This project investigates how socioeconomic and infrastructure indicators are associated with life expectancy across economies using 2022 World Bank data.

By combining exploratory data analysis, machine learning, and model explainability techniques, this project identifies influential development indicators, evaluates predictive performance, and explores hypothetical development scenarios.

## Research Questions

1. Which socioeconomic and infrastructure indicators are most strongly associated with life expectancy?
2. How accurately can machine learning models predict life expectancy using development indicators?
3. How do hypothetical changes in development indicators affect predicted life expectancy?

## Dataset

The data was obtained from the [World Bank World Development Indicators](https://databank.worldbank.org/source/world-development-indicators).

After removing metadata and aggregate observations, the dataset contained 217 individual economies before further preprocessing.

The analysis focuses on 2022 observations and includes the following variables:

| Variable | Description |
|---|---|
| Life Expectancy | Target variable |
| GDP per Capita | Economic output per person |
| Health Expenditure | Healthcare spending indicator |
| Electricity Access | Population with access to electricity |
| Sanitation Access | Population with access to sanitation services |
| Internet Usage | Population using the internet |
| Unemployment | Unemployment rate |

## Methodology

This project follows the CRISP-DM data science methodology:

- **Business Understanding:** Establish research questions and project objectives.
- **Data Understanding:** Explore dataset structure, distributions, and relationships.
- **Data Preparation:** Clean observations, investigate outliers, and handle missing values using median imputation.
- **Modeling:** Develop baseline, Linear Regression, and Random Forest models.
- **Evaluation:** Compare predictive performance, investigate overfitting, optimize hyperparameters, and evaluate prediction errors.
- **Communication:** Interpret findings using visualizations, SHAP analysis, scenario analysis, and written conclusions.

## Model Performance

| Model | MAE (Years) | RMSE (Years) | R² |
|---|---:|---:|---:|
| Mean Baseline | 6.067 | 7.341 | -0.007 |
| Linear Regression | 3.214 | 3.946 | 0.709 |
| Random Forest | 2.802 | 3.491 | 0.772 |
| Tuned Random Forest | 2.818 | 3.569 | 0.762 |

The tuned Random Forest was selected as the final model because it demonstrated a better balance between predictive performance and overfitting.

Hyperparameter tuning reduced the reported cross-validation MAE from 3.173 to 2.683 years and reduced the training-validation R² gap from 0.424 to 0.099.

The final model achieved a test MAE of approximately 2.82 years and explained 76.2% of the variation in life expectancy within the test dataset.

## Key Findings

- Sanitation access had the strongest positive correlation with life expectancy (0.80), followed by internet usage (0.78) and electricity access (0.73).
- Random Forest feature importance and SHAP analysis consistently identified sanitation access, GDP per capita, and electricity access as the three most influential predictors.
- GDP per capita demonstrated a nonlinear relationship with life expectancy, suggesting diminishing returns at higher income levels.
- Hypothetical improvements in sanitation and electricity access produced larger predicted gains than the GDP improvement scenario examined using the original Random Forest.
- Prediction errors were generally larger for economies with lower life expectancies.

## Model Explainability

SHAP (SHapley Additive exPlanations) was used to investigate global feature importance and individual model predictions.

The final model's mean absolute SHAP values were:

| Feature | Mean Absolute SHAP Value |
|---|---:|
| Sanitation Access | 2.79 |
| GDP per Capita | 1.65 |
| Electricity Access | 1.14 |
| Health Expenditure | 0.45 |
| Unemployment | 0.19 |
| Internet Usage | 0.12 |

Additional interpretability techniques included Random Forest feature importance, partial dependence analysis, individual prediction explanations, and hypothetical scenario analysis.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- SHAP
- Requests
- Google Colab
- Git and GitHub

## Repository Structure

- `world_bank_life_expectancy_analysis.ipynb` — Complete analysis, visualizations, machine learning models, and findings.
- `world_bank_data.csv` — World Bank dataset used in the analysis.
- `requirements.txt` — Required Python libraries.
- `README.md` — Project documentation.

## Getting Started

Clone the repository:

```bash
git clone https://github.com/seecharranjay/World-Bank-Life-Expectancy.git
cd World-Bank-Life-Expectancy
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Open `world_bank_life_expectancy_analysis.ipynb` in Jupyter Notebook or Google Colab.

Ensure that `world_bank_data.csv` is accessible from the notebook's working directory. Internet access is required for the World Bank API portion of the analysis.

## Limitations

- The dataset is relatively small and limited to a single year.
- Median imputation may obscure country-specific differences.
- Highly correlated development indicators complicate the interpretation of individual feature contributions.
- Unusual observations may influence model performance.
- Prediction accuracy varies across life expectancy groups.
- Hyperparameter selection may introduce optimism into reported cross-validation results.
- Live World Bank API results may change as historical data is revised.
- Observational relationships and hypothetical model predictions do not establish causality.

## Future Work

Future research could incorporate multiple years of development data, additional socioeconomic indicators, regional analysis, alternative missing-data strategies, and more rigorous validation techniques.

## Blog Post

For a nontechnical summary of the findings and their implications, read my published article:

[What Really Predicts How Long We Live? A Data-Driven Look at Global Life Expectancy]([YOUR_MEDIUM_URL](https://medium.com/@jayaseech/what-really-predicts-how-long-we-live-a-data-driven-look-at-global-life-expectancy-c321f38f6422?sharedUserId=jayaseech))

## Acknowledgments

- World Bank — World Development Indicators
- Udacity — Data Science Nanodegree
- Scikit-learn and SHAP open-source communities

## Author

Jaya Seecharran
