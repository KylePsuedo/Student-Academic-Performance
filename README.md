# Predicting Student Academic Performance Using Machine Learning

## Introduction

For my individual project, I want to see if I can predict how well a student does in school using machine learning. I will look at factors such as how much students study, how often they are absent, and whether they have failed classes before.

The goal of this project is to determine which factors have the strongest relationship with a student's final grade and whether machine learning can be used to predict if a student will pass or fail.

## Research Questions

1. Do students who study more tend to get better final grades?
2. Do students with more absences usually have lower grades?
3. How much do previous class failures relate to a student's final grade?
4. Can I use machine learning to predict whether a student will pass or fail?

## Dataset

This project will use the Student Performance dataset from the UCI Machine Learning Repository.

The following features will be analyzed:

- Study time
- Absences
- Previous class failures
- Final grades

## Methodology

The dataset will first be cleaned by checking for missing values, duplicate entries, and unnecessary information.

Exploratory data analysis and visualizations will be used to identify relationships between study time, absences, previous failures, and final grades.

A Random Forest Classifier will be used to predict whether a student will pass or fail. A final grade of 10 or higher out of 20 will be considered passing.

The dataset will be split into training and testing data. The student's final grade will not be used as an input when training the model.

## Model Evaluation

The performance of the Random Forest Classifier will be evaluated using the following measurements:

- Accuracy
- Precision
- Recall
- F1-score

## Tools and Libraries

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Repository Structure

- code/ - Jupyter Notebook and Python code.
- datasets/ - Datasets used for the project.
- visualizations/ - Graphs and visualizations.
- report/ - Final project report.

## Expected Results

I expect students who study more to generally perform better in school. I also expect students with more absences and previous class failures to have lower final grades.

## Actual Results

Students who spent more time studying generally had slightly higher final grades. However, the relationship was weaker than I originally expected.

Absences showed almost no linear relationship with final grades, which was different from what I expected. Previous class failures had the strongest relationship with lower final grades.

The Random Forest Classifier achieved an accuracy of 64.56%, compared to a baseline accuracy of 67.09%. This showed that the three factors alone were not enough to reliably predict whether a student would pass or fail.

## Future Work

Future research could explore additional factors that may affect student academic performance and compare different machine learning models.

## References

UCI Machine Learning Repository - Student Performance Dataset:
https://archive.ics.uci.edu/dataset/320/student+performance

## Project Status

Completed. All code, datasets, visualizations, and final project reports have been uploaded.
