🚢 Titanic Survival Prediction – Machine Learning Project
📌 Project Objective

The objective of this project is to build a machine learning classification model that predicts whether a passenger survived the Titanic disaster based on demographic and travel-related features.

This project demonstrates a complete end-to-end ML workflow, including data exploration, preprocessing, model training, and evaluation.

📂 Dataset

Source: Kaggle – Titanic: Machine Learning from Disaster

Target Variable: Survived

1 → Survived

0 → Did not survive

🔍 Exploratory Data Analysis (EDA)

Key insights derived from EDA:

Female passengers had a significantly higher survival rate than males.

Passengers traveling in 1st class showed higher survival probability.

Missing values were present in features such as Age and Cabin, which were handled during preprocessing.

EDA helped in understanding feature importance and guiding model selection.

🛠️ Data Preprocessing

Encoded categorical variables

Selected relevant features for modeling

Split data into training and testing sets

🤖 Models Used

The following machine learning models were trained and evaluated:

Model	Accuracy
Logistic Regression	~80%
Gradient Boosting	~78%
Random Forest Classifier	~76%
Decision Tree Classifier	~72%
📊 Model Evaluation

Models were evaluated using:

Accuracy

ROC Curve

The ROC curve was used to compare model performance beyond accuracy and assess classification capability.

🏆 Best Model

Logistic Regression was selected as the final model because:

It achieved the highest accuracy (~80%)

Showed strong ROC curve performance

Provided better interpretability compared to complex models

📈 Results Summary

Best Model: Logistic Regression

Final Accuracy: ~80%

The model effectively captures survival patterns based on passenger attributes.

🚀 Conclusion

This project showcases:

A structured ML workflow

Practical experience with multiple classification models

Model comparison and performance-based selection
