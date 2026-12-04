# CMP6202-ML-Coursework

Student Placement Prediction

1. Project Overview
This project uses machine learning classification techniques to predict whether a student is likely to be placed after completing their studies. Three classification models are developed and compared: Logistic Regression, Random Forest and Decision Tree.

2. Requirements
- A Google account to access Google Colab and Google Drive.
- The project notebook: AI&ML.ipynb.
- The dataset: student_placement_prediction_dataset_2026.csv.

3. How to Run the Code
- Open Google Colab: Visit Google Colab and open the provided notebook.
- Access Google Drive: Run the first notebook cell to mount Google Drive. This allows the notebook to access the dataset stored in the project folder.
- Check the Dataset Path: Ensure the DATA_PATH variable points to the correct location of student_placement_prediction_dataset_2026.csv.
- Run the Notebook: Select Runtime > Run all to execute the notebook from beginning to end.

4. Main Stages of the Code
- Data loading and exploration: Loads a sample of 5,000 records and examines the dataset.
- Exploratory Data Analysis: Uses charts and statistical summaries to explore relationships between student characteristics and placement outcomes.
- Data preprocessing: Separates input features and the target variable, then applies scaling and one-hot encoding.
- Model development: Builds Logistic Regression, Random Forest and Decision Tree models.
- Hyperparameter tuning: Uses five-fold stratified cross-validation and GridSearchCV to identify suitable model settings.
- Model evaluation: Compares model performance using accuracy, precision, recall, F1-score and ROC-AUC.

  Note: Google Drive must be mounted in Google Colab, and the dataset must be stored at the location specified by DATA_PATH for the notebook to run successfully.
