# 🤖 AI Predictions

This project uses a trained TensorFlow model to estimate the likelihood of a bug **before running the test**.

### What Inputs the AI Uses:
- Headline length (number of characters)
- Load time (in ms)
- Number of missing elements (like HTML selectors not found)

These values are scaled, fed into a neural network, and the output is a number between 0 (no bug) and 1 (very likely bug).

### How it Works:
- `predictor_bridge.py` is called from your Playwright test
- It loads the model + scaler and returns the prediction
- Playwright uses the prediction to decide if it should:
  - Run the test
  - Skip it to save time

---

You can customize the threshold in `bugChecker.spec.js`:

```js
if (likelihood < 0.3) {
  console.log('✅ AI predicts no bug — skipping test.');
  return;
}
```