# DSA 2.0 Capstone Projects
Capstone projects for Digital SkillUp Africa 2.0 (Data Science and Machine Learning).

- **Group:** 44
- **Members:** None
- **Group leader:** David Fabunmi Toluwalase

## Project 1: Predicting Financial Stress from Mobile Money Data
Predicts the probability that a customer will face liquidity stress in the next 30 days, using six months of mobile money transactions.
- **Method:** 36 engineered trend features, gradient boosting, 5-fold cross-validation, Log Loss and ROC-AUC
- **Result:** combined score 0.2076 (Log Loss 0.2711, ROC-AUC 0.8876), compared with 0.4536 for guessing 15% for everyone
- **Folder:** `project1_financial_stress`

## Project 2: Predicting Climate-Sensitive Deaths
Predicts whether a recorded death in Uganda is climate-sensitive, using age, date and weather.
- **Method:** 13 engineered features, random forest, cross-validation holding out whole locations
- **Result:** combined score [your number, about 0.360], compared with 0.588 for guessing
- **Folder:** `project2_climate_mortality`

## How to run
1. Install Python with pandas, numpy, matplotlib and scikit-learn.
2. Put the program's `train.csv` and `test.csv` in the same folder as the notebook.
3. Open the notebook in Jupyter Lab and choose Kernel, then Restart Kernel and Run All Cells.

The datasets are not included in this repository.