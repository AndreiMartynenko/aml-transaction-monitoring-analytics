
# AML Transaction Monitoring & Typology Analysis

## Project Status

🚧 Under Development — December 2026

## Overview

An end-to-end Financial Crime Analytics project focused on
Anti-Money Laundering (AML) transaction monitoring, suspicious
activity detection and money laundering typology analysis.

The project simulates real-world banking and financial crime
compliance workflows using synthetic multi-bank transaction data.

## Business Objectives

- Profile and validate financial transaction data.
- Identify potentially suspicious transaction patterns.
- Develop SQL-based transaction monitoring rules.
- Analyse money laundering typologies.
- Evaluate detection effectiveness and false positives.
- Calibrate transaction monitoring thresholds.
- Develop an explainable risk-scoring framework.
- Visualise financial crime risk through interactive dashboards.

## Dataset

- Source: IBM Transactions for Anti-Money Laundering (AML)
- Dataset: `HI-Small_Trans.csv`
- Data type: Synthetic multi-bank transactions
- Ground truth: `Is Laundering`

Ground-truth labels will be excluded from detection rule
inputs and used for subsequent evaluation.

## Technology Stack

| Technology | Purpose |
|---|---|
| PostgreSQL | Database management |
| SQL | Transaction monitoring and data analysis |
| Python | Advanced financial crime analytics |
| pandas | Data processing and transformation |
| Jupyter | Exploratory data analysis |
| Power BI | Risk reporting and visualisation |
| VS Code | Development environment |
| Git & GitHub | Version control and documentation |

## AML Typologies

- High-value transactions
- Structuring
- Rapid movement of funds
- Fan-in and fan-out activity
- Circular transactions
- Unusual transaction frequency
- Cross-currency activity
- Layering

## Project Roadmap

- [ ] 01. Project initiation DONE?
- [ ] 02. Dataset exploration Writing queries?
- [ ] 03. Database architecture
- [ ] 04. Data ingestion
- [ ] 05. Data quality assessment
- [ ] 06. Exploratory SQL analysis
- [ ] 07. AML transaction monitoring
- [ ] 08. Python analytics
- [ ] 09. Power BI reporting
- [ ] 10. Portfolio finalisation

## Expected Deliverables

- Structured PostgreSQL database
- SQL transaction monitoring rules
- Python analytical pipeline
- Detection effectiveness evaluation
- Financial crime risk dashboard
- Technical and business documentation

## Disclaimer

This project uses synthetic financial transaction data for
educational and portfolio purposes.

Transaction monitoring alerts represent indicators of
potential financial crime risk and do not constitute
proof of money laundering.
