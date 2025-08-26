# medical-disease-predictor
A machine learning project that predicts diseases like breast cancer using patient data.
# Medical Disease Predictor

A machine learning project that predicts diseases based on patient data. This project uses several classification algorithms on structured medical datasets from the UCI Machine Learning Repository.

## 🧠 What does this project do?

This project acts like a "Doctor Helper." It takes in patient data (like age, blood test results, tumor measurements, etc.) and tries to predict if a disease is present.

It's built to work with datasets for:
- **Breast Cancer** (The main example)
- Heart Disease
- Diabetes

## ⚙️ How it works (The "Guess-Masters")

The project trains and compares four different machine learning models ("Guess-Masters"):
1.  **Logistic Regression** - A basic but reliable robot.
2.  **Support Vector Machine (SVM)** - A robot that finds complex patterns.
3.  **Random Forest** - A whole team of guessers that votes on the answer.
4.  **XGBoost** - A super fast and powerful guessing robot.

## 📁 What's in this repository?

- `disease_prediction.ipynb` - The main Jupyter Notebook containing all the code, step-by-step explanations, and results.
- `README.md` - This file! It explains the project.

## 🚀 How to run it yourself!

1.  **Open the Notebook:** Click on the `.ipynb` file above.
2.  **Open in Colab:** At the top of the file, you'll see an **Open in Colab** button. Click it!
3.  **Run the Cells:** Once in Colab, just click the play button (`▶️`) on each code cell to run the entire project. You don't need to install anything!

## 📊 Results

After training on the Breast Cancer Wisconsin dataset, the models achieved the following accuracy scores on unseen test data:
- Logistic Regression: ~95%
- SVM: ~95%
- Random Forest: ~96%
- XGBoost: ~96%

*Note: Your exact results may vary slightly!*

## 📚 Datasets

This project uses famous, publicly available datasets from the [UCI Machine Learning Repository](https://archive.ics.uci.edu/ml/index.php):
- [Breast Cancer Wisconsin (Diagnostic) Data Set](https://archive.ics.uci.edu/ml/datasets/Breast+Cancer+Wisconsin+%28Diagnostic%29)
- [Heart Disease Data Set](https://archive.ics.uci.edu/ml/datasets/Heart+Disease)
- [Pima Indians Diabetes Data Set](https://www.kaggle.com/datasets/uciml/pima-indians-diabetes-database)
