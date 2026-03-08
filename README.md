# 🌸 Iris Species Classification: Decision Tree

A clean and efficient implementation of a **Decision Tree Classifier** using the classic Iris dataset. This project demonstrates a full machine learning pipeline, from data preprocessing to model visualization.

## 📌 Overview
The goal of this project is to predict the species of an iris flower (*Setosa*, *Versicolor*, or *Virginica*) based on four morphological features:
* Sepal length and width
* Petal length and width

## 🛠 Tech Stack
* **Language:** Python 3.x
* **Data Handling:** `pandas`, `numpy`
* **Machine Learning:** `scikit-learn`
* **Visualization:** `matplotlib`

## 🚀 Project Workflow
1.  **Data Loading:** Using `sklearn.datasets.load_iris`.
2.  **Preprocessing:** Converting raw data into a structured Pandas DataFrame and mapping labels to species names.
3.  **Model Training:** * Split data into **80% training** and **20% testing**.
    * Initialized `DecisionTreeClassifier` with a fixed `random_state=42` for reproducibility.
4.  **Evaluation:** Computed accuracy using `accuracy_score`.
5.  **Visualization:** Plotted the decision logic using `plot_tree`.

## 📊 Results
The model typically achieves an **Accuracy of ~100%** on this specific dataset, showing how effectively Decision Trees can find non-linear boundaries.

## 🌲 Decision Tree Visualization
The project generates a high-resolution plot of the tree, allowing for a clear interpretation of how the model "thinks" (e.g., identifying that *Setosa* is easily separable based on petal width).

## ⚙️ How to Run
1.  **Install dependencies:**
    ```bash
    pip install pandas scikit-learn matplotlib
    ```
2.  **Run the script:**
    ```bash
    python iris_classification.py
    ```

---
*Developed as part of my journey into Machine Learning and Computer Vision.*
