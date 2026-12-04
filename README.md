# Heart Disease Prediction Using Machine Learning

## Project Overview
This project uses Machine Learning to predict the presence of heart disease based on patient health-related attributes.

The project involves data exploration, data cleaning, visualization, model building, and evaluation using Python.

## Dataset
The dataset contains 303 records and 14 columns, including:

- Age
- Sex
- Chest Pain Type
- Resting Blood Pressure
- Cholesterol
- Fasting Blood Sugar
- Resting ECG
- Maximum Heart Rate
- Exercise-Induced Angina
- Oldpeak
- Slope
- Number of Major Vessels (CA)
- Thal
- Target (Heart Disease)

**Target variable:**
- 1 – Heart disease present
- 0 – No heart disease

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook / Google Colab

## Project Workflow

### 1. Data Exploration
- Examined dataset structure and dimensions.
- Explored individual feature distributions and unique values.
- Analyzed relationships between input features and the target variable.

### 2. Data Cleaning
- Checked for missing values.
- Identified duplicate records.
- Removed one duplicate record.
- Checked feature distributions using boxplots.

### 3. Exploratory Data Analysis
- Used boxplots to inspect potential outliers.
- Used pairplots to explore relationships between features.

### 4. Model Building
- Separated the dataset into input features (X) and target variable (y).
- Split the data into 80% training and 20% testing sets.
- Used `DecisionTreeClassifier` to build the classification model.
- Trained the model using the training dataset.
- Predicted outcomes on the test dataset.

### 5. Model Evaluation
Evaluated the model using:
- Accuracy Score
- Precision
- Recall
- F1-Score
- Classification Report

## Model Performance

| Evaluation Metric | Result |
|---|---:|
| Accuracy | 81.97% |
| Macro Average Precision | 0.81 |
| Macro Average Recall | 0.82 |
| Macro Average F1-Score | 0.82 |

## How to Run the Project

1. Clone this repository:

   ```bash
   git clone https://github.com/ankithasanganaboina-dotcom/Heart-Disease-Prediction.git
   ```

2. Install the required libraries:

   ```bash
   pip install numpy pandas matplotlib seaborn scikit-learn jupyter
   ```

3. Open the notebook using Jupyter Notebook or Google Colab.

4. Download the dataset and upload `heart.csv` to your working environment.

5. Execute the notebook cells sequentially.

## Project File

- `HeartDiseasePrediction.ipynb` – Complete data analysis, preprocessing, model training, prediction, and evaluation.

## Conclusion

Built a Decision Tree classification model to predict heart disease using patient health-related attributes. The model achieved an accuracy of approximately 81.97% on the test dataset.

**Note:** This project is intended for educational purposes and is not a substitute for professional medical diagnosis.
