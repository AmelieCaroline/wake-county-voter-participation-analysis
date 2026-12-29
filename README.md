# Wake County Voter Participation Analysis

Academic data analytics project examining voter participation patterns in Wake County, North Carolina, using Python, logistic regression, and Tableau.

---

## Project Overview

This academic data analytics project was completed as part of the BAS 270 coursework at Wake Technical Community College.

The project examines voter registration characteristics and election participation patterns in Wake County, North Carolina, across multiple election cycles.

Using Python and statistical modeling, I prepared and analyzed voter registration and election participation data to explore patterns associated with voter participation.

The project also focuses on organizing analytical datasets and model results for subsequent reporting and visualization in Tableau.

---

## Project Objectives

*Prepare and validate voter registration and election participation datasets.

*Explore voter participation patterns across multiple election cycles.

*Examine relationships between voter characteristics and election participation.

*Apply logistic regression to investigate factors associated with voter participation.

*Prepare structured analytical outputs for Tableau reporting.

*Business and Analytical Questions

*What voter registration characteristics are associated with election participation?

*How do voter participation patterns differ across election cycles?

*How does historical voting behavior relate to subsequent election participation?

*How can cleaned voter data and statistical modeling results be organized for Tableau reporting?

---

## Tools and Technologies

* **Python** - Data preparation, transformation, analysis, and modeling.

* **Pandas** - Data manipulation and validation.

* **Jupyter Notebook** - Analytical workflow and documentation.

* **Statsmodels**: Logistic regression and statistical interpretation.

* **Scikit-learn**: Model evaluation.

* **Tableau**: Data visualization and reporting.

---

## Project Workflow

#### 1. Data Acquisition

Connected to the online data source, downloaded ZIP archives, extracted CSV files, and loaded the datasets into Python.

#### 2. Data Preparation and Cleaning

Reviewed data structure, handled missing values, standardized variables, and prepared datasets for analysis.

#### 3. Exploratory Data Analysis

Examined voter characteristics, registration patterns, and participation across election cycles.

#### 4. Feature Engineering

Prepared analytical variables for statistical modeling, including demographic categories and historical voting behavior.

#### 5. Logistic Regression Modeling

Developed logistic regression models for multiple election cycles to examine factors associated with voter participation.

#### 6. Model Evaluation

Evaluated model performance using the Area Under the ROC Curve (AUC) and McFadden's pseudo R-squared.

#### 7. Tableau Reporting Preparation

Exported structured datasets and model results for visualization and reporting in Tableau.

---

## Key Findings

The logistic regression models demonstrated differences in their ability to distinguish between voters and non-voters across election cycles.

The AUC values ranged from approximately 0.820 to 0.855 across the five modeled elections.

Historical voting behavior was positively associated with participation in the modeled election cycles.

These findings describe statistical associations and should not be interpreted as evidence of causation.

---

## Model Performance

Election              AUC          McFadden's Pseudo R²

May 2022              0.838          0.276

November 2022         0.842          0.289

March 2024            0.855          0.313

November 2024         0.820          0.221

November 2026         0.830          0.266

---

## Data Privacy

The project uses voter registration and election participation data obtained from an online public data source.

Individual-level voter records are not included in this public repository. The repository is intended to share the analytical workflow, methodology, and appropriately aggregated results.

---

## Limitations

* The analysis is based on the available data and its quality.

* Logistic regression identifies statistical associations, not causal relationships.

* Model performance may vary across election cycles.

* The findings should not be generalized beyond the scope of the analyzed data without further validation.

* The project is an academic analysis and is not an official study commissioned or endorsed by Wake County.

---

## Author

Academic project completed as part of the Business Analytics program at Wake Technical Community College.
