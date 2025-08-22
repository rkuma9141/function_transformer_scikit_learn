# FunctionTransformer – README (Hindi + English)

A concise, practical guide to `sklearn.preprocessing.FunctionTransformer` for custom transformations in Scikit-Learn pipelines.

---

## 🔎 What is FunctionTransformer?
**English:** `FunctionTransformer` lets you wrap *any* Python function so it can be used like a Scikit-Learn transformer (with `fit/transform`, works inside `Pipeline`/`ColumnTransformer`).

**Hindi:** `FunctionTransformer` kisi bhi Python function ko Scikit-Learn transformer ki tarah use karne deta hai, taaki aap usse `Pipeline`/`ColumnTransformer` ke andar laga saken.

---

## ✅ When should you use it? (Kab use karein?)
- Quick custom transforms (log, scaling, clipping, parsing, text cleanups)
- Column-wise feature engineering without writing a full class
- Reusable steps inside `Pipeline`/`ColumnTransformer`
- For invertible transforms via `inverse_func`

**Avoid** when:
- You need learned parameters from data (e.g., mean/variance). Use `StandardScaler`, `KBinsDiscretizer`, or write a custom `TransformerMixin` class.

---

## 📦 Install
```bash
pip install scikit-learn numpy pandas

