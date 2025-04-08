The `Automated-Debug` project uses Playwright for browser automation and TensorFlow for predicting bugs in real time.

### What Happens During a Test:
1. Playwright launches a browser and visits [Hacker News](https://news.ycombinator.com)
2. It uses JavaScript to:
   - Get the first headline
   - Capture its length
   - Detect missing or short headlines
3. Before testing, it calls a Python AI model to predict if bugs are likely
4. If the AI predicts a bug:
   - It continues with the test
   - If the headline fails validation, it takes a screenshot
5. If the AI predicts no issue, the test is skipped

---

Want to see what powers the prediction? Check out [[AI Predictions]]