# KNN Classification with GridSearchCV

## Overview

This project demonstrates the implementation of the **K-Nearest Neighbors (KNN)** classification algorithm using Python and Scikit-learn. It uses the Wine dataset to classify wines into three different categories.

GridSearchCV is used to find the best hyperparameters through 5-fold cross-validation to improve model performance.

## Dataset

- **Dataset:** Wine Dataset
- **Source:** Scikit-learn (`load_wine`)
- **Total Samples:** 178
- **Features:** 13 numerical features
- **Target Classes:** 3

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Workflow

1. Import required libraries.
2. Load the Wine dataset.
3. Perform data exploration and statistical analysis.
4. Visualize target class distribution.
5. Split data into training and testing sets (80:20).
6. Apply StandardScaler for feature scaling.
7. Build a KNN classification pipeline.
8. Perform hyperparameter tuning using GridSearchCV.
9. Evaluate the optimized model on test data.

## Hyperparameter Tuning

GridSearchCV with 5-fold cross-validation was used to find the optimal parameters.

| Parameter | Tested Values |
|---|---|
| `n_neighbors` | 1–29 |
| `weights` | uniform, distance |
| `p` | 1, 2 |

### Best Parameters

```python
{
    'knn__n_neighbors': 8,
    'knn__p': 1,
    'knn__weights': 'uniform'
}
```

## Model Performance

| Metric | Score |
|---|---:|
| Accuracy | 100% |

## Key Learnings

- Understanding the K-Nearest Neighbors algorithm.
- Importance of feature scaling in distance-based algorithms.
- Building ML pipelines using Scikit-learn.
- Hyperparameter optimization using GridSearchCV.
- Applying cross-validation.
- Evaluating classification models.

## How to Run

**1. Clone the repository**

```bash
git clone <your-repository-url>
```

**2. Navigate to the project directory**

```bash
cd <project-folder>
```

**3. Install dependencies**

```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
```

**4. Run Jupyter Notebook**

```bash
jupyter notebook
```

Open `KNN_with_GridSearchCV.ipynb` and run the cells.

## Project Structure

```text
KNN-with-GridSearchCV/
│
├── KNN_with_GridSearchCV.ipynb
└── README.md
```

## Conclusion

This project demonstrates how KNN classification can be optimized using GridSearchCV. The tuned model achieved **100% accuracy** on the test dataset, demonstrating excellent classification performance on this particular train-test split.

---

**Author:** Afnan Rafid

**GitHub:** https://github.com/Afnan-Rafid
