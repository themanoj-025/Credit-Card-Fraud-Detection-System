# FraudLens — Repository Analysis (`brag-output/analysis.md`)

## One-Sentence Summary
A production-grade credit card fraud detection and explainability system. It integrates supervised gradient-boosted ensembles (XGBoost, LightGBM, Rand

## Tech Stack
- Python
- Docker
- Docker Compose

## Key Capabilities (From README.md)
- **Supervised Classification:** Detects transaction anomalies on highly imbalanced credit card datasets using tuned XGBoost, Lig
- **Strict Data Leakage Prevention:** Scalers, imputation baselines, and feature transformations are fit strictly on training splits b
- **Transparent Model Explainability:** Computes exact TreeSHAP values for every transaction, pinpointing which specific features (e.g.,

## Top-Level Layout
- alembic/
- api/
- app/
- data/
- Dataset/
- docs/
- infra/
- mlruns/
