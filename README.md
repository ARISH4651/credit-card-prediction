#  Credit Card Fraud Detection

##  Project Overview
Credit card fraud is a major concern in the financial industry. This project uses **machine learning** to detect fraudulent credit card transactions based on anonymized transaction data.

The dataset is highly **imbalanced** (fraud cases are <0.2%), making it a real challenge for classification models. We handle this with proper preprocessing and evaluation techniques.

---

## Dataset
- **Source**: [Kaggle]
- **Records**: 284,807 transactions  
- **Fraud Cases**: 492 (0.172%)  
- **Features**:  
  - `Time`: Seconds elapsed between each transaction  
  - `V1 … V28`: PCA-transformed confidential features  
  - `Amount`: Transaction amount  
  - `Class`: Target (0 = Genuine, 1 = Fraud)  

---

##  Exploratory Data Analysis
- Fraud vs Non-Fraud distribution → Highly imbalanced  
- Transaction amount patterns → Fraud tends to be smaller amounts  
- Correlation matrix → PCA features carry important signals  

---

## ⚙ Preprocessing
- Scaled `Amount` and `Time`  
- Handled class imbalance using:
  - under undersampling
- Train-test split (80-20)  

---

##  Models Used
- Logistic Regression (baseline)  

---

##  Evaluation Metrics
Since dataset is imbalanced, we used:
- Accuracy   

---

##  Results
Achieved high accuracy in logisticRegression [94%]

---

##  Conclusion
This project demonstrates how **machine learning** can be applied to **real-world fraud detection**, helping financial institutions reduce risk and prevent losses.

---

##  Future Work
- Try Deep Learning (ANN, Autoencoders)  
- Implement real-time fraud detection with streaming data  
- Explore ensemble learning approaches  



