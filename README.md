# ML Practice with scikit-learn

Beginner machine learning practice using scikit-learn — includes Logistic Regression, Decision Tree, and a customer city-prediction project based on age.

##  Contents

| Notebook | Description |
|---|---|
| `age_wise_city_predict.ipynb` | Main project — predicts a customer's **city based on their age** using Logistic Regression, trained on `customer_data.csv`. |
| `logistic_Regression.ipynb` | Practice notebook exploring Logistic Regression basics (pass/fail prediction based on study hours). |
| `decision_tree.ipynb` | Practice notebook exploring Decision Tree Classifier basics (purchase prediction based on price). |
| `customer_data.csv` | Dataset containing customer details (age, gender, city, state, join date, etc.) used for the city-prediction project. |

##  Main Project: Age-wise City Prediction

This project trains a Logistic Regression model to predict a customer's **city** based on their **age**, using average age per city derived from `customer_data.csv`.

**Workflow:**
1. Load and clean the customer dataset
2. Group data by city and compute average age per city
3. Train a Logistic Regression model (`age` → `city`)
4. Predict city for new/unseen age values (including multiple inputs via user input)

##  Tech Stack

- Python
- pandas
- scikit-learn (Logistic Regression, Decision Tree Classifier)
- Jupyter Notebook

##  How to Run

1. Clone the repository
   ```bash
   git clone <repo-url>
   cd <repo-folder>
   ```
2. Install dependencies
   ```bash
   pip install pandas scikit-learn jupyter
   ```
3. Launch Jupyter Notebook
   ```bash
   jupyter notebook
   ```
4. Open `age_wise_city_predict.ipynb` and run the cells.

##  Notes

This repository is for learning and practicing core machine learning concepts (classification with Logistic Regression and Decision Trees) using scikit-learn.

## 📄 License

Feel free to use this project for learning purposes.
