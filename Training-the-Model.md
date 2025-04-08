# 🧠 Training the Model

You can re-train or improve the AI bug predictor using the `train_bug_predictor.py` script.

### What You Need:
- `synthetic_bug_data.csv`: fake bug data with features and labels
- TensorFlow and Pandas installed
- A simple CPU is fine (no GPU needed)

### How to Train:

```bash
python train_bug_predictor.py
```

This script:
- Loads the CSV file
- Scales the features
- Trains a neural net for 50 epochs
- Saves:
  - `bug_predictor_model.keras`
  - `bug_scaler.save`

These are then used by the `predictor_bridge.py` script to make real-time predictions.

---

You can build your own dataset too — just use the same format!