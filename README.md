# Structural vs Musical Drivers of Spotify Popularity

## Overview

This project investigates whether Spotify track popularity is better explained by musical audio features or by structural exposure-related variables such as artist visibility. The analysis compares multiple statistical and machine learning models to evaluate predictive performance and understand the relative importance of these factors.

---

## Repository Structure

```
/code
  final_code.qmd        # Main Quarto analysis file
  final_code.html       # Rendered output of analysis

/data
  spotify_tracks_dataset.csv   # Dataset used in the project

README.md               # Project documentation
```

---

## Data Source

The dataset consists of approximately 114,000 Spotify tracks across a wide range of genres. It was obtained from a publicly available dataset on Kaggle containing Spotify audio features and metadata.

---

## Methods Summary

The analysis compares three sets of predictors:

* Audio features (e.g., danceability, energy, valence)
* Exposure variables (e.g., artist average popularity, track count)
* Combined models

Models used include:

* Linear Regression
* Ridge and LASSO Regression
* Random Forest and Gradient Boosting
* Tobit Model (to account for bounded popularity)
* Logistic and classification models for identifying high-popularity tracks

Model performance is evaluated using:

* RMSE, MAE, and $R^2$ for regression
* AUC, accuracy, sensitivity, and specificity for classification

Across all models, exposure-related variables consistently provide the strongest predictive power.

---

## Requirements

This project uses R. Required packages include:

* dplyr
* tidyr
* ggplot2
* mice
* AER
* caret
* glmnet
* ranger
* gbm
* pROC
* corrplot
* forcats
* tibble
* purrr

Quarto (for rendering .qmd files)

---

## How to Reproduce the Analysis

1. Clone or download this repository
2. Place the dataset in the `data/` folder
3. Open `code/final_code.qmd` in RStudio
4. Run the analysis by clicking “Render” in RStudio or using:
   `quarto render code/final_code.qmd`

---

## Notes

* A fixed random seed is used to ensure reproducibility
* Exposure variables are constructed using only training data to prevent leakage
* The analysis is intended for predictive purposes and does not imply causality

---

## Author

Abigail L. White
University of Connecticut
B.S. Statistical Data Science
