# NFL Draft Prediction using CatBoost

A machine-learning project that predicts whether an NFL player will be drafted, using player combine statistics and engineered performance features.

## Problem

This is a binary classification task:

- `1`: Drafted
- `0`: Not drafted

The project uses a `CatBoostClassifier` and Stratified K-Fold cross-validation to evaluate model performance.

## Tech Stack

- Python
- Pandas and NumPy
- Scikit-learn
- CatBoost
- Matplotlib and Seaborn

## Repository Contents

| File | Description |
|---|---|
| `NFL_Draft_Prediction_Baseline.ipynb` | Notebook containing the modeling workflow |
| `train.csv` | Training dataset |
| `test.csv` | Test dataset |
| `sample_submission.csv` | Competition submission template |
| `submission.csv` | Generated prediction file |

## Feature Engineering

The notebook explores derived features intended to represent player athletic performance:

| Feature | Description |
|---|---|
| BMI | Weight relative to height squared |
| SpeedScore | Weight adjusted by 40-yard sprint time |
| ExplosionScore | Combination of vertical and broad jump measurements |
| AgilityScore | Combination of 3-cone and shuttle measurements |
| PowerScore | Combination of bench press and vertical jump measurements |

## Modeling Workflow

1. Load and inspect the training and test data.
2. Handle missing values and encode categorical variables.
3. Create engineered performance features.
4. Train a CatBoost classification model.
5. Evaluate using Stratified 5-Fold cross-validation and ROC-AUC.
6. Generate predictions in `submission.csv`.

### Model Configuration

The documented configuration includes:

- 2,000 iterations
- Learning rate: 0.02
- Depth: 6
- Evaluation metric: AUC
- Early stopping

## Reported Results

The original project notes report the following fold scores:

| Fold | ROC-AUC |
|---|---:|
| 1 | 0.94 |
| 2 | 0.95 |
| 3 | 0.93 |
| 4 | 0.96 |
| 5 | 0.94 |
| **Reported final score** | **0.944** |

These are the scores recorded in the project notes. Re-run the notebook to reproduce the results in your environment. The reported final value should be interpreted in the context of the notebook's validation procedure, not as a guaranteed test-set score.

## Run the Project

Create and activate a virtual environment, then install the dependencies:

```bash
python -m venv .venv
# Windows
.venv\\Scripts\\activate
# macOS / Linux
source .venv/bin/activate

pip install catboost pandas numpy scikit-learn matplotlib seaborn jupyter
jupyter notebook NFL_Draft_Prediction_Baseline.ipynb
```

## Output

The notebook generates `submission.csv`, formatted for the competition submission workflow.

## Notes

- The dataset files are included in this repository.
- Confirm the dataset's original source and competition rules before redistributing or reusing the data.
- Feature definitions and evaluation results should be validated by rerunning the notebook.

## Author

Nour Elsayed
