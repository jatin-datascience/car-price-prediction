# 🚗 Ford Car Price Prediction using Machine Learning

A Machine Learning project that predicts the price of Ford cars based on their specifications such as model, year, mileage, fuel type, transmission, engine size, and other features. The project includes Exploratory Data Analysis (EDA), data preprocessing, feature engineering, model training, and performance evaluation using Linear Regression.

---

## 📌 Project Overview

Car price prediction is a regression problem where the goal is to estimate the selling price of a vehicle using its features.

This project demonstrates the complete Machine Learning pipeline:

- Data Loading
- Exploratory Data Analysis (EDA)
- Data Cleaning
- Feature Encoding
- Feature Scaling
- Model Training
- Model Evaluation

---

## 📊 Dataset

**Dataset:** Ford Used Car Dataset

The dataset contains information about Ford vehicles, including:

- Model
- Year
- Price (Target Variable)
- Transmission
- Mileage
- Fuel Type
- Tax
- MPG
- Engine Size

---

## ⚙️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

## 📁 Project Structure

```
Ford-Car-Price-Prediction/
│
├── Ford_Car_Price_Prediction.ipynb
├── ford.csv
├── README.md
└── requirements.txt
```

---

## 📈 Exploratory Data Analysis (EDA)

The following visualizations were performed:

- Price Distribution
- Correlation Heatmap
- Price vs Year
- Price vs Mileage
- Price vs Engine Size
- Price vs Transmission
- Price vs Fuel Type
- Price vs Model

These visualizations help understand feature relationships and detect trends in the dataset.

---

## 🔄 Data Preprocessing

The preprocessing pipeline includes:

- Handling categorical features
- One-Hot Encoding
- Label Encoding
- Feature Scaling using StandardScaler
- Train-Test Split

---

## 🧠 Feature Engineering

### Categorical Features

- Model
- Transmission
- Fuel Type

Encoding methods:

- One-Hot Encoding
- Label Encoding (for comparison)

### Numerical Features

- Year
- Mileage
- Tax
- MPG
- Engine Size

Numerical features are standardized using **StandardScaler**.

---

## 🤖 Machine Learning Model

### Linear Regression

The project uses **Linear Regression** to predict car prices based on vehicle specifications.

---

## 📊 Model Evaluation

The model is evaluated using:

- R² Score
- Adjusted R² Score
- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)

These metrics help measure the accuracy and performance of the regression model.

---

## 🚀 Installation

### Clone the Repository

```bash
git clone https://github.com/yourusername/Ford-Car-Price-Prediction.git
```

### Navigate to Project Folder

```bash
cd Ford-Car-Price-Prediction
```

### Install Required Libraries

```bash
pip install -r requirements.txt
```

---

## ▶️ Run the Notebook

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open:

```
Ford_Car_Price_Prediction.ipynb
```

Run all cells sequentially.

---

## 📦 Required Libraries

Install all dependencies:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
```

Or create a `requirements.txt` file:

```text
numpy
pandas
matplotlib
seaborn
scikit-learn
jupyter
```

---

## 📌 Features Used for Prediction

- Model
- Year
- Transmission
- Mileage
- Fuel Type
- Tax
- MPG
- Engine Size

**Target Variable**

- Price

---

## 📈 Machine Learning Workflow

```
Load Dataset
      │
      ▼
Exploratory Data Analysis
      │
      ▼
Data Preprocessing
      │
      ▼
Feature Encoding
      │
      ▼
Feature Scaling
      │
      ▼
Train-Test Split
      │
      ▼
Linear Regression Model
      │
      ▼
Model Evaluation
      │
      ▼
Price Prediction
```

---

## 🔮 Future Improvements

- Random Forest Regressor
- Decision Tree Regressor
- XGBoost Regressor
- LightGBM
- Hyperparameter Tuning
- Cross Validation
- Feature Selection
- Model Deployment using Streamlit
- REST API using FastAPI

---

## 🎯 Learning Outcomes

This project demonstrates:

- Data Analysis
- Data Visualization
- Feature Engineering
- Categorical Encoding
- Feature Scaling
- Regression Modeling
- Performance Evaluation
- Machine Learning Pipeline

---

## 👨‍💻 Author

**Jatin Jangid**

**B.Tech – Artificial Intelligence & Data Science**

**Skills:** Python, Machine Learning, Data Analysis, SQL, Scikit-learn, Generative AI

---

## ⭐ Support

If you found this project useful, consider giving it a ⭐ on GitHub.

---

## 📄 License

This project is developed for educational and portfolio purposes.