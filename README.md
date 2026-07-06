# AI-Based Early Warning System for Predicting Intradialytic Hypotension
## Academic Notice

This repository contains the implementation of our Final Year Engineering Project developed as part of the B.E. Artificial Intelligence & Data Science program.

The project is published for academic evaluation and professional portfolio purposes only.

Unauthorized copying, redistribution, commercial use, or submission of this work as academic coursework without permission from all project members is prohibited.
## Project Team

- Disha R
- Sriyaa S
- Vishal Dhanda
- Naresh

Institution: Nitte Meenakshi Institute of Technology (NMIT)

Academic Year: 2025–2026

## Overview

Intradialytic Hypotension (IDH) is one of the most common complications occurring during hemodialysis, characterized by a sudden drop in blood pressure during treatment. Early identification of physiological instability can help clinicians take preventive measures before severe hypotension occurs.

This project proposes an **AI-Based Early Warning System** that uses **Isolation Forest anomaly detection** to identify abnormal physiological instability patterns associated with potential IDH risk. The current implementation is a **Phase-1 Proof-of-Concept (PoC)** developed using a historical dialysis dataset to validate the feasibility of anomaly-based monitoring.

The long-term goal of this project is to develop a **real-time AI-assisted bedside monitoring system** capable of continuously acquiring physiological data, analyzing patient stability, and generating early warning alerts during dialysis.

---

# Problem Statement

Most existing IDH prediction systems:

- Use large clinical feature sets (30–99 variables)
- Depend on supervised machine learning models
- Require extensive hospital infrastructure
- Focus on predicting IDH after significant physiological changes
- Are difficult to deploy in low-resource healthcare environments

This project addresses these limitations by developing a lightweight anomaly detection framework capable of identifying physiological instability before severe hypotension develops.

---

# Project Objectives

- Develop an AI-based early warning framework for predicting Intradialytic Hypotension (IDH).
- Detect abnormal physiological instability patterns using anomaly detection.
- Generate anomaly scores and classify patient risk levels.
- Provide early warning alerts for high-risk instability conditions.
- Establish a foundation for future real-time physiological monitoring using sensor inputs.

---

# Dataset

## Dataset Source

**Mendeley Hemodialysis Dataset**

The prototype uses a publicly available historical dialysis dataset collected from real hemodialysis sessions.

### Dataset Statistics

- Total Dialysis Sessions: **97,640**
- Total Patients: **758**
- Dataset Type: Historical Hemodialysis Records
- Target Variable:
  - **0 → No IDH**
  - **1 → IDH**

The dataset contains physiological and dialysis-related parameters collected during each dialysis session.

---

# Feature Optimization

The original dataset contained approximately **23 physiological and dialysis-related features**.

To reduce computational complexity and improve deployment feasibility, feature optimization was performed, resulting in **12 clinically relevant features**.

## Selected Features

- AGE_val (Patient Age)
- SEX_grp (Gender)
- DIA (Dialyzer Type)
- TEC (Dialysis Technique)
- WDR (Dry Weight)
- IWG (Interdialytic Weight Gain)
- HBT (Dialysate Temperature)
- APR (Arterial Pressure)
- TMP (Transmembrane Pressure)
- SBP (Systolic Blood Pressure)
- DBP (Diastolic Blood Pressure)
- HRA (Heart Rate)

### Feature Engineering

An additional cardiovascular feature was generated:

**Pulse Pressure = SBP − DBP**

This feature improves physiological instability analysis by representing arterial pressure variation.

---

# Data Preprocessing

The following preprocessing pipeline was implemented:

### 1. Dataset Loading
- Imported historical dialysis dataset.
- Verified feature names and dataset structure.

### 2. Feature Selection
- Selected optimized physiological parameters.
- Removed unnecessary attributes.

### 3. Data Preparation
- Separated input features (X).
- Separated target labels (TARGET).

### 4. Feature Scaling
Applied **StandardScaler** to normalize all numerical features.

Purpose:
- Eliminate scale differences
- Improve model stability
- Ensure equal contribution of all features

### 5. Normal Session Selection

Only **normal dialysis sessions (TARGET = 0)** were used for training.

This enables the model to learn normal physiological behavior and detect abnormal deviations.

---

# Model Used

## Isolation Forest

The project uses the **Isolation Forest** anomaly detection algorithm.

Unlike supervised classification models, Isolation Forest:

- Learns normal physiological behavior.
- Detects abnormal physiological deviations.
- Generates anomaly scores instead of direct disease predictions.
- Performs well with naturally imbalanced datasets.

### Model Parameters

- n_estimators = 200
- contamination = 0.2
- random_state = 42

---

# Project Workflow


Historical Dialysis Dataset
            ↓
Feature Optimization
(23 → 12 Features)
            ↓
Data Preprocessing
• Cleaning
• Feature Selection
• Normalization
            ↓
Feature Engineering
(Pulse Pressure)
            ↓
Isolation Forest
            ↓
Anomaly Score Generation
            ↓
Risk Classification
            ↓
Early Warning Alert Generation
            ↓
Monitoring & Visualization
            ↓
Continuous Monitoring Simulation

---

# Risk Classification

The generated anomaly scores are mapped into four clinical risk levels.

| Anomaly Score | Risk Level |
|---------------|------------|
| > 0.05 | Normal |
| 0 to 0.05 | Moderate |
| -0.05 to 0 | High Risk |
| < -0.05 | Critical |

High Risk and Critical sessions trigger early warning alerts.

---

# Evaluation

The prototype was evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- Classification Report
- Confusion Matrix

Overall prototype accuracy:

**≈71%**

---

# Visualizations

The project includes:

- Feature Correlation Heatmap
- Confusion Matrix
- Anomaly Score Trend
- Risk Level Distribution
- Continuous Monitoring Simulation

---

# Current Prototype (Phase-1)

The current proof-of-concept successfully demonstrates:

- Historical dialysis dataset analysis
- Feature optimization (23 → 12)
- Pulse pressure feature engineering
- Data preprocessing and normalization
- Isolation Forest anomaly detection
- Anomaly score generation
- Risk-level classification
- Early warning alert simulation
- Monitoring visualization
- Continuous monitoring simulation

---

# Future Implementation

The final system is intended to become a **real-time AI-based early warning system** capable of continuously monitoring dialysis patients.

Future enhancements include:

- Integration with Blood Pressure (BP) Monitor
- Integration with MAX30102 Pulse Sensor
- Continuous real-time physiological data acquisition
- ESP32-based communication module
- Automated feature extraction from live sensor data
- Real-time anomaly detection
- Live risk classification
- Early warning notifications for healthcare professionals
- Cloud-based monitoring dashboard
- Mobile alert system
- Clinical validation using real patient data
- Deployment in resource-constrained dialysis environments

---

# Technology Stack

- Python
- Pandas
- NumPy
- Scikit-learn
- Isolation Forest
- Matplotlib
- Seaborn
- Google Colab

---

# Repository Structure


.
├── IDH_Anomaly_Detection.ipynb
├── README.md
├── dataset/
├── images/
└── results/


---

# Future Vision

The completed system aims to continuously collect physiological parameters directly from bedside sensors, analyze patient stability using AI, identify early signs of Intradialytic Hypotension, and generate timely alerts for healthcare professionals before severe hypotensive events occur.

This Phase-1 prototype validates the feasibility of the proposed anomaly-based monitoring framework and serves as the foundation for future real-time deployment.

---
## Copyright

© 2026 Project Team. All Rights Reserved.

This project is the intellectual work of the above project team.

No part of this repository may be copied, modified, redistributed, or submitted as academic work without permission from the project team.
