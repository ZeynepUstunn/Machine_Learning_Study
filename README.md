# 📈 Advertising Sales Prediction: A Regression Analysis

This project explores the relationship between advertising expenditures (TV, Radio, Newspaper) and sales performance. By comparing multiple regression techniques, the goal is to optimize marketing budget allocation and predict future sales trends.

## 📊 Project Overview
Developed as part of a machine learning study, this project evaluates the effectiveness of three different regression models on the `advertising.csv` dataset. It includes comprehensive data preprocessing, hyperparameter tuning, and detailed performance visualization.

## 🛠️ Key Technical Features
* **Exploratory Data Analysis (EDA):** Initial review of statistics and missing values.
* **Data Preprocessing:** Feature scaling using `StandardScaler` to ensure model stability across different budget magnitudes.
* **Linear Regression:** Baseline modeling complemented by 5-fold cross-validation to ensure generalization.
* **Regularization Techniques:**
    * **Ridge Regression:** L2 regularization with hyperparameter tuning via `GridSearchCV` (alpha=0.01).
    * **Lasso Regression:** L1 regularization with hyperparameter tuning ($\alpha=0.1$) for automated feature selection.
* **Performance Comparison:** Evaluation using RMSE, MAE, and $R^2$ metrics across all models.

## 📉 Model Results

| Regression Model | RMSE | MAE | R^2 |
| **Linear Regression** | 1.7816 | 1.4608 | 0.8994 |
| **Ridge Regression** | 1.7817 | 1.4608 | 0.8994 |
| **Lasso Regression** | 1.7919 | 1.4617 | 0.8983 |



## 💡 Key Findings & Strategy
* **TV Dominance:** TV advertising has the strongest and most consistent impact on sales.
* **Radio Support:** Radio serves as a reliable secondary channel, positively contributing to sales growth.
* **Feature Selection via Lasso:** Lasso successfully identified **Newspaper** advertising as a redundant feature by shrinking its coefficient to exactly zero.
* **Strategic Insight:** For maximum ROI, marketing budgets should prioritize TV and Radio. The budget currently allocated to Newspaper ads should be reallocated to these high-performing channels.


## 📂 Project Structure
* `advertising.ipynb`: The complete Jupyter Notebook containing the code and analysis.
* `advertising.csv`: The dataset used for modeling.
* `Regression_Report_Merve_Çankaya_Zeynep_Üstün.pdf`: A detailed analytical report summarizing the project findings and visualizations.

