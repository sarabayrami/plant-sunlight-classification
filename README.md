# Plant Sunlight Classification

## Overview

This project explores the relationship between sunlight conditions and plant growth using Machine Learning techniques.

It combines unsupervised learning with supervised classification to analyze plant data and predict plant types.

## Dataset

The dataset contains 250 records and 6 columns.

Features include:
- Season
- Sun Angle
- Sun Intensity
- Plant Type
- Growth Rate
- Health Index

Target Variable: `plant_type`

## Data Preprocessing

- Checking missing values and duplicate records
- Scaling numerical features using StandardScaler
- Encoding categorical features using OneHotEncoder
- Splitting data into training and testing sets
- Using Scikit-learn Pipelines for preprocessing and modeling

## Exploratory Data Analysis

- Plant type distribution
- Season distribution
- Sun intensity and growth rate analysis
- Correlation heatmap

## Machine Learning Techniques

### Unsupervised Learning
- K-Means Clustering

### Supervised Learning
- Support Vector Machine (SVM)
- Random Forest Classifier

## Model Evaluation

The classification models were evaluated using:
- Accuracy Score
- Precision
- Recall
- Weighted F1-score
- Confusion Matrix

K-Means clustering was evaluated using the Silhouette Score.

## Results

| Model | Accuracy | Weighted F1 |
|---|---:|---:|
| SVM | 72.00% | 0.7232 |
| Random Forest | 64.00% | 0.6458 |

SVM achieved the best classification performance among the tested models.

The K-Means clustering model achieved a Silhouette Score of approximately 0.4604.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Structure

```text
plant-sunlight-classification/
│
├── README.md
├── plant.ipynb
└── plant_sunlight_dataset.csv
```

## How to Run

1. Clone this repository.
2. Install the required libraries.
3. Make sure the dataset file is in the project directory.
4. Open the notebook and run all cells.

Install dependencies:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

## Author

**Sara Bayrami**

---

*This project is for educational purposes only.*