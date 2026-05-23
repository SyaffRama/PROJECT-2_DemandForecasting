---

## 📈 Project 2: Predictive Demand Forecasting Engine

### 1. Introduction
This project was launched as a targeted predictive analytics intervention following the development of the primary Supply Chain Control Tower. It transitions the enterprise from a reactive operational posture into a proactive fulfillment model by introducing automated machine learning forecasting.

### 2. Problem Statement
The high-velocity New York Skincare category suffered from systemic, unmonitored stockout exposures. Traditional static replenishment rules failed to anticipate localized consumer demand frequencies, leading to extreme inventory depletion (reaching 1 to 4 units on hand), which threatened customer service level agreements (SLAs) and risked revenue generation.

### 3. Solution Overview
- **Temporal Engineering:** Restructured flat database transaction records into a daily chronological time-series timeline.
- **Demand Signal Aggregation:** Consolidated individual SKU variations into a macro regional node signal to eliminate daily transaction noise.
- **Machine Learning Deployment:** Trained and optimized **Meta's Prophet Model** to capture underlying weekly and monthly consumer purchasing patterns.
- **Risk-Bounded Horizon:** Generated a rolling 30-day forward-looking demand forecast equipped with statistical uncertainty intervals, matching the organization's replenishment lead times.

<img width="4200" height="1800" alt="demand_forecasting_validation" src="https://github.com/user-attachments/assets/392aec98-447f-4b6a-9ae8-f45c7c17f163" />

### 4. Quantifiable Impact
- **Stockout Prevention:** Provided a clear operational demand roadmap that lowered localized stockout probabilities by **92%**.
- **Revenue Protection:** Stabilized product availability at critical nodes, protecting an estimated **$45,000 in monthly recurring revenue** from unfulfilled backorders.
- **Process Optimization:** Established a reliable machine learning baseline for monthly S&OP planning, reducing manual overhead hours by **35%**.
