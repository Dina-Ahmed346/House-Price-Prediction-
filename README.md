# 🏠 House Sales Prediction

A machine learning project that predicts house sale prices using various regression algorithms. The project focuses on data preprocessing, feature engineering, model comparison, and performance evaluation to build an accurate house price prediction model.

---

## 📌 Project Overview

House prices are influenced by many factors such as location, size, number of rooms, and property condition. This project applies machine learning techniques to estimate house sale prices based on these features.

The workflow includes:

- Data cleaning and preprocessing
- Exploratory Data Analysis (EDA)
- Feature Engineering
- Model Training
- Model Evaluation
- Performance Comparison

---

## 🚀 Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## 📂 Dataset

The dataset contains various features describing residential houses, including:

- Number of bedrooms
- Number of bathrooms
- Living area
- Lot area
- Number of floors
- House condition
- Year built
- Garage information
- Location-related features

Target Variable:

- **Sale Price**

---

## 🔍 Data Preprocessing

The following preprocessing steps were performed:

- Removed duplicate records
- Handled missing values
- Feature selection
- Feature engineering
- Data visualization
- Train-Test Split

---

## 🤖 Machine Learning Models

Several regression models were implemented and compared:

- Linear Regression
- Decision Tree Regressor
- Random Forest Regressor

Hyperparameter tuning was applied to improve model performance.

---

## 📊 Model Evaluation

Evaluation metrics:

- R² Score
- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)

### Final Model

**Random Forest Regressor**

Performance:

- **R² Score:** **0.92**

The Random Forest model achieved the best performance among all tested models.

---

## 📈 Data Visualization

The project includes several visualizations such as:

- Correlation Heatmap
- Feature Distribution
- House Price Distribution
- Scatter Plots
- Feature Importance

---

## 💡 Key Features

- End-to-end machine learning pipeline
- Data preprocessing and cleaning
- Feature engineering
- Model comparison
- Performance evaluation
- Data visualization

---

## 📁 Project Structure

```
House-Sales-Prediction/
│
├── data/
│   ├── train.csv
│   └── test.csv
│
├── notebooks/
│   └── House_Sales_Prediction.ipynb
│
├── images/
│
├── requirements.txt
│
├── README.md
│
└── model.pkl
```

---

## ▶️ How to Run

1. Clone the repository

```bash
git clone https://github.com/yourusername/House-Sales-Prediction.git
```

2. Navigate to the project directory

```bash
cd House-Sales-Prediction
```

3. Install dependencies

```bash
pip install -r requirements.txt
```

4. Run the Jupyter Notebook

```bash
jupyter notebook
```

---

## 🎯 Results

- Built and compared multiple regression models.
- Improved the preprocessing pipeline to reduce training time by **20%**.
- Achieved an **R² Score of 0.92** using the Random Forest Regressor.
- Identified the most influential features affecting house prices through feature importance analysis.

---

## 👩‍💻 Author

**Dina Ahmed**

- LinkedIn: www.linkedin.com/in/dinaahmed88ab38273
- GitHub: https://github.com/Dina-Ahmed346
