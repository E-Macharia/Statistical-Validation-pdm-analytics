# Statistical Validation & Predictive Maintenance Prototype (Week 6 Assignment)

**Author**: Evans Macharia

---

## 📌 Project Overview

This repository contains my individual submission for the Week 6 Operational Analytics and Predictive Maintenance (PdM) assignment. The project implements a complete data-to-insight pipeline, transitioning from reactive, calendar-based maintenance to a proactive, AI-driven condition-monitoring model for centrifugal pumps.

It covers three core domains:

1. **Statistical Validation**: Rigorous hypothesis testing using `scipy.stats` (Welch's T-test and one-way ANOVA) and Welch's t-interval for 95% confidence intervals on operational telemetry.
2. **PdM Feature Engineering**: Timeseries feature extraction (rolling mean, rolling RMS, and rolling peak-to-peak volatility) to capture mechanical degradation trends and isolate sensor noise.
3. **Predictive Modeling & Business Translation**: High-recall classifier to predict 7-day failure risk and regression models to estimate Remaining Useful Life (RUL), mapped directly to unplanned downtime cost avoidance, ROI, and executive decision-making.

---

## 📁 Repository Structure

* 📓 **[week6_stats_and_pdm.ipynb](file:///c:/Users/USER/Desktop/Inuka_PLP_Projects/Week_6_Assignment/week6_stats_and_pdm.ipynb)**: My primary Jupyter notebook containing clean operational datasets, data cleaning, statistical validation, feature formulas, degradation trend graphs, machine learning models, and business implication analyses.
* 📄 **[deliverables/Week6_Communication_Briefs_Evans_Macharia.pdf](file:///c:/Users/USER/Desktop/Inuka_PLP_Projects/Week_6_Assignment/deliverables/Week6_Communication_Briefs_Evans_Macharia.pdf)**: A 2-page ReportLab PDF containing:

  * **Brief A (Technical)**: Explaining the rolling sensor logic, t-test results, and pipeline metrics (accuracy, sensitivity, false positives) to Reliability Engineers.
  * **Brief B (Executive)**: Highlighting the financial business case, risk reduction, and pilot ROI for the Chief Financial Officer (CFO), with no technical jargon.
  * **Reflection**: A brief paragraph reflecting on the experience of context-switching between technical modeling and financial business communication.
* 📊 **[data/pdm_synthetic_sensor_data.csv](file:///c:/Users/USER/Desktop/Inuka_PLP_Projects/Week_6_Assignment/data/pdm_synthetic_sensor_data.csv)**: Operational and sensor logs across 24 centrifugal pump assets (comprising 2,640 records).

---

## 📊 Core Analytical Findings & Performance

### 1. Statistical Validation (`scipy.stats`)

* **Vibration levels by shift (Welch's Independent T-test)**:
  * **Null Hypothesis ($H_0$)**: $\mu_{\text{Day}} = \mu_{\text{Night}}$ (Vibration means do not differ).
  * **Alternative Hypothesis ($H_1$)**: $\mu_{\text{Day}} \neq \mu_{\text{Night}}$ (Vibration means are different).
  * **Result**: Welch's $t$-statistic = `-2.743` | $p$-value = `0.00613` (Reject $H_0$).
  * **95% Confidence Interval for Difference (Day - Night)**: `[-0.1585, -0.0273]` g.
  * **Operational Context**: We are 95% confident that vibration is significantly higher during the night shift. This validates shift-level scheduling and environmental influences (such as nighttime cooling altering metal expansion) as predictive inputs.
* **Operating pressure by regional depot (One-Way ANOVA)**:
  * **F-statistic**: `42.30` | $p$-value = `0.00000` (Reject $H_0$; pressures differ significantly across depots due to geographical topography and local pipe friction losses).

### 2. Sensor Feature Engineering

We smooth instantaneous sensor noise to expose physical bearing/seal degradation over a 6-period (36-hour) rolling window:

$$
\text{Rolling Mean} = \frac{1}{k}\sum_{i=0}^{k-1}x_{t-i}
$$

$$
\text{Rolling RMS (Root Mean Square)} = \sqrt{\frac{1}{k}\sum_{i=0}^{k-1}x_{t-i}^2}
$$

$$
\text{Rolling Peak-to-Peak Range} = \max(X_{[t-5, t]}) - \min(X_{[t-5, t]})
$$

*The degradation trend showing raw vibration versus rolling features is visualised and saved at `deliverables/figures/pump_001_vibration_trends.png`.*

### 3. Machine Learning Models

* **Logistic Regression Classifier (7-Day Failure Risk)**:
  * **Overall Accuracy**: **94.7%**
  * **Sensitivity (Recall)**: **81.9%** (Successfully intercepts 82% of impending breakdowns 7 days before failure).
  * **False Positive Rate**: **1.0%** (Extremely low false alarm rate, eliminating technician alert fatigue and unnecessary preventive shutdowns).
* **Linear Regression RUL Model**:
  * **Mean Absolute Error (MAE)**: **109.0 hours** (~4.5 days). Used as a secondary priority queue index for flagged assets.

---

## 💼 CFO Business Case & Financial Impact

Translating the machine learning classifier metrics into cash flow results:

* **Unplanned Emergency Breakdown Cost**: $25,000 / event (rush parts, emergency labor, downstream throughput losses).
* **Planned Predictive Repair Cost**: $5,000 / event (maintenance scheduled in advance, regular technician shifts, pre-ordered seals/bearings).
* **Avoided Cost Per Prevented Failure**: $20,000.
* **False Alarm Inspection Cost**: $500 (labor check).
* **Net Annual Savings**: **$807,000** for the 24-pump fleet (based on preventing 41 failures and managing ~26 false alarms).
* **Projected Annual ROI**: **538%** on the initial pilot software/integration budget of $150,000.

---

## 🚀 How to Run the Project

### Prerequisites

Ensure you have the required packages installed:

```bash
pip install numpy pandas scipy scikit-learn reportlab matplotlib seaborn
```

### 1. Run the Analysis Jupyter Notebook

You can open and execute the cells inside `week6_stats_and_pdm.ipynb` using Jupyter Notebook, JupyterLab, or the VS Code Jupyter Extension:

```bash
jupyter notebook week6_stats_and_pdm.ipynb
```

### 2. Compile/Regenerate the PDF Deliverables

If you wish to compile or update the ReportLab PDF briefs and capstone proposal documents from source:

```bash
python build_week6_deliverables.py
```

This will rebuild and overwrite the files inside the `deliverables/` folder.
