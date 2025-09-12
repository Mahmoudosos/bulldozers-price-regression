# Bulldozer Price Prediction | End-to-End Machine Learning Pipeline

This project tackles the [Blue Book for Bulldozers dataset](https://www.kaggle.com/c/bluebook-for-bulldozers), a Kaggle competition focused on predicting the auction sale price of heavy equipment.  
The goal is to build a **reproducible machine learning workflow** that cleans, explores, models, and interprets structured tabular data.
data link: https://drive.google.com/drive/folders/1_xPovgXvhUe9SSXtw_x3dJjJAOoFbRu_?usp=sharing

###  Key Steps
- **Exploratory Data Analysis (EDA):** Missing value analysis, feature distributions, categorical vs numeric feature handling.  
- **Feature Engineering:** Extracted temporal features from `saledate`, encoded categorical variables, and imputed missing values.  
- **Modeling & Validation:**  
  - Used a **time-based split** (train = before 2012, valid = 2012).  
  - Trained and tuned a **Random Forest Regressor**.  
  - Evaluated with R², MAE, and RMSLE.  

###  the Results
- **Validation R²:** 0.87  
- **MAE:** 6108.50  
- **RMSLE:** 0.25  

The model explains ~87% of the variance in bulldozer prices with an average error of ~6k USD.  

###  Feature Importance
Top predictors included: **YearMade, ProductSize, Enclosure, fiSecondaryDesc, Year of Sale**.  
These insights reflect how both machine characteristics and sale timing impact resale prices.

###  Deliverables
- **Notebook:** Complete workflow from raw CSVs to final predictions.  
- **CSV Export:** Predictions on the test set (`my_test_set.csv`).  
- **Visualizations:** Feature importances and distribution plots.  

---
**Takeaway:** This project demonstrates a full end-to-end ML pipeline for tabular data, with a focus on practical modeling, reproducibility, and interpretability.  
