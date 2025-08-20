# 🏥 Hospital Readmission Analysis

## 📌 Overview
This project analyzes a dataset of 25,000 patient records to uncover insights into readmission risk, treatment intensity, and specialty-based outcomes. Using Python, SQL, and machine learning, the goal is to build a predictive model and deliver interactive dashboards for hospital decision-making and patient care optimization.

---

## 🧠 Skills & Technologies Used

- **Languages & Tools:** Python, SQL, Excel, Streamlit, MS Word
- **Libraries:** Pandas, NumPy, Scikit-learn
- **Platforms:** Jupyter Notebook, VS Code
- **Techniques:** Data Cleaning, Feature Engineering, Classification Modeling, Label Encoding, Data Visualization

---

## 📊 Dataset Summary

- **Total Records:** 25,000
- **Columns:**
  - `age`, `time_in_hospital`, `n_lab_procedures`, `n_procedures`, `n_medications`, `n_outpatient`, `n_inpatient`, `n_emergency`, `medical_specialty`, `diag_1`, `diag_2`, `diag_3`, `glucose_test`, `A1Ctest`, `change`, `diabetes_med`, `readmitted`, `total_visits`
- **Target Variable:** `readmitted`
- **Features Used:** Visit counts, diagnosis codes, medication history, specialty, and encoded categorical variables

---

## 📂 Project Structure

| File Name                              | Description                                                                 |
|---------------------------------------|-----------------------------------------------------------------------------|
| `hospital_readmission.sql`            | SQL queries for data extraction and transformation                         |
| `hospital readmission.ipynb`          | Jupyter notebook with full analysis workflow                               |
| `sqlconnect.py`                       | Python script for SQL database connection                                  |
| `app.py`                              | Streamlit app for interactive model deployment                             |
| `readmission_model.pkl`               | Trained classification model for readmission prediction                    |
| `feature_names.pkl`                   | Serialized feature list used in model training                             |
| `cleaned_hospital_readmission.csv`    | Preprocessed dataset used for modeling                                     |
| `hospital_readmissions_cleaned.csv`   | Alternate cleaned dataset version                                          |
| `Hospital Readmission Analytics.docx` | Project documentation and summary report                                   |

---

## 🔍 Key Insights

- **Visit Patterns:** Higher inpatient visits and medication changes correlate with readmission.
- **Specialty Impact:** Internal Medicine and General specialties show elevated readmission rates.
- **Diagnosis Trends:** Circulatory and respiratory diagnoses are common among readmitted patients.
- **Model Performance:** Classification model predicts readmission risk with strong accuracy.
- **Deployment:** Streamlit app enables real-time prediction based on patient attributes.

---

## 📈 Dashboard Preview

- Readmission breakdown by specialty and diagnosis
- Patient visit patterns and treatment metrics
- KPI cards for average hospital stay, medication count, and readmission rate
<img src="https://image2url.com/images/1755689108294-04c8b2aa-7705-4922-bd8f-ea39d5c351f2.png" alt="Dashboard Preview" width="600"/>
---

## 🚀 How to Run

1. Clone the repository  
   `git clone https://github.com/your-username/hospital-readmission-analysis.git`

2. Install dependencies  
   `pip install -r requirements.txt`

3. Run the Streamlit app  
   `streamlit run app.py`

---

## 📬 Contact

Created by Anesh Raj  
Feel free to connect or reach out for collaboration!
