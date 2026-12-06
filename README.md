# **Employee Attrition Prediction & Retention Analytics**

## 📌 Project Overview

This project focuses on analyzing employee attrition patterns and developing Machine Learning models to identify employees who may be at risk of leaving an organization.

The system uses employee-related information such as job satisfaction, salary, work experience, overtime, business travel, and other workplace factors to understand attrition patterns and generate predictive insights.

The project aims to support better HR decision-making through Data Analysis, Machine Learning, and interactive data visualization.

## 🎯 Project Objectives

- Analyze employee attrition patterns.
- Perform data cleaning and preprocessing.
- Conduct Exploratory Data Analysis (EDA).
- Identify factors associated with employee attrition.
- Perform statistical and descriptive analysis.
- Develop Machine Learning models for attrition prediction.
- Evaluate and compare model performance.
- Identify important features associated with employee attrition.
- Generate employee attrition risk scores.
- Develop an interactive Power BI dashboard for HR analytics.

## 🛠️ Technologies Used

| Category                | Technologies                            |
| ----------------------- | --------------------------------------- |
| Programming Language    | Python                                  |
| Data Analysis           | Pandas, NumPy                           |
| Data Visualization      | Matplotlib, Seaborn                     |
| Machine Learning        | Scikit-learn, XGBoost                   |
| Data Processing         | Feature Engineering, Data Preprocessing |
| Dashboard               | Microsoft Power BI (In Progress)        |
| Development Environment | Visual Studio Code, Jupyter Notebook    |

## 📊 Project Workflow

1. Data Collection
2. Data Cleaning and Preprocessing
3. Exploratory Data Analysis (EDA)
4. Statistical Analysis
5. Feature Engineering
6. Machine Learning Model Development
7. Model Training and Testing
8. Model Evaluation
9. Feature Importance Analysis
10. Employee Attrition Risk Analysis
11. Power BI Dashboard Development (Planned)

## 🤖 Machine Learning Models

The following Machine Learning algorithms were implemented and evaluated:

- Logistic Regression
- Random Forest Classifier
- XGBoost Classifier

Logistic Regression demonstrated the highest recall and ROC-AUC among the evaluated models, making it a suitable candidate when identifying employees at risk of leaving is the primary objective.

## 📈 Model Performance

The models were evaluated using the following metrics:

| Evaluation Metric | Logistic Regression | Random Forest | XGBoost |
| ----------------- | ------------------: | ------------: | ------: |
| Accuracy          |              75.51% |        81.97% |  84.69% |
| Precision         |              35.63% |        42.50% |  52.78% |
| Recall            |              65.96% |        36.17% |  40.43% |
| F1-Score          |              46.27% |        39.08% |  45.78% |
| ROC-AUC           |              80.35% |        77.04% |  76.40% |

### Model Evaluation

- Accuracy measures the overall proportion of correct predictions.
- Precision measures how many predicted attrition cases were actually attrition cases.
- Recall measures how many actual attrition cases were correctly identified.
- F1-Score balances precision and recall.
- ROC-AUC measures the model's ability to distinguish between attrition classes.

Logistic Regression achieved a recall of 65.96% and ROC-AUC of 80.35%.

It was considered the preferred candidate because identifying employees who may leave is an important objective of this project.

## 📉 Power BI Dashboard

An interactive Power BI dashboard is to present important HR analytics findings and employee attrition insights.

The dashboard will include:

- Total Employee Count
- Overall Attrition Rate
- Employees Who Left
- Employees Retained
- Department-wise Attrition Analysis
- Job Role-wise Attrition Analysis
- Gender-wise Attrition Analysis
- Marital Status-wise Attrition Analysis
- Attrition vs Overtime Analysis
- Employee Filtering using Interactive Slicers

## 🎯 Project Outcomes

The project demonstrates the practical application of Data Science and Machine Learning techniques to employee attrition analysis.

Key outcomes include:

- Analyzed employee attrition patterns using 1,470 employee records.
- Identified workplace factors associated with employee attrition.
- Performed Exploratory Data Analysis to discover meaningful patterns.
- Developed and compared three Machine Learning classification models.
- Achieved a 65.96% recall using Logistic Regression.
- Achieved an ROC-AUC score of 80.35% using Logistic Regression.
- Identified important features associated with employee attrition.
- Generated employee attrition risk scores for analytical purposes.
- Established a foundation for an interactive HR analytics dashboard.

## ⚠️ Project Limitations

Despite providing useful insights, the project has certain limitations:

1. **Dataset Dependency:** The analysis depends on the quality and characteristics of the available HR dataset.
2. **Class Imbalance:** The dataset contains fewer employees who left than employees who stayed, which can affect model performance.
3. **Limited Generalization:** The dataset may not represent employee behavior across all organizations and industries.
4. **External Factors:** Personal circumstances, organizational changes, management practices, and market conditions may influence employee decisions but are not fully represented in the dataset.
5. **Model Limitations:** Model performance may vary when applied to different organizations or datasets.
6. **Prediction Limitations:** Model-generated risk scores are estimates and do not guarantee that an employee will leave an organization.

## 🚀 Future Scope

The project can be further improved through the following developments:

1. **Advanced Machine Learning Models:** Explore additional classification algorithms and advanced ensemble techniques.
2. **Hyperparameter Optimization:** Apply systematic hyperparameter tuning and cross-validation to improve model performance.
3. **Explainable AI:** Integrate SHAP or other explainability techniques to understand individual predictions.
4. **Interactive Dashboard:** Complete the Power BI dashboard with HR analytics, employee insights, and interactive filters.
5. **Real-Time Prediction:** Develop a system that allows HR professionals to enter employee information and generate attrition risk estimates.
6. **Model Deployment:** Develop a web-based application using Flask or Streamlit.
7. **Continuous Improvement:** Retrain and evaluate models using updated employee datasets.

## 💡 Key Learnings

Through this project, I gained practical experience in:

- Data Cleaning and Preprocessing
- Exploratory Data Analysis
- Statistical Analysis
- Feature Engineering
- Classification Algorithms
- Machine Learning Model Development
- Model Training and Testing
- Model Evaluation
- Handling Imbalanced Datasets
- Feature Importance Analysis
- Predictive Analytics
- HR Data Analysis
- Business Insights and Decision Support
The predictions and insights generated by this project should not be treated as definitive judgments about individual employees or used as the sole basis for employment decisions.
