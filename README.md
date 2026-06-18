# 🧴 Acne Severity Predictor

An ML + AI web app that predicts acne severity (**Mild / Moderate / Severe**) from a short
skin and lifestyle questionnaire, then generates a personalised skincare and diet plan using
Google Gemini.

Built with Python, scikit-learn, and Streamlit.

---

## What it does

- Trains a **Random Forest** model on a synthetic dataset modelled on real acne risk factors
  (stress, oiliness, diet, dairy/sugar, sleep, hormones, family history).
- Classifies acne severity and shows a **probability breakdown** for each class.
- Uses **Google Gemini** to explain the result in plain language and build a personalised
  morning/night skincare routine plus diet and lifestyle tips.
- Clean, multiple-choice interface with a soft clinical design.

---

## How to run

1. **Open the notebook** `Acne_Severity_Predictor_v3.ipynb` (in Jupyter or VS Code).
2. **Run all cells, top to bottom.**
   - The early cells create the dataset, train the model, and write `app.py`.
   - The last cell launches the app.
3. When prompted in the notebook, **enter your Gemini API key**
   (get one free at [aistudio.google.com](https://aistudio.google.com) → *Get API key*).
4. Open **http://localhost:8501** in your browser.

> The API key is entered at runtime via a hidden prompt — it is never stored in the code or the app.

---

## Requirements

```
streamlit
google-generativeai
scikit-learn
pandas
numpy
```

(The notebook installs these in its first cell.)

---

## Tech stack

Python · scikit-learn · pandas · NumPy · Streamlit · Google Gemini API

---

## Disclaimer

This is an **educational project**. The dataset is synthetic and the predictions are not
medical advice. For real skin concerns, consult a dermatologist.
