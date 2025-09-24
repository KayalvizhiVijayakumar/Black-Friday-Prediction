# Black-Friday-Predict# 🛍️ Black Friday Sales Prediction

This project aims to predict customer purchase amounts during Black Friday using machine learning techniques. It leverages demographic and behavioral data to build a regression model that can forecast spending patterns.

## 📊 Dataset Overview

The dataset includes:
- `User_ID`: Unique customer ID
- `Product_ID`: Unique product ID
- `Gender`, `Age`, `Marital_Status`: Customer demographics
- `Occupation`, `City_Category`, `Stay_In_Current_City_Years`: Lifestyle indicators
- `Product_Category_1`, `Product_Category_2`, `Product_Category_3`: Product types
- `Purchase`: Amount spent by the customer

## 🔍 Project Goals

- Perform exploratory data analysis (EDA)
- Clean and preprocess the data
- Build and compare multiple regression models
- Evaluate performance using RMSE and R² score
- Deploy the best model (optional)

## 🧰 Tools & Libraries

- Python
- Pandas, NumPy
- Matplotlib, Seaborn
- Scikit-learn
- XGBoost (for advanced regression)

## 🧪 Model Pipeline

1. **Data Cleaning**: Handle missing values and encode categorical variables
2. **Feature Engineering**: Select relevant features
3. **Modeling**: Train models like Linear Regression, Decision Tree, Random Forest, XGBoost
4. **Evaluation**: Use metrics like RMSE and R² to compare performance
5. **Deployment** *(optional)*: Deploy using Flask or Streamlit

## 📈 Results

The XGBoost model achieved the best performance with:
- **RMSE**: _your_value_here_
- **R² Score**: _your_value_here_

## 🚀 How to Run

```bash
# Clone the repo
git clone https://github.com/your-username/black-friday-prediction.git
cd black-friday-prediction

# Install dependencies
pip install -r requirements.txt

# Run the notebook
jupyter notebook BlackFridayPrediction.ipynb

