# Customer Churn Prediction

## Project Overview
This project predicts which customers are likely to leave a telecom company (customer churn) using Python and Machine Learning.  
It is a beginner-friendly, end-to-end project demonstrating practical skills in data analytics, data preprocessing, machine learning, and business insights.

---

## Dataset
- **Source:** Kaggle - [Telco Customer Churn](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)  
- **Format:** CSV  
- **Description:** Contains customer information such as tenure, contract type, monthly charges, services subscribed, and churn status (Yes/No).  

---

## Tools & Libraries
- Python 3.x  
- pandas, numpy  
- matplotlib, seaborn (for visualization)  
- scikit-learn (for machine learning)  
- joblib (for saving model)  

---

## Steps Performed

1. **Upload and Load Dataset**
   - Uploaded CSV file in Google Colab
   - Loaded dataset using `pandas.read_csv()`

2. **Exploratory Data Analysis (EDA)**
   - Checked dataset shape, columns, missing values
   - Visualized churn distribution using bar charts

3. **Data Cleaning & Preprocessing**
   - Converted target variable `Churn` from Yes/No to 1/0
   - Dropped unnecessary columns (`customerID`)
   - Converted categorical variables into numeric format using one-hot encoding

4. **Split Dataset**
   - Features (`X`) and target (`y`) separated
   - Split data into training (80%) and testing (20%) sets

5. **Model Building**
   - Built a simple Decision Tree Classifier
   - Alternative: Logistic Regression for comparison

6. **Model Evaluation**
   - Checked accuracy, confusion matrix, and classification report
   - Visualized confusion matrix using heatmap

7. **Feature Importance**
   - Identified key factors influencing churn (e.g., tenure, contract type, monthly charges)
   - Plotted top 10 features

8. **Save Model**
   - Saved trained model using `joblib` for future predictions

---

## Results
- **Model Used:** Decision Tree Classifier  
- **Accuracy:** ~78% (may vary slightly)  
- **Top Features Affecting Churn:** tenure, contract type, monthly charges, total charges, internet service, payment method  

---

## Conclusion
- This project successfully predicts potential customer churn with reasonable accuracy.  
- Key factors influencing churn were identified, which can help the telecom company make business decisions like offering incentives to high-risk customers.  

---


**Resume-Friendly Statement:**  
*"Developed an end-to-end Customer Churn Prediction project using Python and Decision Tree, achieving ~78% accuracy and pr*
