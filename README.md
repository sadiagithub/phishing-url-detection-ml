# Phishing URL Detection Using Machine Learning (Hybrid ANN + Random Forest)

A machine learning and deep learning framework for detecting phishing websites from URL-derived lexical, structural, and domain attributes. This repository accompanies our published peer-reviewed research paper.

## Published Research Paper
* **Title:** Enhancing Phishing Attacks Detection: A Machine Learning Approach Using URL Features
* **Authors:** S. Afrozi (1st Author), I. T. Moon
* **Journal:** Journal of Pundra University of Science & Technology, Vol. 4, Issue 2, pp. 64–79 (December 2025)
* **ISSN:** 2789-7036 (Print)
* **Paper Link:** [Read Full Article](https://journal.pundrauniversity.ac.bd/article_open/6)

## Dataset & Methodology
* **Dataset:** 11,430 labeled URLs (88 lexical, structural, and domain-based features) split via 80/20 stratified sampling.
* **Preprocessing:** Safe label cleaning, missing-value handling, and `StandardScaler` normalization for neural network training.
* **Models:**
  1. **Full 87-Feature Hybrid Model:** Artificial Neural Network (TensorFlow/Keras with Dropout) + Random Forest Classifier combined via **Soft-Voting Ensemble**.
  2. **Interactive Live URL Predictor:** Lightweight Random Forest trained purely on 20 real-time URL-string lexical features for instant user input testing.

## Performance Highlights
* **Published Paper Benchmark (9 ML/DL Models Evaluated):** Up to **96.94% Accuracy**, **97.57% Precision**, **96.88% F1-Score**, and **0.99 AUC**.
* **Reproducible Hybrid Ensemble (`ensemble_ann_rf.ipynb`):** **96.24% Accuracy**, **96.40% Precision**, **96.06% Sensitivity**, **96.41% Specificity**, and **96.23% F1-Score**.
* **Interactive URL-Only Predictor:** **88.63% Accuracy** using purely lexical URL features.

## Tech Stack
* Python 3.11 | TensorFlow / Keras | Scikit-learn | Pandas | NumPy | Matplotlib | Seaborn

## How to Run
1. Install dependencies: `pip install -r requirements.txt`
2. Open `ensemble_ann_rf.ipynb` in Kaggle or Jupyter Notebook with the Phishing URL dataset attached and run all cells.
