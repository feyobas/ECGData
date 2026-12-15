# Stress model: training and evaluation

| File | Step |
|---|---|
| `load.py` | Loads beat-to-beat intervals and stress labels from Stress-Predict (Empatica E4) and VitaStress (Corsano CardioWatch); excludes hyperventilation and physical-exercise segments |
| `feats.py` | Artifact rejection and HRV features for one window (same logic as the app's JavaScript) |
| `windows.py` | 60 s windows, 10 s step |
| `train.py` | Generic vs. personal-baseline features, logistic regression vs. gradient boosting, subject-wise cross-validation |
| `export.py` | Final models and metrics → `model.json` (coefficients used by the app) |

```bash
DATA_DIR=../data python load.py && python windows.py && python train.py && python export.py
```

Datasets: https://github.com/italha-d/Stress-Predict-Dataset · https://github.com/paulvincenz/VitaStress (see their licenses).
