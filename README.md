🌊 AquaSentinel — Smart Water Quality & Supply Prediction System
(Hybrid AIS + GWO Optimized CNN-LSTM Model)
🧭 Overview

AquaSentinel is an intelligent system designed to predict and monitor water quality and supply conditions in real time.
It integrates IoT sensor data (pH, turbidity, TDS, chlorine, temperature) with an AI-powered model that uses a Hybrid Artificial Immune System (AIS) + Grey Wolf Optimizer (GWO) to fine-tune a CNN-LSTM neural network for forecasting and anomaly detection.

💡 Problem Statement

Modern water systems often face:

Unmonitored contamination and chemical imbalance

Delayed manual testing and slow quality reporting

Inefficient refill/supply predictions

Lack of automated valve control or alert mechanisms

⚙️ Proposed Solution

AquaSentinel combines AI optimization with sensor analytics to:
✅ Predict Water Quality Index (WQI) and potability
✅ Detect contamination patterns early
✅ Forecast reservoir refill needs
✅ Send automated alerts or valve control commands

🧠 Hybrid Optimization Logic
Phase	Optimizer	Role	Description
1️⃣	AIS	Exploration	Generates diverse immune-inspired candidate solutions to cover global search space
2️⃣	GWO	Exploitation	Fine-tunes the best AIS results using wolf hierarchy (alpha, beta, delta) for local search
3️⃣	CNN + LSTM	Model	Learns spatial (CNN) and temporal (LSTM) patterns for accurate water quality forecasting
🧮 Dataset

Path:

C:\Users\NXTWAVE\Downloads\Smart Water Quality & Supply Prediction System\archive\water_potability.csv


Description:

Feature	Description
pH	Acidity or alkalinity of water
Hardness	Calcium & magnesium concentration
Solids	Dissolved solids in water
Chloramines	Disinfectant residuals
Sulfate	Sulfate concentration
Conductivity	Electrical conductivity of water
Organic_carbon	Organic compound concentration
Trihalomethanes	Chlorine by-products
Turbidity	Cloudiness due to suspended particles
Potability	Target label (1 = safe, 0 = unsafe)
🧰 Tech Stack
Layer	Tools
Modeling	TensorFlow, Keras
Optimization	Custom Hybrid AIS + GWO (from scratch)
Preprocessing	Pandas, NumPy, Scikit-learn
Visualization	Matplotlib, Seaborn
File Formats	.h5, .pkl, .yaml, .json, .csv
🧩 Training Script

File: ais_gwo_hybrid_aquasentinel_train.py

Steps performed:

Load dataset and scale features

Build CNN-LSTM model

Run AIS optimization (exploration)

Refine with GWO optimization (exploitation)

Train final hybrid model

Save all results in:

ais_gwo_hybrid_aquasentinel_model.h5
ais_gwo_hybrid_aquasentinel_scaler.pkl
ais_gwo_hybrid_aquasentinel_config.yaml
ais_gwo_hybrid_aquasentinel_prediction.json
visuals/

🔮 Prediction Script

File: ais_gwo_hybrid_aquasentinel_predict.py

Steps performed:

Load the trained hybrid model and scaler

Load dataset:

C:\Users\NXTWAVE\Downloads\Smart Water Quality & Supply Prediction System\archive\water_potability.csv


Predict potability and contamination probability

Generate:

ais_gwo_hybrid_aquasentinel_prediction.json → Performance summary

ais_gwo_hybrid_aquasentinel_result.csv → Detailed prediction results

📈 Output Files
File	Description
ais_gwo_hybrid_aquasentinel_model.h5	Trained CNN-LSTM model
ais_gwo_hybrid_aquasentinel_scaler.pkl	Scaler for input normalization
ais_gwo_hybrid_aquasentinel_config.yaml	Optimizer parameters (AIS + GWO)
ais_gwo_hybrid_aquasentinel_prediction.json	Model metrics (MSE, MAE, R²)
ais_gwo_hybrid_aquasentinel_result.csv	Predicted potability for each record
/visuals/ais_gwo_hybrid_aquasentinel_*.png	Accuracy graph, heatmap, WQI, comparison plots
🧪 Evaluation Metrics
Metric	Description
MSE (Mean Squared Error)	Measures average squared difference between predictions and actuals
MAE (Mean Absolute Error)	Measures mean absolute difference
R² Score	Indicates model accuracy (closer to 1 → better)
📊 Visualization Outputs

ais_gwo_hybrid_aquasentinel_accuracy_graph.png — Training vs Validation Accuracy

ais_gwo_hybrid_aquasentinel_heatmap.png — Feature correlation heatmap

ais_gwo_hybrid_aquasentinel_wqi_graph.png — Sample Water Quality Index trends

ais_gwo_hybrid_aquasentinel_comparison_graph.png — Actual vs Predicted potability

![Confusion Matrix Heatmap](ais_csa_aquasentinel_comparison_graph.png)

📦 Folder Structure
Smart Water Quality & Supply Prediction System/
│
├── archive/
│   └── water_potability.csv
│
├── ais_gwo_hybrid_aquasentinel_train.py
├── ais_gwo_hybrid_aquasentinel_predict.py
│
├── ais_gwo_hybrid_aquasentinel_model.h5
├── ais_gwo_hybrid_aquasentinel_scaler.pkl
├── ais_gwo_hybrid_aquasentinel_config.yaml
├── ais_gwo_hybrid_aquasentinel_prediction.json
├── ais_gwo_hybrid_aquasentinel_result.csv
│
└── visuals/
    ├── ais_gwo_hybrid_aquasentinel_accuracy_graph.png
    ├── ais_gwo_hybrid_aquasentinel_heatmap.png
    ├── ais_gwo_hybrid_aquasentinel_wqi_graph.png
    └── ais_gwo_hybrid_aquasentinel_comparison_graph.png

⚡ How to Run
🧩 Step 1 — Install dependencies
pip install tensorflow pandas numpy matplotlib seaborn scikit-learn pyyaml joblib

🧩 Step 2 — Train Model
python ais_gwo_hybrid_aquasentinel_train.py

🧩 Step 3 — Generate Predictions
python ais_gwo_hybrid_aquasentinel_predict.py

🔋 Future Enhancements

Integrate real-time IoT data streaming via MQTT

Add Reinforcement Learning (RL) for automated valve control

Build mobile dashboard for live quality monitoring

Combine rainfall + groundwater data for predictive supply modeling

🧾 Impact Summary

“From undetected contamination to predictive purification —
AquaSentinel ensures every drop is monitored, analyzed, and optimized. 💧”

 Author
 Sagnik Patra
