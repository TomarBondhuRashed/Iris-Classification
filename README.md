# 🌸 Iris Species Classification: Algorithm Comparison

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![Scikit-Learn](https://img.shields.io/badge/Library-Scikit--Learn-orange)
![Status](https://img.shields.io/badge/Status-Completed-green)

## 📌 Project Overview
This project focuses on building a machine learning model to classify Iris flower species (*Setosa, Versicolor, Virginica*) based on morphological features.

Unlike standard implementations, this project conducts a **comparative analysis of three distinct algorithms**—Logistic Regression, K-Nearest Neighbors (KNN), and Decision Trees—to determine which approach yields the highest accuracy and generalization capability.

### 🎯 Objective
To automate the classification of botanical specimens with >95% accuracy while identifying the trade-offs between linear and non-linear classification models.

---

## 📊 Exploratory Data Analysis (EDA)
Before training, the data was analyzed to understand feature correlations.

**Key Insight:**
* **Setosa** is linearly separable from the other two species (clear distinction in petal width/length).
* **Versicolor and Virginica** show significant overlap, requiring a non-linear boundary for optimal classification.

*(Note: Upload the Pairplot image you generated here)*
![Pairplot Visualization](path_to_your_pairplot_image.png)

---

## 🛠 Model Development & Strategy
I implemented and compared three supervised learning algorithms. Here is the rationale behind selecting them:

| Algorithm | Why it was selected |
| :--- | :--- |
| **Logistic Regression** | To test a linear baseline. Good for simple, separable data. |
| **K-Nearest Neighbors (KNN)** | To leverage spatial clustering. Effective since similar species group together. |
| **Decision Tree** | To create interpretable "If-Then" rules and handle non-linear splits. |

---

## 🏆 Key Results & Performance
After training on an 80/20 train-test split, the models achieved the following accuracy:

| Model | Accuracy | Observations |
| :--- | :--- | :--- |
| **KNN (k=5)** | **100%** (Winner) | Successfully distinguished the overlapping classes. |
| **Logistic Regression** | ~96% | Misclassified a few Virginica samples as Versicolor. |
| **Decision Tree** | ~96% | High accuracy but prone to slight overfitting on small datasets. |

### Confusion Matrix Analysis
The confusion matrix revealed that the primary source of error in linear models was distinguishing between *Versicolor* and *Virginica* due to their similar petal dimensions.

*(Note: Upload the Heatmap image you generated here)*
![Confusion Matrix](path_to_your_heatmap_image.png)

---

## 💻 Tech Stack
* **Language:** Python
* **Data Manipulation:** Pandas, NumPy
* **ML Libraries:** Scikit-Learn (sklearn)
* **Visualization:** Matplotlib, Seaborn

---

## 🚀 How to Run This Project
1. **Clone the repository:**
   ```bash
   git clone [https://github.com/your-username/iris-classification.git](https://github.com/your-username/iris-classification.git)
