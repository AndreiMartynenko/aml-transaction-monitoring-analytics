# AML Transaction Monitoring & Typology Analysis

## Overview
An end-to-end Anti-Money Laundering (AML) transaction monitoring and risk analysis project built using **PostgreSQL** and **Python**. The goal of this repository is to simulate real-world financial crime compliance workflows: profiling raw payment data, designing rule-based detection queries for known money-laundering typologies, tuning alert thresholds to reduce false positives, and building an explainable risk-scoring pipeline.

## Dataset
* **Source:** IBM Transactions for Anti-Money Laundering (AML) (`HI-Small_Trans.csv`)
* **Scope:** Synthetic multi-bank transaction logs including timestamps, sender/receiver accounts, payment formats (`ACH`, `Wire`, `Cheque`, `Bitcoin`, `Credit Card`), cross-currency conversions, and ground-truth `Is Laundering` labels (used strictly for post-rule validation).