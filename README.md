# 🌫️ India Air Quality Analysis & Prediction

A data science project analyzing air pollution levels across Indian states and cities using real monitoring station data. The project performs exploratory data analysis (EDA), visualizes pollution patterns, and builds a machine learning model to predict average pollutant levels.

---

## 📊 Dataset

The dataset contains air quality readings from pollution monitoring stations across India, with the following key columns:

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

### Distribution Dashboard
Histograms with mean and median markers for `pollutant_min`, `pollutant_max`, `pollutant_avg`, and `pollution_range` — all showing right-skewed distributions typical of environmental data.

### Correlation Heatmap
Shows strong correlations between `pollutant_max` and `pollutant_avg` (0.9), and between `pollution_range` and `pollutant_max` (0.96).

### Pollution Outliers
Box plot of `pollutant_avg` revealing significant high-end outliers beyond 150+.

### Range vs Avg & Min vs Avg
Scatter plots showing linear relationships between pollution range/min values and the average pollutant level.

### Top Polluted States
Bar chart of the 5 most polluted Indian states:
1. Delhi
2. Himachal Pradesh
3. Madhya Pradesh
4. Uttar Pradesh
5. Rajasthan

### Pollution Levels Distribution
Count of readings across pollution categories — majority fall in the **Low** category, with a notable **Moderate** spike.

### Actual vs Predicted
Scatter plot comparing model predictions against actual values, with a near-diagonal trend indicating good model fit.

---

## 🤖 Machine Learning Model

- **Target Variable:** `pollutant_avg`
- **Features Used:** `latitude`, `longitude`, `pollutant_min`, `pollutant_max`, `pollution_range`
- **Model:** Regression (linear/ensemble — see source code)
- **Evaluation:** Actual vs Predicted scatter plot shows strong predictive performance

---

## 🛠️ Tech Stack

- **Python 3.x**
- **pandas** — data loading and manipulation
- **numpy** — numerical operations
- **matplotlib** — base plotting
- **seaborn** — statistical visualizations
- **scikit-learn** — machine learning model and evaluation

---

## 🚀 Getting Started

### 1. Clone the repository
```bash
git clone https://github.com/your-username/india-air-quality-analysis.git
cd india-air-quality-analysis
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

## 📁 Project Structure

```
india-air-quality-analysis/
│
├── ProjectFinal375.py       # Main analysis and ML script
├── data/
│   └── air_quality.csv      # Dataset (add your dataset here)
├── outputs/
│   └── *.png                # Generated plots
└── README.md
```

---

## 📌 Key Insights

- **Delhi** is consistently the most polluted state in the dataset.
- **PM10 and PM2.5** are the most commonly measured pollutants.
- Pollution readings are heavily right-skewed — most stations record low values, but extreme outliers exist.
- `pollutant_max` is the strongest predictor of `pollutant_avg` (correlation: 0.90).
- The ML model generalizes well across the pollution range, as evidenced by the near-linear Actual vs Predicted plot.

---

## 🙌 Acknowledgements

- Data sourced from Indian pollution monitoring stations (APPCB, PCBA, APSPCB, etc.)
- Project developed as part of coursework / data science portfolio

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
