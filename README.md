# 🫀 ECG HRV Analysis & Stress Prediction Platform

A modular biomedical signal processing platform for analyzing ECG signals, extracting HRV (Heart Rate Variability) features, and performing stress prediction using machine learning.

---

## 🚀 Features

### 🔬 Signal Processing

* Bandpass filtering (0.5–40 Hz)
* Baseline noise reduction
* Advanced R-peak detection (energy-based method)

### ❤️ HRV Analysis

* Time-domain:

  * SDNN
  * RMSSD
  * pNN50
* Frequency-domain:

  * LF/HF ratio
* Nonlinear:

  * Sample Entropy (SampEn)
  * Poincaré Plot (SD1/SD2 visualization)

### 📊 Interactive Dashboard

* ECG waveform with R-peak annotations
* Poincaré plot
* RR interval histogram
* Real-time HRV metrics display

### 🧠 Stress Prediction (ML)

* Feature-based stress classification
* Uses HRV-derived features:

  * SDNN, RMSSD, LF/HF, SampEn, HR stats
* Model:

  * Random Forest (subject-aware validation)
* Output:

  * Stress / Non-Stress prediction
  * Confidence score

---

## 🏗️ Project Structure

```
project/
│
├── app.py                # Main application entry
├── dashboard.py         # UI components (Dash)
├── signal_processing.py # ECG filtering & R-peak detection
├── hrv.py               # HRV feature extraction
├── interpretation.py    # Rule-based insights
│
├── ml/
│   ├── features.py      # Feature extraction for ML
│   ├── train.py         # Model training
│   ├── predict.py       # Inference
│
├── models/              # Saved ML models
├── data/                # Input ECG data
└── requirements.txt
```

---

## ⚙️ Installation

```bash
pip install -r requirements.txt
```
## Explainability
The stress prediction layer includes SHAP-based explainability.

For each analyzed ECG segment, the app:
- predicts stress / non-stress
- visualizes top feature contributions
- provides a short human-readable explanation of why the model reached that prediction
---

## ▶️ Run the App

```bash
python app.py
```

Then open:

```
http://127.0.0.1:8050
```

---

## 📂 Input Format

Upload a CSV file with ECG signal:

```csv
ecg
0.12
0.15
0.18
...
```

---

## 🧠 Machine Learning Pipeline

```
ECG → Preprocessing → R-peaks → RR intervals → HRV features → ML model → Stress prediction
```

### Model Details

* Algorithm: Random Forest
* Validation: GroupKFold (subject-wise split)
* Dataset: WESAD (Wearable Stress & Affect Detection)

---

## ⚠️ Disclaimer

This project is for research and educational purposes only.
It is **not a medical diagnostic tool**.

---

## 📸 Screenshots

(Add dashboard screenshots here)

---

## 🧪 Future Improvements

* Real-time wearable integration (Apple Health / Google Fit)
* Deep learning (CNN/LSTM on raw ECG)
* PDF report generation
* Cloud deployment (API + web app)
* Multi-modal signals (EDA, respiration)

---

## 👨‍💻 Author

Developed as a biomedical signal processing and machine learning project.

---
