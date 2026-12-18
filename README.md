# Bank Marketing Classification

Random forest experiments for classifying bank marketing outcomes across two notebooks.

## Start here

[Open `RandomForest_Bank.ipynb`](RandomForest_Bank.ipynb)

Compare the baseline analysis with [the individual experiment](RandomForest_Bank_Individu.ipynb). Check how the class distribution affects the interpretation of the reported metrics.

## Run the experiments

From the repository root, use a fresh Python environment and launch JupyterLab.

```sh
python -m pip install jupyterlab pandas numpy matplotlib scikit-learn joblib
python -m jupyterlab
```

Both notebooks read [bank.csv](bank.csv) from the working directory. To preserve the checked-in models, copy the notebooks and CSV into a separate working directory before running the cells in order.

| Notebook | Output file |
| --- | --- |
| [Baseline](RandomForest_Bank.ipynb) | `random_forest_bank_pipeline.joblib` |
| [Individual experiment](RandomForest_Bank_Individu.ipynb) | `best_random_forest_bank.joblib` |

Only load Joblib files from trusted sources.

<details>
<summary>Original project documentation</summary>

# Bank Marketing Classification using Random Forest

Implementasi algoritma **Random Forest** untuk melakukan klasifikasi pada **Bank Marketing Dataset** menggunakan **Scikit-Learn**.

## 📌 Deskripsi

Project ini merupakan implementasi praktikum Machine Learning yang membahas proses klasifikasi menggunakan algoritma **Random Forest**. Notebook mencakup seluruh tahapan mulai dari Data Understanding hingga evaluasi model.

Tahapan yang dilakukan meliputi:

- Data Understanding
- Feature Selection
- Data Preprocessing
- Train-Test Split
- Pipeline
- Random Forest Classification
- Model Evaluation
- Out-of-Bag (OOB) Evaluation
- Hyperparameter Analysis
- Feature Importance
- Save & Load Model
- Prediction on New Data

---

## 📂 Dataset

Dataset yang digunakan adalah **Bank Marketing Dataset**.

Target klasifikasi:

- **yes** → Nasabah berlangganan deposito.
- **no** → Nasabah tidak berlangganan deposito.

---

## 🛠️ Library

- Pandas
- NumPy
- Matplotlib
- Scikit-Learn
- Joblib

---

## 📈 Algoritma

Model yang digunakan:

- Random Forest Classifier

Tahapan preprocessing:

- SimpleImputer
- OneHotEncoder
- ColumnTransformer
- Pipeline

---

## 📊 Evaluasi Model

Model dievaluasi menggunakan:

- Accuracy
- Confusion Matrix
- Classification Report
- Out-of-Bag (OOB) Score

Selain itu dilakukan analisis pengaruh hyperparameter:

- `n_estimators`
- `max_depth`

---

## 📁 Struktur Project

```
bank-marketing-random-forest/
│
├── bank.csv
├── RandomForest_Bank.ipynb
├── RandomForest_Bank_Individu.ipynb
├── random_forest_bank_pipeline.joblib
├── best_random_forest_bank.joblib
└── README.md
```

---

## 👤 Author

**Gumelar Akhirul Ramadhan**  
NIM: 0920240027  
Program Studi Teknologi Rekayasa Perangkat Lunak  
Politeknik Astra

</details>
