# ClarifAI - Self-Explaining AI System

## 📌 Overview
The **Self-Explaining AI System** is a web-based tool designed to make machine learning model predictions **transparent** and **interpretable** for users.  
It allows users to **upload datasets and models**, processes them, and generates **human-understandable explanations** for predictions using **SHAP (SHapley Additive exPlanations)**.  
This system helps data scientists, business analysts, and decision-makers understand **why a model made a particular decision**, thereby increasing trust and enabling better debugging.

---

## 🚀 Features
- **Dataset Upload & Preprocessing**  
  Upload your dataset in CSV format, automatically handle missing values, encoding, and scaling.
  
- **Automatic Model Handling**  
  Works with built-in ML models or allows the user to upload a trained model.

- **SHAP-based Interpretability**  
  Generates **global** and **local** explanations for model predictions.

- **Model Performance Metrics**  
  Displays accuracy, precision, recall, F1-score, and confusion matrix.

- **Interactive Visualizations**  
  Plots SHAP summary plots, dependence plots, and force plots for better interpretation.

---

## 📂 Workflow

### 1️⃣ Upload Dataset
- **Why?**  
  The system needs structured data to train or test models.
- **How?**  
  User uploads a `.csv` file via the UI.  
  The backend validates the file and loads it into a DataFrame.

---

### 2️⃣ Data Preprocessing
- **Why?**  
  Machine learning models cannot handle raw data directly — preprocessing ensures data is clean and usable.
- **How?**
  1. **Handling Missing Values** – Fill or drop missing values depending on the feature type.
  2. **Encoding Categorical Data** – Convert categories to numbers (One-Hot Encoding / Label Encoding).
  3. **Feature Scaling** – Standardize numerical features to ensure consistent model training.

---

### 3️⃣ Model Selection / Upload
- **Options:**
  - **Built-in Models** (e.g., Random Forest, XGBoost, Logistic Regression).
  - **User-uploaded Model** in `.pkl` format.
  
---

### 4️⃣ Model Training (if no model is uploaded)
- Trains the selected algorithm on the processed dataset.
- Saves the trained model for future use.

---

### 5️⃣ Model Evaluation
- Displays metrics like:
  - **Accuracy**
  - **Precision**
  - **Recall**
  - **F1-Score**
- Shows **confusion matrix** for classification tasks.

---

### 6️⃣ SHAP Explanation Generation
- **Why SHAP?**  
  SHAP provides **both global and local interpretability** based on game theory.
  
- **How it Works:**
  - Treats each feature as a "player" in a cooperative game.
  - Calculates **Shapley values**, which represent each feature's contribution to the prediction.
  - **Global Explanation** – Summary plot showing feature importance across the dataset.
  - **Local Explanation** – Force plot showing feature impact for a single prediction.

---

### 7️⃣ Visualization
- **SHAP Summary Plot** – Overall feature importance and distribution of effects.
- **Dependence Plot** – Shows how a single feature affects predictions in the presence of another.
- **Force Plot** – Individual prediction explanation.

---

## 🔍 Example Use Case
Imagine a **loan approval prediction model**:
- You upload the dataset of past applications.
- The model predicts if a new applicant should be approved.
- SHAP shows that **income** and **credit score** had the largest positive impact, while **loan amount** had a negative impact.
- You can now **justify** the decision to stakeholders.



## 🛠️ Tech Stack
- **Backend:** Django / FastAPI
- **Frontend:** React.js (optional)
- **ML/Explainability:** scikit-learn, SHAP, pandas, numpy, matplotlib
- **Other:** SMOTE (imbalanced-learn), joblib


## 📜 License
This project is licensed under the MIT License.
