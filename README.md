# Handwritten Digit Recognition: Logistic Regression vs. SVM

## 📌 Project Overview
This project focuses on the classification of handwritten digits using the **MNIST dataset**. The core objective was to perform a rigorous comparative analysis between two prominent machine learning algorithms: **Logistic Regression** and **Support Vector Machines (SVM)**. 

The project demonstrates a full machine learning pipeline, from data preprocessing to advanced hyperparameter tuning and model evaluation.

## 🛠️ Tech Stack
* **Language:** Python
* **Key Libraries:** `Scikit-Learn`, `NumPy`, `Pandas`, `Matplotlib`, `Seaborn`
* **Environment:** Jupyter Notebook

## 🔍 Key Processes & Methodology
* **Data Preprocessing:** * Flattening $28 \times 28$ pixel images into feature vectors.
    * **Feature Scaling:** Normalizing pixel values to ensure faster convergence and better model performance.
* **Hyperparameter Optimization:** * Utilized **GridSearchCV** to systematically find the optimal regularization strength ($C$).
* **Regularization Strategy:** * Implementation of **L2 Penalty** to prevent overfitting and enhance the model's ability to generalize to unseen data.
* **Performance Analysis:** * Comprehensive evaluation using **Accuracy Scores** and **K-Fold Cross-Validation** to ensure model stability and reliability.

## 📊 Results Summary
The comparison yielded the following performance metrics:

| Model | Hyperparameters | Train Accuracy | Test Accuracy |
| :--- | :--- | :--- | :--- |
| **SVM** | $C = 2.1$ | **99.58%** | **95.00%** |
| **Logistic Regression** | $C \approx 0.046$ | ~91% | ~90.00% |

### Key Findings:
* **Top Performer:** The **SVM model** outperformed Logistic Regression with a final test accuracy of **95%**.
* **Model Stability:** Cross-validation results showed consistent performance across different folds, indicating that the models are robust and not prone to high variance.
* **Optimization:** Fine-tuning the $C$ parameter was crucial in balancing the bias-variance tradeoff.

## 🚀 How to Run
1. Clone the repository:
   ```bash
   git clone [https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git](https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git)
