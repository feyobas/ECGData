# ECG / HRV Stress Analysis → PulseLens

From a Colab ECG analysis notebook to a working, privacy-first mobile app that estimates stress from smartwatch heart data.

| | |
|---|---|
| **App (Android APK)** | [Download latest PulseLens.apk](https://github.com/feyobas/PulseLens/releases/latest/download/PulseLens.apk) |
| **Web version** | [feyobas.github.io/PulseLens](https://feyobas.github.io/PulseLens/) |
| **App source code** | [github.com/feyobas/PulseLens](https://github.com/feyobas/PulseLens) |
| **This repository** | Original analysis pipeline, stress-model training code, results |

> Not a medical device. Research and educational project.

<p>
<img src="docs/screenshots/result.jpg" width="200" alt="Result screen">
<img src="docs/screenshots/indicators.jpg" width="200" alt="Indicators">
<img src="docs/screenshots/expert-hrv.jpg" width="200" alt="HRV metrics">
<img src="docs/screenshots/apple-health.jpg" width="200" alt="Apple Health summary">
</p>

---

## 0. Background: graduation project

This work began as my B.Sc. graduation project, **"EKG Verileri ile Stres Analizi"** (Stress Analysis with ECG Data), Department of Electrical & Electronics Engineering, Faculty of Technology, Sakarya University of Applied Sciences, June 2025. Supervisor: Asst. Prof. Muhammed Ali Pala.

The thesis covered HRV theory, a literature review, the Python analysis pipeline below, and a real-time hardware design: ECG electrodes (RA/LA/LL) → TI **ADS1292** analog front end (24-bit ADC) → **ESP32** over SPI → serial/USB → Python + Dash dashboard computing HRV and a stress score live. Its future-work section proposed a mobile app with colour-coded results, history comparison and wireless wearables. PulseLens is that app.

## 1. Where it started: `ecghrv` (Colab)

A Python pipeline on PTB-XL ECG records:

- Band-pass filtering (0.5–40 Hz, Butterworth) and R-peak detection (biosppy)
- HRV features: SDNN, RMSSD, pNN50, LF/HF (Welch on 4 Hz resampled RR), sample entropy, Poincaré SD1/SD2
- A rule-based 0–100 stress score from SDNN / RMSSD / pNN50 / LF/HF / total-power thresholds
- CatBoost + SHAP + t-SNE, SQLite storage, a Dash dashboard and a PDF report

**Bug found and fixed:** the notebook assumed 400 Hz for every record, but PTB-XL `*_lr` files are 100 Hz, so every RR interval and HRV value was off by 4×. The script now reads each record's own sampling rate (`rec.fs`).

## 2. Testing the idea on real wearable data

The original score was never validated, so I tested it on real wrist-wearable stress data:

- **Stress-Predict** (Empatica E4, 34 people, Stroop test and interview; hyperventilation excluded) and **VitaStress** (Corsano CardioWatch, 21 people, cognitive task and public speaking)
- 102,194 heartbeats, 58 hours, **8,395 one-minute windows**
- Evaluation: **subject-wise cross-validation** (the model never sees the person it is tested on), plus cross-dataset tests

![Model comparison](results/auc_comparison.png)

| Model | AUC | Notes |
|---|---|---|
| Original rule score | 0.498 | Chance level on real wearable data |
| Generic model (HR vs. population) | 0.612 | |
| 13 HRV features, personal baseline | 0.756 | |
| **PulseLens model (HR vs. personal baseline)** | **0.766** | Within-person AUC 0.814; sensitivity 67%, specificity 75% |

**Finding:** on wrist data, HRV features added no information beyond the change in resting heart rate relative to the person's own baseline. Personal calibration mattered more than feature count, so the deployed model is deliberately simple and explainable (logistic regression).

Code: [`ml/`](ml/) · exported model: [`results/model.json`](results/model.json)

## 3. The app: PulseLens

A cross-platform app (Capacitor: Android, iOS, web) that runs the whole pipeline **on the device**:

- **Signal processing in JavaScript:** zero-phase Butterworth filtering, Pan-Tompkins R-peak detection, artifact/ectopic-beat rejection, time/frequency/non-linear HRV. Verified against a Python reference (identical window features, SDNN/RMSSD within 0.1 ms on synthetic ECG with known beats)
- **Smartwatch integration**
  - Apple Watch: native Swift plugin reading 30 s ECG voltages and heart-rate history from HealthKit
  - Galaxy Watch: Wear OS companion app (Samsung Health Sensor SDK, 500 Hz ECG) sending recordings to the phone over the Wear OS Data Layer
  - File import: WFDB (format 16/212/80), CSV, RR/IBI exports (Polar, Empatica, Kubios…), Apple Health `export.xml` (streamed, large files)
- **Personalisation:** age- and sex-referenced HRV norms (Voss et al. 2015, PLOS ONE), then comparison with the user's own history after 5 measurements
- **Plain-language results** for non-experts (one-sentence summary, three indicators, actionable tips, breathing exercise); the scientific metrics stay in an expert view
- **Privacy (KVKK / Turkish data-protection law):** information notice and explicit consent for health data; data stored only on the device, encrypted (Android Keystore AES-256-GCM, iOS Data Protection), excluded from backups; export and delete-all built in; no third-party requests
- **Engineering:** GitHub Actions builds the Android APK and iOS (simulator) on every push, runs an Android emulator end-to-end test that drives the WebView over DevTools and verifies the encrypted storage on disk, publishes signed releases and deploys the web version to GitHub Pages

## Repository layout

```
ecghrv               original Colab pipeline (sampling-rate bug fixed)
ml/                  stress-model training and evaluation (Python, scikit-learn)
results/             exported model and comparison chart
docs/screenshots/    app screenshots
```

## Reproduce the model

```bash
git clone --depth 1 https://github.com/italha-d/Stress-Predict-Dataset data/Stress-Predict-Dataset
git clone --depth 1 https://github.com/paulvincenz/VitaStress data/VitaStress
pip install pandas numpy scikit-learn openpyxl
cd ml && DATA_DIR=../data python load.py && python windows.py && python train.py && python export.py
```

## Limitations

- Stress labels come from short laboratory tasks; everyday stress, caffeine, illness or poor sleep also raise heart rate, so real-world accuracy is likely lower.
- Watch ECGs are 30 s long while the age norms come from 5-minute recordings; single readings are noisy.
- The native watch code compiles in CI but has not yet been tested on a physical Apple Watch or Galaxy Watch.

---

### Türkçe özet

Proje, Sakarya Uygulamalı Bilimler Üniversitesi Elektrik-Elektronik Mühendisliği bitirme çalışmam "EKG Verileri ile Stres Analizi" (Haziran 2025, danışman Dr. Öğr. Üyesi Muhammed Ali Pala) olarak başladı. Tezin gelecek çalışmalar bölümünde önerilen mobil uygulama, PulseLens olarak hayata geçti.

PTB-XL üzerinde çalışan bir Colab EKG/HRV analizinden başlayıp, akıllı saat verisinden stres tahmini yapan, verileri cihazda şifreli tutan bir mobil uygulamaya (PulseLens) dönüşen proje. Orijinal kural tabanlı skor, 55 kişinin gerçek bilek verisinde şans düzeyinde kaldı (AUC 0,50). Kişisel nabız tabanına dayalı model AUC 0,77'ye ulaştı. Uygulama Android, iOS ve web'de çalışıyor; Apple Watch ve Galaxy Watch EKG'sini okuyor; KVKK'ya uygun açık rıza ve şifreli saklama içeriyor.
