# Customer Churn Prediction Using Machine Learning (Python)

📌 Project Description :
Customer churn prediction is a data science project that identifies customers who are likely to stop using a company’s service. This project uses Python, data analytics, and machine learning techniques to analyze customer behavior and predict churn, helping businesses improve customer retention strategies.

🎯 Objective :
Analyze customer data to understand churn patterns.
Build machine learning models to predict customer churn.
Provide actionable insights to reduce churn and improve business decision‑making.

🧰 Technologies Used :
Programming Language: Python
Libraries:
pandas,
numpy,
matplotlib,
seaborn,
scikit‑learn.

📂 Project Structure :
customer-churn-prediction/
│
├── data/
│   └── Telco-Customer-Churn.csv
│
├── notebooks/
│   ├── 01_data_exploration.ipynb
│   ├── 02_feature_engineering.ipynb
│   └── 03_model_training.ipynb
│
├── src/
│   ├── data_preprocessing.py
│   ├── model.py
│   └── evaluate.py
│
├── results/
│   └── model_metrics.txt
│
├── requirements.txt
└── README.md

📊 Dataset Information :
Dataset Name: Telco Customer.
Source: Kaggle.
Target Variable: Churn (Yes / No).
Description:
The dataset contains customer demographic details, service usage information, and billing data.

🔍 Exploratory Data Analysis (EDA) :
Analyzed churn distribution.
Identified key churn factors such as:
   Contract type,
   Tenure,
   Monthly charges,
   Payment method.
Visualized trends using bar plots and heatmaps.

🛠 Data Preprocessing :
Handled missing and inconsistent values.
Converted categorical variables using encoding.
Scaled numerical features.
Prepared data for machine learning models.

🤖 Machine Learning Models :
The following models were trained and evaluated:
  Logistic Regression,
  Random Forest Classifier.

✅ Model Evaluation :
Accuracy,
Precision,
Recall,
F1‑Score,
Confusion Matrix.
📌 Random Forest performed better and was selected as the final model.  

🏆 Results :
Achieved approximately 85% accuracy,
Identified high‑risk churn customers effectively,
Demonstrated strong business applicability.

🚀 How to Run the Project :
git clone https://github.com/your-username/customer-churn-prediction.git
cd customer-churn-prediction
pip install -r requirements.txt

Run the Jupyter notebooks in the notebooks folder to explore the analysis and models.

📌 Future Enhancements :
Hyperparameter tuning,
Advanced models (XGBoost, LightGBM),
Model deployment using Streamlit or Flask,
Explainability using SHAP values.

👤 Author :
Chandra Sekhar / Vignesh
Data Science & Machine Learning Enthusiast













