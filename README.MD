## Students Social Media Addiction Project

📌 **Project Overview**

This project investigates the impact of social media usage on students’ academic performance using machine learning techniques.  
Two different datasets were used during the project:

1. **Airport Dataset** – used for initial experimentation and model comparison practice.
2. **Students Social Media Addiction Dataset** – used as the **main dataset** for training, evaluation, and final conclusions.

The primary objective is to classify whether social media usage affects academic performance using supervised learning models.
  
----

🎯 **Key Learning Objectives**

- Apply end-to-end machine learning pipelines.
- Compare multiple models using cross-validation.
- Understand the impact of dataset characteristics on model performance.
- Justify model selection based on accuracy and stability.
- Practice reproducible and well-documented machine learning workflows.


----
### 📊 Datasets Used

 **1️⃣ Airport Dataset (Exploratory)**

- Used for early-stage experimentation and model comparison.
- Models applied:
  - Random Forest
  - HistGradientBoosting
- Results showed **high and very similar performance**, with a slight advantage for Gradient Boosting:
```
Random Forest Accuracy: 0.956 ± 0.002
HistGradientBoosting Accuracy: 0.959 ± 0.003
```

➡️ This dataset was **not used for final conclusions**, but helped validate modeling and evaluation techniques.

---

**2️⃣ Students Social Media Addiction Dataset (Main Dataset)
This dataset was used for **final modeling, evaluation, and conclusions****

**Overview:**
- Anonymized survey data on students’ social media behavior and life outcomes.
- Covers multiple countries and academic levels.
- Each row represents one student.

**Target Variable:**
- `Affects_Academic_Performance` (Binary classification: Yes / No)
--- 
### 🔍 Dataset Features

- `Student_ID`: Unique identifier for each student  
- `Affects_Academic_Performance`: Target variable  
- `Avg_Daily_Usage_Hours`: Average daily social media usage  
- `Sleep_Hours_Per_Night`: Sleep duration  
- `Mental_Health_Score`: Mental health assessment  
- `Conflicts_Over_Social_Media`: Conflicts caused by social media  
- `Addicted_Score`: Level of social media addiction  
- Other demographic and behavioral features  

---
### 🛠️ Methodology

**Step-by-Step** 
1. **Data Loading & Exploration**
 
   - Read the CSV file.
   - Inspect data using `head()`, `info()`, and `describe()`.

2. **Preprocessing**
   - Encode categorical features using `OrdinalEncoder`.
   - Drop non-informative columns such as `Student_ID`.
   - Prepare pipelines for clean and reproducible preprocessing.

3. **Modeling**
   - Train two classifiers:
     - Decision Tree
     - Random Forest
   - Use cross-validation to evaluate performance.

4. **Evaluation & Model Selection**
   - Compare mean accuracy and standard deviation.
   - Select the model with better generalization and stability.

## 📈 Results (Main Dataset)

Cross-validated accuracy results:
```
Decision Tree Classifier: 0.757 ± 0.225

Random Forest Classifier: 0.780 ± 0.180
```

💡 **Insights from the Dataset**

- Higher social media usage often correlates with lower academic performance.  
- Sleep duration and mental health are strong predictive features.
- Random Forest consistently outperforms Decision Tree in:
  - Accuracy
  - Stability
  - Robustness to data variation  
  
## 🏆 Final Model Selection

**Random Forest** was selected as the final model because it:
- Achieves higher mean accuracy.
- Is more stable across cross-validation folds.
- Reduces overfitting compared to a single Decision Tree.

**Decision Tree** remains useful for:
- Quick experimentation
- Interpretability and visualization

---

## 📚 Sources

- **Fun-MOOC – Machine Learning with scikit-learn (INRIA)**  
  Used as the main learning reference for pipelines, cross-validation, and model comparison.  
  https://lms.fun-mooc.fr/courses/course-v1:inria+41026+session04/

- **Kaggle Dataset – Students Social Media Addiction**  
  Main dataset used for training, evaluation, and final conclusions.  
  https://www.kaggle.com/datasets/aminasalamt/social-media-dataset-2025

