# PharmaLaunchSim – Probabilistic Drug Launch Forecasting Platform

## Overview

**PharmaLaunchSim** is a probabilistic drug launch forecasting platform that estimates commercial outcomes for a new pharmaceutical product under uncertainty.

Instead of generating a single sales estimate, the platform models the entire distribution of possible outcomes using **Monte Carlo simulation**, enabling risk-aware decision making through **P10, P50, and P90** scenarios.

The model follows a patient funnel approach commonly used in the pharmaceutical industry:

```text
Eligible Patients
        ↓
Diagnosed Patients
        ↓
Treated Patients
        ↓
Patients Prescribed Our Drug
        ↓
Revenue Forecast
```

The project combines epidemiology assumptions, launch adoption curves, and uncertainty modelling to provide a realistic estimate of future drug revenues over a 5-year horizon.

---

## Features

* Patient funnel based demand forecasting
* Monte Carlo simulation with 10,000+ iterations
* Logistic/Bass diffusion launch adoption curves
* P10, P50, and P90 scenario generation
* Tornado sensitivity analysis
* Interactive Streamlit dashboard
* Revenue distribution and fan chart visualizations
* Export forecasts to CSV and Excel

---

## Business Problem

Drug manufacturers launch products with significant uncertainty:

* How many patients will be diagnosed?
* How quickly will physicians adopt the therapy?
* What will be the net realized price?
* How much revenue can be expected in Years 1–5?
* What are the downside and upside risks?

Traditional forecasting methods provide a single estimate.

**PharmaLaunchSim** instead provides a probability distribution of outcomes, helping stakeholders understand both expected performance and uncertainty.

---

## Forecasting Framework

The revenue model is based on:

```text
Revenue

=

Eligible Population

×

Diagnosis Rate

×

Treatment Rate

×

Market Share

×

Net Price

×

(1 - Gross-to-Net Discount)
```

where:

| Variable            | Description                                        |
| ------------------- | -------------------------------------------------- |
| Eligible Population | Patients suffering from the disease                |
| Diagnosis Rate      | Percentage of patients diagnosed                   |
| Treatment Rate      | Percentage of diagnosed patients receiving therapy |
| Market Share        | Share captured by the launched drug                |
| Net Price           | Realized price after rebates                       |
| Gross-to-Net        | Discounts and payer adjustments                    |

---

## Launch Adoption Curve

Drug adoption is modelled using a logistic diffusion curve:

```text
Market Share(t)

=

Peak Share

/

(1 + exp(-k(t-midpoint)))
```

where:

* Peak Share → Maximum achievable market share
* k → Ramp speed
* Midpoint → Time to half adoption

This creates realistic S-shaped launch trajectories.

---

## Monte Carlo Simulation

Instead of using fixed assumptions, uncertain inputs are sampled from probability distributions.

### Example Distributions

| Parameter           | Distribution |
| ------------------- | ------------ |
| Eligible Population | Normal       |
| Diagnosis Rate      | Beta         |
| Treatment Rate      | Beta         |
| Peak Market Share   | Triangular   |
| Net Price           | Normal       |
| Gross-to-Net        | Beta         |

For each simulation:

1. Sample uncertain parameters
2. Compute market share trajectory
3. Estimate annual revenue
4. Store outputs

The process is repeated **10,000+ times** to generate a distribution of outcomes.

---

## Scenario Planning

The simulation output is summarized using:

| Scenario | Description        |
| -------- | ------------------ |
| P10      | Pessimistic case   |
| P50      | Median / Base case |
| P90      | Optimistic case    |

These scenarios help answer:

* What is the most likely revenue?
* What is the downside risk?
* What is the upside opportunity?

---

## Sensitivity Analysis

A tornado analysis is performed to identify the assumptions that drive the most uncertainty.

Example:

```text
Peak Share           ███████████

Diagnosis Rate       ████████

Net Price            █████

Treatment Rate       ███

Population           ██
```

This helps prioritize:

* Additional market research
* Epidemiology studies
* Physician surveys
* Pricing and payer strategy

---

## Dashboard

The Streamlit dashboard allows users to:

* Adjust epidemiology assumptions
* Modify pricing inputs
* Change market share assumptions
* Run Monte Carlo simulations
* View fan charts and revenue distributions
* Compare P10, P50, and P90 scenarios

---

## Project Structure

```text
pharma-launch-sim/

data/
├── epidemiology.csv
├── analogue_drugs.csv
├── pricing_assumptions.csv

src/
├── patient_funnel.py
├── distributions.py
├── diffusion_models.py
├── monte_carlo.py
├── sensitivity.py
├── visualization.py

app/
├── streamlit_app.py

outputs/
├── fan_charts/
├── histograms/
├── tornado/
├── forecast_csv/

README.md
requirements.txt
```

---

## Tech Stack

* Python
* NumPy
* Pandas
* SciPy
* Plotly
* Streamlit
* Matplotlib

---

## Future Enhancements

* Bayesian parameter estimation using PyMC
* Real-world epidemiology datasets
* Multi-country launch simulations
* Competitor entry modelling
* Portfolio forecasting for multiple drugs
* Docker deployment and cloud hosting

---

## Sample Resume Entry

**PharmaLaunchSim – Probabilistic Drug Launch Forecasting Platform**

Developed a patient-funnel based drug launch forecasting engine using Monte Carlo simulation to model uncertainty in epidemiology, pricing, and market adoption. Generated P10/P50/P90 revenue scenarios across a 5-year horizon and performed tornado sensitivity analysis through an interactive Streamlit dashboard.
