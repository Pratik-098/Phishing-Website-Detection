# Phishing Website Detection Using Machine Learning

## Project Overview

Phishing is a cybersecurity threat in which fraudulent websites
attempt to steal sensitive information from users.

This project implements a machine learning-based classification
system to identify phishing and legitimate websites using
pre-extracted website characteristics.

Four supervised machine learning algorithms are trained and
evaluated to identify the best-performing classification model.

## Project Objectives

- Detect phishing websites using machine learning.
- Perform data preprocessing and feature selection.
- Compare four machine learning algorithms.
- Evaluate model performance using classification metrics.
- Identify important features contributing to classification.
- Save the trained Random Forest model for future use.

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Joblib
- Jupyter Notebook
- Kaggle

## Dataset

**Dataset Name:** Phishing Website Detector

**Source:** Kaggle - Eswar Chand

**Dataset Link:**
https://www.kaggle.com/datasets/eswarchandt/phishing-website-detector

**Original Dataset Reference:**
https://archive.ics.uci.edu/dataset/327/phishing+websites

| Dataset Property | Details |
|---|---|
| Total Records | 11,054 |
| Total Columns | 32 |
| Input Features | 30 |
| Missing Values | 0 |
| Legitimate Websites | 6,157 |
| Phishing Websites | 4,897 |
| Training Records | 8,843 |
| Testing Records | 2,211 |
| Train-Test Ratio | 80:20 |

### Target Labels

Original dataset labels:

- -1: Phishing Website
- 1: Legitimate Website

Converted labels for model training:

- 0: Legitimate Website
- 1: Phishing Website

## Machine Learning Algorithms

### 1. Logistic Regression

A supervised classification algorithm used as a baseline
model to classify phishing and legitimate websites.

### 2. Random Forest

An ensemble learning algorithm that combines multiple
decision trees to improve classification performance.

### 3. Support Vector Machine (SVM)

A supervised learning algorithm that identifies a decision
boundary between different classes.

### 4. Gradient Boosting

An ensemble learning technique that builds models
sequentially to improve prediction performance.

## Project Workflow

1. Dataset collection and loading.
2. Exploratory data analysis.
3. Missing value inspection.
4. Removal of the unnecessary Index column.
5. Feature and target separation.
6. Target label conversion.
7. Stratified train-test splitting.
8. Machine learning model training.
9. Model performance evaluation.
10. Accuracy comparison.
11. Confusion matrix visualization.
12. Feature importance analysis.
13. Model saving and sample prediction.

## Model Performance

| Machine Learning Algorithm | Accuracy |
|---|---:|
| Random Forest | **97.33%** |
| Gradient Boosting | 95.12% |
| Support Vector Machine | 94.30% |
| Logistic Regression | 92.67% |

### Best Performing Model

Random Forest achieved the highest test accuracy of
**97.33%** among the four evaluated algorithms.

## Random Forest Evaluation

| Metric | Legitimate | Phishing |
|---|---:|---:|
| Precision | 0.97 | 0.98 |
| Recall | 0.99 | 0.96 |
| F1-Score | 0.98 | 0.97 |

### Confusion Matrix

| Actual / Predicted | Legitimate | Phishing |
|---|---:|---:|
| Legitimate | 1214 | 18 |
| Phishing | 41 | 938 |

- True Positives: 938
- True Negatives: 1214
- False Positives: 18
- False Negatives: 41
- Correct Predictions: 2152
- Total Test Records: 2211

## Feature Importance

The five most important features identified by the
Random Forest model are:

| Feature | Importance |
|---|---:|
| HTTPS | 0.337014 |
| AnchorURL | 0.251606 |
| WebsiteTraffic | 0.065619 |
| SubDomains | 0.062835 |
| LinksInScriptTags | 0.040122 |

These values represent the feature importance scores
calculated by the trained Random Forest model.

## Visualizations

### Accuracy Comparison

![Accuracy Comparison](results/accuracy_comparison.png)

### Random Forest Confusion Matrix

![Confusion Matrix](results/confusion_matrix.png)

### Feature Importance

![Feature Importance](results/feature_importance.png)

Detailed classification reports are available in the Jupyter Notebook.

## Sample Prediction

The trained Random Forest model was tested on an
individual record from the test dataset.

| Property | Result |
|---|---|
| Predicted Class | Phishing Website |
| Actual Class | Phishing Website |
| Model Probability | 100% |
| Prediction Result | Correct |

The reported probability is a model estimate and does
not guarantee classification accuracy on other websites.

## Installation and Usage

### Step 1: Clone the Repository

```bash
git clone https://github.com/Pratik-098/Phishing-Website-Detection.git
```

### Step 2: Navigate to the Project Directory

```bash
cd Phishing-Website-Detection
```

### Step 3: Install Required Libraries

```bash
pip install pandas numpy scikit-learn matplotlib seaborn joblib jupyter
```

### Step 4: Download the Dataset

Download phishing.csv from:

https://www.kaggle.com/datasets/eswarchandt/phishing-website-detector

### Step 5: Run the Notebook

Open Jupyter Notebook:

```bash
jupyter notebook
```

Open the file:

phishing-website-detection-using-ml.ipynb

Configure the dataset and output paths for your local
environment if necessary, then execute all cells.

### Running on Kaggle

1. Create a new Kaggle Notebook.
2. Import the Jupyter Notebook from this repository.
3. Attach the Phishing Website Detector dataset.
4. Run all cells.

## Applications

- Cybersecurity research.
- Phishing website classification.
- Online fraud prevention research.
- Machine learning-based security systems.
- Educational cybersecurity projects.

## Limitations

- The model requires 30 pre-extracted website features.
- The current implementation does not directly scan live URLs.
- Performance may vary on newer or unseen datasets.
- A random train-test split may contain similar records.
- Independent external validation is required.
- Model predictions do not guarantee website safety.
- Feature importance does not establish causation.

## Future Enhancements

- Develop a web-based detection interface.
- Integrate live URL feature extraction.
- Evaluate newer and more diverse datasets.
- Perform hyperparameter tuning and cross-validation.
- Explore deep learning-based classification.
- Investigate browser security integration.

## Academic Project and Contributions

This project was originally developed as a four-member
academic team project at ITER, Siksha 'O' Anusandhan,
under Machine Learning Concept-II.

My individual contributions included:

- Dataset collection.
- Data preprocessing.
- Project documentation.
- Introduction and objective preparation.

This repository contains a subsequent Kaggle reproduction
and evaluation of the academic project.

## Conclusion

This project demonstrates the application of supervised
machine learning algorithms to phishing website classification.

Among the four evaluated algorithms, Random Forest achieved
the highest test accuracy of 97.33%.

The results demonstrate the potential of machine learning
for cybersecurity applications while highlighting the need
for further validation before real-world deployment.

## References

- UCI Machine Learning Repository
- Kaggle Phishing Website Detector Dataset
- Scikit-learn Documentation
- Python Documentation
- Pandas Documentation
