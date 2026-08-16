🏥 Insurance Charges Prediction

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![Google Colab](https://img.shields.io/badge/Google%20Colab-F9AB00?logo=googlecolab&logoColor=white)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-Scikit--Learn-orange)

## 📌 Project Overview
This repository contains a Machine Learning project designed to predict **insurance charges** for individuals. By analyzing various demographic and health-related factors, the model estimates the expected medical costs billed by health insurance. 

The model was trained and experimented with using Google Colab, and the large model artifacts are hosted on Google Drive.

---

## 📊 Dataset Features

The model uses the following features to make predictions:

* **`age`**: Age of the primary beneficiary.
* **`sex`**: Gender of the insurance contractor (male / female).
* **`bmi`**: Body Mass Index, providing an understanding of body weights that are relatively high or low relative to height.
* **`children`**: Number of children or dependents covered by health insurance.
* **`smoker`**: Smoking status of the beneficiary (yes / no).
* **`region`**: The beneficiary's residential area.
* **`charges`** *(Target Variable)*: Individual medical costs billed by health insurance.

---

## 💾 Dataset & Trained Model

To keep this repository lightweight, the dataset and the trained model file (`.pkl`) are securely stored on Google Drive.

👉 **[Download Trained Model from Google Drive](https://drive.google.com/file/d/1FVq3W6gzCJFkjMyZnlLZrLyCLFyqWykU/view?usp=sharing)**  
👉 **[Download Dataset from Google Drive](https://drive.google.com/file/d/1fWpOljv8Z0B3Hgt1RyONmx-LdB60UNRs/view?usp=sharing)**

---

## 🚀 How to Use the Model Locally

Follow these steps to run the predictions on your own machine:

### 1. Clone the Repository
```bash
git clone https://github.com/rituAg2004/insurance-charges-prediction.git
cd insurance-charges-prediction
```

### 2. Download the Model
Download the trained model `.pkl` file from the Google Drive link provided above and place it in your project folder.

### 3. Install Dependencies
Ensure you have the required libraries installed:
```bash
pip install pandas scikit-learn joblib
```

### 4. Run Inference
You can load the model in your Python script using `joblib`:

```python
import joblib
import pandas as pd

# Load the trained model
model = joblib.load('insurance_model.pkl') # Make sure the filename matches your downloaded file

# Example: Prepare your test data (ensure categorical variables are encoded properly)
# data = {'age': [25], 'sex': [0], 'bmi': [27.5], 'children': [0], 'smoker': [0], 'region': [1]}
# test_data = pd.DataFrame(data)

# Predict the insurance charges
# predicted_charges = model.predict(test_data)
# print(f"Predicted Insurance Charges: ${predicted_charges[0]:.2f}")
```

---

## 🛠️ Technologies Used
* **Python**: Core programming language.
* **Pandas & NumPy**: Data processing and manipulation.
* **Scikit-Learn**: Machine learning model training.
* **Google Colab**: Cloud environment for notebook execution.
* **Google Drive**: Cloud storage for datasets and trained models.

## 🤝 Contributing
Contributions, issues, and feature requests are welcome!
