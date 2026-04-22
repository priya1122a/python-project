# 🌫️ India Air Quality Analysis & Prediction

> A data science project analyzing air pollution levels across Indian states and cities using real monitoring station data. Performs EDA, visualizes pollution patterns, and builds a machine learning model to predict average pollutant levels.

![Python](https://img.shields.io/badge/Python-3.x-blue?style=flat&logo=python)
![pandas](https://img.shields.io/badge/pandas-Data%20Analysis-green?style=flat&logo=pandas)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-orange?style=flat&logo=scikit-learn)
![License](https://img.shields.io/badge/License-MIT-yellow?style=flat)

---

## 📌 Table of Contents

- [Overview](#overview)
- [Dataset](#dataset)
- [Features](#features)
- [Visualizations](#visualizations)
- [Machine Learning Model](#machine-learning-model)
- [Tech Stack](#tech-stack)
- [Getting Started](#getting-started)
- [Project Structure](#project-structure)
- [Key Insights](#key-insights)
- [Acknowledgements](#acknowledgements)
- [License](#license)

---

## 🔎 Overview

Air pollution is one of the most critical environmental challenges in India. This project uses real-world data from pollution monitoring stations across Indian states to:

- Analyze the distribution and trends of various pollutants
- Classify pollution levels into categories (Low, Moderate, High, Severe)
- Identify the most polluted states
- Build a regression model to predict average pollutant concentration

---

## 📊 Dataset

The dataset contains air quality readings from pollution monitoring stations across India (sourced from boards like APPCB, PCBA, APSPCB, etc.).

### Sample Data Preview

![Dataset Preview](images/dataset.png)

### Columns

| Column | Description |
|---|---|
| `country` | Country (India) |
| `state` | Indian state |
| `city` | City name |
| `station` | Monitoring station name |
| `last_update` | Timestamp of last reading |
| `latitude` | Station latitude |
| `longitude` | Station longitude |
| `pollutant_id` | Type of pollutant (PM2.5, PM10, SO2, NO2, NH3, OZONE, CO) |
| `pollutant_min` | Minimum pollutant reading |
| `pollutant_max` | Maximum pollutant reading |
| `pollutant_avg` | Average pollutant reading |

---

## 🔍 Features

- **Exploratory Data Analysis (EDA)** — distribution plots, correlation heatmaps, and outlier detection
- **Pollution Level Classification** — categorizes readings into Low, Moderate, High, and Severe
- **Top Polluted States Ranking** — identifies the most polluted Indian states
- **Machine Learning Prediction** — predicts `pollutant_avg` using regression
- **Multiple Visualizations** — scatter plots, bar charts, histograms, and box plots

---

## 📈 Visualizations

### 📉 Distribution Dashboard
Histograms with mean (red dashed) and median (blue dashed) markers for `pollutant_min`, `pollutant_max`, `pollutant_avg`, and `pollution_range` — all showing right-skewed distributions typical of environmental data.

![Distribution Dashboard](images/distribution_dashboard.png)

---

### 🔥 Correlation Heatmap & Pollution Outliers
- **Heatmap** reveals strong correlations: `pollutant_max` ↔ `pollutant_avg` = **0.90**, `pollution_range` ↔ `pollutant_max` = **0.96**
- **Box plot** of `pollutant_avg` exposes significant high-end outliers beyond 150+

![Correlation Heatmap and Outliers](images/correlation_outliers.png)

---

### 📐 Range vs Avg & Min vs Avg
Scatter plots confirming strong linear relationships between `pollution_range` / `pollutant_min` and the target variable `pollutant_avg`.

![Range vs Avg and Min vs Avg](images/scatter_plots.png)

---

### 🏙️ Top Polluted States & Pollution Levels
- **Bar chart** ranks the 5 most polluted states: Delhi → Himachal Pradesh → Madhya Pradesh → Uttar Pradesh → Rajasthan
- **Pollution level distribution**: majority of readings fall in the **Low** category; a notable **Moderate** group also exists

![Top Polluted States and Pollution Levels](images/states_levels.png)

---

### 🤖 Actual vs Predicted
The model's predictions closely follow the ideal diagonal — demonstrating strong regression performance across the full pollution range.

![Actual vs Predicted](images/actual_vs_predicted.png)

---

## 🧠 Machine Learning Model

| Component | Detail |
|---|---|
| **Target Variable** | `pollutant_avg` |
| **Features Used** | `latitude`, `longitude`, `pollutant_min`, `pollutant_max`, `pollution_range` |
| **Model Type** | Regression |
| **Evaluation** | Actual vs Predicted scatter plot — near-diagonal alignment |

---

## 🛠️ Tech Stack

| Library | Purpose |
|---|---|
| `pandas` | Data loading and manipulation |
| `numpy` | Numerical operations |
| `matplotlib` | Base plotting |
| `seaborn` | Statistical visualizations |
| `scikit-learn` | Machine learning model and evaluation |

---

## 🚀 Getting Started

### 1. Clone the repository
```bash
git clone https://github.com/priya1122a/python-project.git
cd python-project
```

### 2. Install dependencies
```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

### 3. Run the project
```bash
python ProjectFinal375.py
```

---



> 💡 **To display images in the README:** create an `images/` folder in your repo and upload the 6 plot screenshots with the filenames listed above.

---

## 💡 Key Insights

- 🏙️ **Delhi** is consistently the most polluted state in the dataset.
- 🌫️ **PM10 and PM2.5** are the most commonly measured pollutants.
- 📊 Pollution readings are **heavily right-skewed** — most stations record low values, but extreme outliers exist.
- 🔗 `pollutant_max` is the **strongest predictor** of `pollutant_avg` (correlation: **0.90**).
- ✅ The ML model **generalizes well** across the pollution range, as evidenced by the near-linear Actual vs Predicted plot.
- 📉 The mean consistently exceeds the median across all features — confirming positive skew driven by pollution spikes.

---

## 🙌 Acknowledgements

- Data sourced from Indian pollution monitoring stations (APPCB, PCBA, APSPCB, etc.)
- Project developed as part of coursework / data science portfolio

---

