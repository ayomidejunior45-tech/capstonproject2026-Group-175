Group 175 – Climate Risk and Health Predictions

About the Project

Welcome to Group 175’s Climate Risk and Health Predictions project!

We are team members working together on a Data Science and Machine Learning capstone project.
Our goal is to explore how climate-related factors may be linked to health outcomes and use data to help predict potential health risks.

Project Overview

Our Data Science and Machine Learning capstone project. We use demographic, location and weather data from Uganda to predict whether a recorded death is climate-sensitive (1) or not (0).

The data

Train (1).csv has 3,146 records and 13 columns, with no missing values or duplicates. The records run from October 2007 to December 2022. About 65% are climate-sensitive and 35% are not.

The columns are ID, zone, gender, date of death, age, average, maximum and minimum temperature, precipitation, latitude, longitude, location and the target, is_climate_sensitive.

Test.csv is a separate file that has not been used for modelling.

What’s in the repository

All project files are in the capstonproject2026-Group-175/ folder.

File	What it covers
Project Description.docx	The project brief
GROUP 175 Data Inspection Preparation.ipynb	Data checks, distributions, outliers, multicollinearity
Exploratory Data Analysis.ipynb	Patterns by age, gender and location, with statistical tests
Feature Engineering Modeling.ipynb	New features, models, evaluation and feature importance
GROUP 175 Climate_Risk_Health_Prediction_ SUMMARY.pptx	Summary presentation

How to run it

You need Python 3.12 or newer.

pip install -r requirements.txt
cd capstonproject2026-Group-175
jupyter lab

Run the three notebooks in the order listed above.

Results

Holdout results come from 630 records (20% of the training data). Precision, recall and F1 are for the climate-sensitive class.

Model	Accuracy	Precision	Recall	F1	5-fold CV accuracy
Logistic Regression	73.8%	75.3%	89.0%	81.6%	73.4%
Decision Tree (max depth 5)	74.6%	77.3%	86.3%	81.6%	72.2%
Random Forest (reduced)	74.8%	82.3%	78.0%	80.1%	73.3%

We prefer Logistic Regression because it finds the most climate-sensitive cases (highest recall).

Key findings
• Age is by far the strongest predictor. The climate-sensitive rate is 82% for ages 0–17 and 30% for ages 60 and above.
• Temperature and precipitation add only a little to the predictions.
• We found no significant association between location and the target.

Limitations
• A simple rule (“under 18 means climate-sensitive”) is right about 73% of the time on the full training data, so our models improve very little on age alone.
• The models show associations, not causes.
• They have not been validated on outside data and should not be used for real health decisions.

Team
Group leader: Emmanuel Junior Emmanuel
Team member: Monsurat Olanike Akinleye, and  Obute Florence Chinyere.

Group 175 – We Learn, Build, and Grow Together.
