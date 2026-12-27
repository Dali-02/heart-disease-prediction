# ❤️ Heart Disease Prediction

A machine learning project that predicts the presence of heart disease from patient clinical measurements. The project includes a Jupyter/Google Colab notebook for model development and a Streamlit interface for interactive predictions.

> **Disclaimer:** This project is for educational and demonstration purposes only. It is not a medical device and must not be used for diagnosis, treatment, or medical decision-making. Always consult a qualified healthcare professional.

## Project Overview

The application collects 13 input features and passes them through a fitted `StandardScaler` before making a prediction with a Logistic Regression model.

The saved model artifacts used by the application are:

- `heart_model.pkl` — trained Logistic Regression classifier.
- `scaler.pkl` — fitted StandardScaler used to transform the input features.

## Dataset

The project uses **UCI Heart Disease Data**, obtained from Kaggle:

- **Kaggle dataset:** [UCI Heart Disease Data](https://www.kaggle.com/datasets/redwankarimsony/heart-disease-data)
- **Kaggle publisher:** Redwan Sony
- **Original data source:** [UCI Machine Learning Repository — Heart Disease](https://archive.ics.uci.edu/dataset/45/heart+disease)

The CSV file used in this project contains **303 records and 14 columns**: 13 input features and one target column. The inspected CSV contains no missing values.

### Features

| Feature | Description |
|---|---|
| `age` | Age in years |
| `sex` | Sex (encoded value) |
| `cp` | Chest pain type |
| `trestbps` | Resting blood pressure |
| `chol` | Serum cholesterol |
| `fbs` | Fasting blood sugar indicator |
| `restecg` | Resting electrocardiographic result |
| `thalach` | Maximum heart rate achieved |
| `exang` | Exercise-induced angina indicator |
| `oldpeak` | ST depression induced by exercise relative to rest |
| `slope` | Slope of the peak exercise ST segment |
| `ca` | Number of major vessels |
| `thal` | Thalassemia-related encoded value |
| `target` | Target class used during model development |

The Streamlit application uses the 13 input features; `target` is not entered by the user. In the current application, prediction class `1` is displayed as **Heart Disease Detected**, while class `0` is displayed as **No Heart Disease**.

## Machine Learning Approach

The saved artifacts show that the project uses:

1. **StandardScaler** to standardize the 13 input features.
2. **Logistic Regression** to classify the transformed input.

The same feature order must be preserved between model training and prediction. The Streamlit application follows the feature order expected by the saved scaler and model.

## Streamlit Application

The Streamlit interface allows a user to enter the 13 clinical features and click **Predict** to display the model's output.

### Screenshots

**Prediction output: No Heart Disease**

![Streamlit prediction — No Heart Disease](screenshots/prediction_no_heart_disease.webp)

**Prediction output: Heart Disease Detected**

![Streamlit prediction — Heart Disease Detected](screenshots/prediction_heart_disease_detected.webp)

## Project Structure

```text
heart-disease-prediction/
│
├── README.md
├── app.py
├── heart_model.pkl
├── scaler.pkl
├── heart_disease_data.csv
│
├── notebooks/
│   └── heartdisease_project.ipynb
│
└── screenshots/
    ├── prediction_no_heart_disease.webp
    └── prediction_heart_disease_detected.webp
```

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/Dali-02/heart-disease-prediction.git
cd heart-disease-prediction
```

### 2. (Recommended) Create and activate a virtual environment

```bash
python -m venv venv
```

On Windows PowerShell:

```powershell
.\venv\Scripts\Activate.ps1
```

### 3. Install dependencies

The serialized model and scaler were saved with scikit-learn **1.6.1**. Use the same version to reduce model-serialization compatibility issues.

```bash
pip install streamlit numpy scikit-learn==1.6.1
```

## Run the Application

Make sure `app.py`, `heart_model.pkl`, and `scaler.pkl` are in the repository root, then run:

```bash
streamlit run app.py
```

Streamlit will provide a local URL (usually `http://localhost:8501`) where the application can be opened in a browser.

## Technologies Used

- Python
- Pandas and NumPy (for data work in the notebook; NumPy is also used by the app)
- Scikit-learn
- StandardScaler
- Logistic Regression
- Streamlit
- Jupyter Notebook / Google Colab

## Limitations

- The predictions depend on the quality, representativeness, and limitations of the dataset used to train the model.
- The application displays a predicted class, not a clinically validated diagnosis or an individualized medical risk assessment.
- Model performance metrics should be reported from the actual notebook evaluation; they are intentionally not stated here without verifying the notebook results.
