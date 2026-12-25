# 🧪 Task 01 — Data Preparation and Baseline

### Data Science & Machine Learning Internship

A beginner-level machine learning project establishing a simple classification baseline using the Wine dataset from Scikit-learn.

---

## 📌 1. Project Overview

The objective of this project is to prepare a public dataset, perform a proper training and testing split, build a simple baseline classifier, and evaluate its performance using accuracy.

Rather than immediately applying complex machine learning algorithms, this project establishes a reference score that future models should aim to outperform.

## 🍷 2. Dataset Description

**Dataset:** Wine Recognition Dataset  
**Source:** Scikit-learn (`sklearn.datasets.load_wine()`)

| Dataset Property | Value |
|---|---:|
| Total observations | 178 |
| Numerical features | 13 |
| Target classes | 3 |
| Training observations | 142 |
| Testing observations | 36 |
| Training proportion | 80% |
| Testing proportion | 20% |

The dataset contains chemical measurements of wine samples, with the objective of classifying them into three different classes.

### Dataset Features

The 13 input features include:

- Alcohol
- Malic acid
- Ash
- Alcalinity of ash
- Magnesium
- Total phenols
- Flavanoids
- Nonflavanoid phenols
- Proanthocyanins
- Colour intensity
- Hue
- OD280/OD315 of diluted wines
- Proline

---

## ⚙️ 3. Project Workflow

![Machine Learning Workflow](workflow.png)

The project follows five fundamental steps:

1. Load the Wine dataset.
2. Split the dataset into training and testing sets.
3. Train a Dummy Classifier.
4. Generate predictions on unseen test data.
5. Evaluate the baseline using accuracy.

**Important:** The train/test split is performed before model fitting and test-set evaluation to maintain a proper separation between training and testing data.

### Train-Test Split Configuration

```python
X_train, X_test, y_train, y_test = train_test_split(
    X,
    y,
    test_size=0.20,
    random_state=42,
    stratify=y
)
```

The stratified split preserves the approximate class distribution in both datasets.

---

## 📊 4. Baseline Model

A `DummyClassifier` from Scikit-learn is used with the following strategy:

```python
DummyClassifier(strategy="most_frequent")
```

This classifier always predicts the most frequently occurring class in the training dataset.

It does not learn patterns from the chemical features. Its purpose is to establish a simple benchmark against which future machine learning models can be evaluated.

### Baseline Model Evaluation

| Evaluation Metric | Result |
|---|---:|
| Training observations | 142 |
| Test observations | 36 |
| Correct predictions | 14 |
| Incorrect predictions | 22 |
| **Baseline test accuracy** | **38.89%** |

### Baseline Performance Visualization

![Baseline Performance](baseline_performance.png)


### Accuracy Calculation

Accuracy measures the proportion of correctly classified observations among all test observations.

$$
\text{Accuracy} = \frac{\text{Correct Predictions}}{\text{Total Predictions}} \times 100
$$

Substituting the observed values:

$$
\text{Accuracy} = \frac{14}{36} \times 100
$$


Therefore, the baseline accuracy is:

$$
\text{Accuracy} = 38.89\%
$$



## 🔍 5. Interpretation of Results

The baseline classifier achieved **38.89% accuracy** on the test dataset.

Since the classifier predicts only the majority class identified from the training data, this score provides a simple reference for evaluating future classification models.

The result does not indicate that the classifier has learned meaningful relationships between the chemical measurements and wine classes.

A more advanced machine learning model should aim to outperform this baseline by identifying useful patterns within the dataset.

---

## 🛠️ 6. Technologies and Libraries Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Google Colab | Notebook development environment |
| NumPy | Numerical operations |
| Pandas | Data manipulation and inspection |
| Scikit-learn | Dataset loading, splitting, classification and evaluation |
| Matplotlib | Data visualization |

---

## 🚀 7. How to Run the Project

1. Clone or download this GitHub repository.
2. Open `Task01_Baseline_Machine_Learning.ipynb` in Google Colab.
3. Run the notebook cells sequentially.
4. Observe the baseline model's test accuracy.

The Wine dataset is included in Scikit-learn, so no separate dataset download is required.

### Install Dependencies

If required, install the dependencies using:

```bash
pip install -r requirements.txt
```

---

## 📁 8. Repository Structure

The repository contains the following files:

```text
Task01-Baseline-Machine-Learning/
│
├── Task01_Baseline_Machine_Learning.ipynb
├── README.md
├── requirements.txt
├── baseline_performance.png
└── workflow.png
```

---

## 🎯 9. Learning Outcomes

Through this exercise, the following concepts were practised:

- Loading a publicly available dataset.
- Separating input features and target variables.
- Performing a stratified train/test split.
- Understanding the purpose of a dummy classifier.
- Generating predictions on unseen data.
- Calculating classification accuracy.
- Establishing a baseline for future model comparisons.
- Documenting a machine learning project using GitHub.

---

## 🔬 10. Conclusion

This project establishes a reproducible baseline for a three-class classification problem using the Wine Recognition dataset.

The Dummy Classifier achieved **38.89% test accuracy**, providing a benchmark against which more sophisticated machine learning models can be compared in subsequent experiments.

The primary emphasis of this exercise is on correct data preparation, reliable evaluation, reproducibility and clear documentation rather than unnecessary model complexity.

---

## 👨‍💻 Author

**JEET SENGUPTA**  
M.Sc. Microbiology  
Data Science & Machine Learning Internship

**Prepared on:** 25 December 2026

---

*Task 01 | Data Preparation and Baseline*
