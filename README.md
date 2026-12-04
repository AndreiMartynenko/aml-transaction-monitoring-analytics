# AML Transaction Monitoring & Typology Analysis

## Overview
An end-to-end Anti-Money Laundering (AML) transaction monitoring and risk analysis project built using **PostgreSQL** and **Python**. The goal of this repository is to simulate real-world financial crime compliance workflows: profiling raw payment data, designing rule-based detection queries for known money-laundering typologies, tuning alert thresholds to reduce false positives, and building an explainable risk-scoring pipeline.

## Dataset
* **Source:** IBM Transactions for Anti-Money Laundering (AML) (`HI-Small_Trans.csv`)
* **Scope:** Synthetic multi-bank transaction logs including timestamps, sender/receiver accounts, payment formats (`ACH`, `Wire`, `Cheque`, `Bitcoin`, `Credit Card`), cross-currency conversions, and ground-truth `Is Laundering` labels (used strictly for post-rule validation).

## Project Roadmap
- [x] **Phase 1: Environment & Data Ingestion** — Load transaction logs into PostgreSQL and validate schema/data integrity.
- [ ] **Phase 2: Exploratory Data Profiling (SQL)** — Analyze transaction volumes, channel distributions, currency mismatches, and baseline risk exposure.
- [ ] **Phase 3: Rule-Based Typology Detection (SQL)** — Write modular queries to detect key laundering patterns:
  - *Structuring / Fan-Out:* High-frequency outbound transfers to multiple distinct beneficiaries.
  - *Collection / Fan-In:* Rapid consolidation of funds from unrelated senders.
  - *Rapid Pass-Through (Layering):* Inflow-to-outflow velocity anomalies within short time windows.
  - *Round-Tripping:* Circular fund flows across linked accounts.
- [ ] **Phase 4: Threshold Tuning & Precision/Recall Evaluation** — Benchmark SQL rules against ground-truth flags to quantify false-positive reduction.
- [ ] **Phase 5: Behavioral Feature Engineering & Explainable ML (Python)** — Build account-level velocity features in `pandas`, train a classification model (`scikit-learn` / `XGBoost`), and generate investigator-ready risk explanations (`SHAP`).

## Repository Structure
```text
├── sql/
│   ├── 01_data_profiling.sql       # Volume, payment format, and currency mismatch checks
│   └── 02_typology_rules.sql       # Rule-based AML detection queries (in progress)
├── python/                         # Feature engineering and risk scoring scripts (upcoming)
├── notes/
│   └── investigation_log.md        # Observations, query bottlenecks, and threshold tuning notes
└── README.md