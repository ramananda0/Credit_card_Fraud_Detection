# Credit Card Fraud Detection & Risk Threshold Analysis

## Project Overview
Financial institutions face a constant operational trade-off: aggressive fraud rules block legitimate customers and increase manual review costs, while permissive rules expose the business to direct chargeback losses. 

This end-to-end Data Analytics project analyzes credit card transaction behavior to identify high-risk fraud drivers, engineer behavioral anomaly features in SQL and Python, evaluate imbalanced classification models, and determine an **economically optimal alert threshold** visualized in an interactive BI dashboard.

---

## Business Problem & Objectives
1. **Quantify Financial Exposure:** Measure both transaction-level fraud rate and **share of total dollar volume lost** across time windows, transaction amounts, and customer behavior segments.
2. **Engineer Behavioral Signals:** Detect sudden deviations from a cardholder's normal spending baseline (spend velocity bursts, unusual ticket size ratios, and off-hours activity).
3. **Optimize Alert Thresholds:** Move beyond arbitrary `0.50` probability cutoffs by modeling expected net financial cost (`Missed Fraud Loss + Manual Review Friction Cost`) across thresholds.
4. **Enable Analyst Triage:** Deliver a two-page Power BI / Tableau dashboard for executive risk tracking and high-risk transaction queue review.

---

## Key Analytical Insights *(Update with your final dataset metrics)*
* **Severe Class Imbalance:** Fraudulent activity represents **[1.20%]** of total transactions (`[600]` of `[50,000]`) but accounts for **[4.15%]** of total transaction dollar volume due to higher average ticket sizes (`[$185.40]` median fraud vs. `[$33.10]` median legitimate).
* **Temporal Concentration:** Fraud rates spike during late-night hours (**01:00–05:00**), where transaction volume is low but anomaly concentration peaks.
* **Behavioral Separators:** In our baseline simulation, transactions exhibiting both high 1-hour velocity (`3` or more transactions/hour) and spend exceeding `3x` the cardholder's historical median account for **~25%** of total fraud dollar loss, showing that single-signal rules miss fraud driven by either high spend ratios or rapid velocity alone.
* **Cost-Optimal Thresholding:** Tuning the alert probability threshold from `0.50` to **0.25** (at a `$3.50` manual review cost per alert) reduces total expected cost by **~62%**—saving an estimated **$15,400** on the `12,500`-row holdout sample compared to an unmonitored baseline.
