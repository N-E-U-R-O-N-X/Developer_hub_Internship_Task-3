# Clinical Diagnostic Modeling: Heart Disease Risk Prediction

## 📌 Project Overview
This project builds a robust multiclass classification model to predict a patient's risk of heart disease based on clinical and physical metrics. It addresses critical data preprocessing challenges in medical datasets, specifically severe class imbalance, to ensure high-fidelity diagnostic predictions.

## 📊 Dataset Details
* **Source:** Heart Disease UCI Dataset (Kaggle).
* **Clinical Features:** Age, maximum heart rate achieved (`thalach`), chest pain type (`cp`), serum cholesterol, fasting blood sugar, etc.
* **Target Variable:** Transformed into 3 distinct risk categories: Normal (0), Moderate (1), and Severe (2).

## 🛠️ Tech Stack
* **Language:** Python
* **Data Processing & Balancing:** Pandas, Scikit-Learn (`resample`)
* **Machine Learning:** Scikit-Learn (Decision Tree Classifier)
* **Evaluation Metrics:** Accuracy, Confusion Matrix, One-vs-Rest (OvR) ROC-AUC.
* **Visualization:** Seaborn, Matplotlib

## 🔬 Methodology
1. **Data Preprocessing:** Cleaned the clinical data and mapped the original 5 severity levels into a streamlined 3-class system.
2. **Algorithmic Debias (Resampling):** Addressed the inherent imbalance of medical datasets by downsampling the majority class and upsampling the minority class, resulting in a perfectly balanced 33/33/33 distribution to prevent model bias.
3. **Predictive Modeling:** Trained a Decision Tree Classifier with restricted depth hyperparameters to optimize generalization.
4. **Multiclass Evaluation:** Evaluated the model using a 3x3 Confusion Matrix and a One-vs-Rest ROC Curve.
5. **Feature Analysis:** Extracted Gini importance scores from the decision tree to identify which physical metrics drove the model's logic.

## 💡 Key Clinical Insights
* **Feature Importance:** Maximum heart rate (`thalach`) and chest pain type (`cp`) were mathematically identified as the most critical predictors of heart disease severity.
* **Model Efficacy:** The resampling techniques successfully mitigated the risk of the model defaulting to "Normal" predictions.

## 👨‍💻 Author
**Subhan Ali**
* **Email:** subhan034749@gmail.com
