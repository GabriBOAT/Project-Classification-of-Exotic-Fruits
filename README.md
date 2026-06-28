# 🍍 Exotic Fruit Classification

A machine-learning project that classifies **exotic fruits** into 5 categories
— *apple, banana, orange, grape, kiwi* — using a **K-Nearest Neighbors (KNN)**
classifier built with scikit-learn.

This is an educational project covering the full ML workflow: exploratory data
analysis, data cleaning, preprocessing, model training and evaluation.

---

## 🎯 Goal

Predict the type of fruit from physical measurements (weight, length, diameter,
skin hardness, sweetness) using a supervised classification model.

---

## 📊 Dataset

`fruits.csv` — 500 observations, perfectly balanced:

- **5 categories** (apple, banana, orange, grape, kiwi)
- **100 observations per category**
- **Features:** weight (g), average length (mm), average diameter (mm),
  skin hardness (1–10), sweetness (1–10)
- **Target:** `Frutto` (fruit type)

---

## 🧱 Project structure

```
Project-Classificazione_frutti_esotici/
├── EsoticFruitClassification.ipynb   # main notebook (full ML workflow)
├── fruits.csv                        # dataset
└── README.md
```

---

## 🔄 Workflow

### 1. Exploratory Data Analysis (EDA)
- Inspected the dataset with `head`, `info`, `describe`.
- **Fixed a column-naming error**: the *length* and *diameter* columns were
  swapped, so they were renamed to restore consistency.
- Verified the dataset has **no missing values** and is **perfectly balanced**.
- Visualized feature distributions (histograms), per-fruit comparisons (boxplots)
  and out-of-range values (highlighted in red).

### 2. Data Cleaning
- Defined expected ranges for each feature.
- Found out-of-range values mainly in **skin hardness** (max should be 10).
- **Strategy chosen: replace outliers with the median** — after testing 3 approaches:
  - *Removal* → worse performance (Acc 73.9%, Log Loss 0.89) ❌
  - *Median replacement* → best performance (Acc 80%, Log Loss 0.39), no data loss ✅

### 3. Preprocessing
- Split features (`X`) and target (`y`).
- Applied **MinMax normalization** to bring all features onto a common scale.

### 4. Model Training — KNN
- Trained a **K-Nearest Neighbors** classifier.
- Tuned the hyperparameter **K** testing values from 1 to 50, using accuracy,
  log loss and **5-fold cross-validation**.

| n_neighbors | Acc Train | Acc Test | Log Loss Test | Note |
|-------------|-----------|----------|---------------|------|
| 5  | 0.880 | 0.800 | 1.76 | Severe overfitting |
| 10 | 0.840 | 0.800 | 0.42 | Slight overfitting |
| **20** | **0.835** | **0.800** | **0.39** | ✅ Best generalization |

➡️ **Final choice: K = 20** (best train/test balance, lowest and most stable log loss).

### 5. Evaluation
- **Overall accuracy: ~80%.**
- Per-class performance (classification report + bar chart):
  - **100%** on *banana* and *grape*
  - **76–88%** on *kiwi*
  - **52–57%** on *orange* and *apple* (the hardest to separate)
- **Confusion matrix** to visualize correct vs. wrong predictions.

---

## 🚀 How to run

```bash
# 1) Clone the repository
git clone https://github.com/GabriBOAT/Exotic-Fruit-Classification.git
cd Exotic-Fruit-Classification

# 2) Install dependencies
pip install pandas matplotlib seaborn scikit-learn

# 3) Open and run the notebook
jupyter notebook EsoticFruitClassification.ipynb
```

> Make sure `fruits.csv` is in the same folder as the notebook.

---

## 🛠️ Tech stack

- **Python**
- **pandas** — data manipulation
- **matplotlib** / **seaborn** — visualization
- **scikit-learn** — KNN model, preprocessing, metrics

---

## 📜 License

Educational project — free to use and modify.

