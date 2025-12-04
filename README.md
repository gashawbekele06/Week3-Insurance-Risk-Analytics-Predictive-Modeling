# Week3-Insurance-Risk-Analytics-Predictive-Modeling

Insurance Risk Analytics &amp; Predictive Modeling

This repository hosts Task 1 deliverables for **AlphaCare Insurance Solutions (ACIS)**:

- Git/GitHub with CI
- Exploratory Data Analysis (EDA) of historical auto insurance claims/premiums (2014–2015)
- Loss ratio and risk segmentation by Province, VehicleType, Gender, Make/Model
- Temporal trends and outlier detection

## Dataset

- **Name**: MachineLearningRating_v3 (CSV/XLSX)
- **Key columns**: TransactionMonth, TotalPremium, TotalClaims, Province, PostalCode, VehicleType, Gender, Make, Model, CoverType, Product, etc.

## How to run (local)

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt

# Put the dataset here:
cp /path/to/MachineLearningRating_v3.csv data/raw/

# Run the EDA pipeline:
python src/eda/run_eda.py \
  --in data/raw/MachineLearningRating_v3.csv \
  --outdir reports
```
