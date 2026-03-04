
# 🏥 Healthcare Premium Prediction (Machine Learning)

## 📌 Project Overview

This project predicts **healthcare insurance premium costs** based on a person's demographic, lifestyle, and medical information.
It uses **Machine Learning regression models** to estimate the premium amount.

The application also includes a **Streamlit web interface** where users can input their details and instantly get a predicted insurance premium.

---

## 🚀 Features

* Predict healthcare insurance premium using ML models
* Interactive **Streamlit web application**
* Data preprocessing and feature engineering
* Risk score calculation based on medical history
* One-hot encoding for categorical variables
* Min-Max normalization for risk scores
* Model prediction for different age groups

---

## 🧠 Machine Learning Workflow

1. Data Cleaning
2. Feature Engineering
3. Risk Score Calculation
4. Data Normalization
5. Model Training
6. Model Evaluation
7. Model Deployment with Streamlit

---

## 📊 Features Used in the Model

| Feature               | Description                   |
| --------------------- | ----------------------------- |
| Age                   | Age of the individual         |
| Number of Dependants  | Number of dependents          |
| Income (Lakhs)        | Annual income                 |
| Insurance Plan        | Bronze / Silver / Gold        |
| Genetic Risk          | Risk based on medical history |
| Normalized Risk Score | Scaled risk score             |
| Gender                | Male / Female                 |
| Region                | Location of residence         |
| Marital Status        | Married / Unmarried           |
| BMI Category          | Body Mass Index category      |
| Smoking Status        | Smoking habits                |
| Employment Status     | Type of employment            |

---

## ⚙️ Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* Streamlit
* Matplotlib / Seaborn


## 🖥️ Streamlit Application

The Streamlit interface allows users to input:

* Age
* Dependents
* Income
* Medical history
* BMI category
* Smoking status
* Region
* Employment status

The model then predicts the **estimated insurance premium**.

---

## ▶️ How to Run the Project

### 1️⃣ Clone the repository

```
git clone https://github.com/yourusername/healthcare-premium-prediction.git
```

### 2️⃣ Navigate to project folder

```
cd healthcare-premium-prediction
```

### 3️⃣ Install dependencies

```
pip install -r requirements.txt
```

### 4️⃣ Run Streamlit App

```
streamlit run main.py
```

---

## 📈 Example Prediction

User Input:

* Age: 30
* Dependents: 2
* Income: 12 Lakhs
* Smoking Status: Occasional
* BMI Category: Overweight

Predicted Premium:

```
₹ 23,450
```

---

## 📌 Future Improvements

* Add more ML models (Random Forest, XGBoost)
* Improve feature engineering
* Deploy on cloud platforms
* Add model explainability (SHAP)

---

## 👨‍💻 Author

**Rashid**

Aspiring Machine Learning Engineer

---

