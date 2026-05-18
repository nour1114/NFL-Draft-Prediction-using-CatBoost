# NFL Draft Prediction using CatBoost

This project predicts whether NFL players will be drafted using Machine Learning and advanced feature engineering techniques.

The model was built using CatBoostClassifier with Stratified K-Fold Cross Validation to improve prediction performance and reduce overfitting.

---

# 📊 Project Overview

The goal of this project is to classify NFL players as:
- Drafted (1)
- Not Drafted (0)

using player combine statistics and physical performance data.

---

# 🛠 Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- CatBoost
- Matplotlib
- Seaborn

---

# 📂 Dataset Files

```bash id="n1j2aa"
train.csv
test.csv
sample_submission.csv
⚡ Feature Engineering

Several custom features were created to improve model performance:

Feature	Description
BMI	Weight / Height²
SpeedScore	Weight adjusted by Sprint_40yd
ExplosionScore	Vertical Jump + Broad Jump
AgilityScore	3cone + Shuttle
PowerScore	Bench Press × Vertical Jump

These features help capture athletic performance more effectively than raw statistics alone.

🔄 Machine Learning Pipeline
Data Preprocessing
Missing value handling
Label Encoding categorical variables
Feature Engineering
Validation Strategy
Stratified K-Fold Cross Validation
5 folds
Random seed for reproducibility
Model

CatBoostClassifier with:

2000 iterations
Learning rate = 0.02
Depth = 6
AUC evaluation metric
Early stopping
📈 Evaluation Metric

The project uses:

ROC-AUC Score

AUC measures the model’s ability to distinguish drafted from non-drafted players.

▶️ How to Run
Install dependencies
pip install catboost pandas numpy scikit-learn matplotlib seaborn
Run notebook or script
python main.py
📊 Example Output
Fold 1 AUC: 0.94
Fold 2 AUC: 0.95
Fold 3 AUC: 0.93
Fold 4 AUC: 0.96
Fold 5 AUC: 0.94

FINAL AUC: 0.944
📤 Submission

The model generates:

submission.csv

ready for Kaggle competition submission.

🎯 Key Learning Outcomes

Through this project I practiced:

Feature Engineering
Cross Validation
Classification Problems
CatBoost Optimization
Handling Missing Data
Model Evaluation using AUC
Kaggle Workflow
👨‍💻 Author

Created by Nour Elsayed
