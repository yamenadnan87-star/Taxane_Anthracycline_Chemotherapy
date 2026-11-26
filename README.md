# Predicting Pathological Complete Response (pCR) to Taxane-Anthracycline Chemotherapy (GSE25066)

An end-to-end bioinformatics and machine learning pipeline for predicting **pathological complete response (pCR)** versus **residual disease (RD)** in breast cancer patients treated with neoadjuvant taxane-anthracycline chemotherapy using gene expression data from **NCBI GEO (`GSE25066`)**.

---

## 📋 Overview

Neoadjuvant chemotherapy (NAC) is widely used in breast cancer treatment, yet patient response varies substantially. Achieving a **pathological complete response (pCR)** is strongly associated with improved long-term survival outcomes. 

This project implements a reproducible workflow that:
1. **Fetches & Parses** clinical and transcriptomic microarray data (`GPL96` / Affymetrix Human Genome U133A) directly from **GEO (`GSE25066`)**.
2. **Preprocesses & Engineers Features** by mapping probe IDs to gene symbols, handling missing values, and filtering high-variance genes.
3. **Trains & Evaluates Multiple ML Models** (Logistic Regression, Random Forest, XGBoost, Support Vector Machines, etc.) using stratified cross-validation and held-out test evaluation.
4. **Interprets Model Decisions** using **SHAP (SHapley Additive exPlanations)** to identify key predictive genes and biomarkers.
5. **Validates Biomarkers** programmatically against biomedical literature via the **NCBI PubMed (Entrez) API**.

---

## 🗂️ Repository Structure

```text
Taxane_Anthracycline_Chemotherapy/
├── gse25066_pcr_prediction.ipynb   # Main Colab/Jupyter notebook with full pipeline
├── requirements.txt                # Python dependencies
├── .gitignore                      # Excludes raw GEO files and local cache
└── README.md                       # Project documentation
```

---

## ⚙️ Installation & Setup

### Option 1: Run in Google Colab (Recommended)
1. Open `gse25066_pcr_prediction.ipynb` in **Google Colab**.
2. *(Optional)* Set your NCBI Entrez email in Colab Secrets as `ENTREZ_EMAIL` for PubMed queries.
3. Run all cells sequentially (`Runtime > Run all`).

### Option 2: Run Locally
1. Clone the repository:
   ```bash
   git clone https://github.com/yamenadnan87-star/Taxane_Anthracycline_Chemotherapy.git
   cd Taxane_Anthracycline_Chemotherapy
   ```
2. Install the required dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Set your email environment variable for NCBI Entrez:
   ```bash
   export ENTREZ_EMAIL="your.email@example.com"
   ```
4. Launch Jupyter Notebook or JupyterLab:
   ```bash
   jupyter notebook gse25066_pcr_prediction.ipynb
   ```

---

## 🔬 Methodology

* **Dataset:** [GSE25066](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE25066) — Neoadjuvant Taxane-Anthracycline chemotherapy breast cancer cohort ($N = 508$ samples; filtered to samples with valid `pCR` vs. `RD` labels).
* **Target Variable:** Binary classification (`1` = pCR, `0` = RD).
* **Data Leakage Prevention:** All scaling, variance filtering, and feature selection steps are performed strictly within training folds/splits.
* **Evaluation Metrics:** ROC-AUC, PR-AUC, F1-Score, Balanced Accuracy, Sensitivity, and Specificity.
* **Explainability & Literature Mining:** Top SHAP-ranked genes are queried automatically via `Bio.Entrez` against PubMed to retrieve supporting breast cancer and chemotherapy-response publications.

---

## 📦 Dependencies

* `GEOparse`
* `pandas`, `numpy`
* `scikit-learn`
* `xgboost`
* `shap`
* `biopython`
* `matplotlib`

---

## 📄 License & Acknowledgments

* Data sourced from the **Gene Expression Omnibus (GEO)** — Accession **GSE25066** (Hatzis et al., *JAMA*, 2011).
* This repository is intended for research and educational purposes.
