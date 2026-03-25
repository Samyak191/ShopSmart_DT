# 🛍️ ShopSmart - Purchase Prediction using Decision Tree

## 📌 Problem Statement
An e-commerce company, ShopSmart, wants to better understand user behavior on its platform and predict which visitors are likely to complete a purchase.

Currently, the company struggles to accurately identify potential buyers, leading to:
- Inefficient marketing strategies  
- Missed revenue opportunities  

The dataset consists of **12,330 user sessions**, where each session represents a unique visitor. It includes a mix of **numerical and categorical features** capturing browsing behavior, time spent, and interactions.

---

## 🎯 Objective
To build a Machine Learning model that:
- Predicts whether a visitor will make a purchase  
- Handles imbalanced data effectively  
- Improves decision-making for targeted marketing  

---

## 🧠 Machine Learning Approach
This is a **Supervised Learning (Classification)** problem.

- Model Used: **Decision Tree Classifier**
- Performance improved using:
  - Feature preprocessing  
  - Handling class imbalance  
  - **Tree pruning to reduce overfitting**  

---

## 🚀 Features
- Exploratory Data Analysis (EDA)  
- Handling missing values  
- Encoding categorical variables  
- Feature scaling (if applied)  
- Model training and evaluation  
- Decision Tree pruning  

---

## 🛠️ Tech Stack
- Python  
- Pandas  
- NumPy  
- Scikit-learn  
- Matplotlib / Seaborn  

---

## 📊 Project Workflow
1. Data Understanding & Exploration (EDA)  
2. Data Cleaning & Preprocessing  
3. Feature Engineering  
4. Handling Imbalanced Dataset  
5. Model Building (Decision Tree)  
6. Model Optimization (Pruning)  
7. Performance Evaluation  

---

## 📈 Evaluation Metrics
- F1 Score (primary metric due to imbalance)  
- Accuracy  
- Precision  
- Recall  
- Confusion Matrix  

👉 Benchmark F1 Score: **0.55**

---

## 📊 Results & Insights
- Model successfully predicts purchase behavior  
- Pruning helped reduce overfitting and improved generalization  
- Achieved improved F1 score compared to baseline model  

👉 (Add your final F1 score here, e.g., **F1 Score: 0.62**)

---

## ▶️ How to Run

1. Install dependencies:
```bash
pip install -r requirements.txt
