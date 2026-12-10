# Beta Thalassemia Carrier Prediction

ISE 291 - Introduction to Data Science
KFUPM | Term 261 | Team 9

## Project Objectives
The objective of this project is to investigate whether routine Complete Blood Count (CBC) measurements can help identify potential beta-thalassemia carriers and prioritize individuals for further testing.

## Methodology
- Used a Kaggle dataset containing 13,031 records.
- Cleaned the dataset by handling missing values, removing outliers, and encoding categorical variables.
- Retained 12,338 records after data cleaning.
- Split the data into 70% training and 30% testing.
- Compared three machine learning models: Decision Tree, Random Forest, and AdaBoost.
- Used balanced accuracy as the primary evaluation metric due to class imbalance.

## Key Findings
- Random Forest achieved the best balanced accuracy of 79.7% and an overall accuracy of 97.5%.
- The model correctly identified 97 out of 161 carriers.
- Carriers generally had lower MCV and higher RBC values than normal individuals.
- The model missed 64 carriers, showing that high overall accuracy does not guarantee effective carrier detection.

## Conclusion
Routine blood count measurements can support early screening for beta-thalassemia carriers but should not replace confirmatory medical testing.

## Repository Contents
- Jupyter Notebook: Data analysis, preprocessing, machine learning models, and results.
- PowerPoint: Project presentation and summary.
