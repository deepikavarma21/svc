# SVM Breast Cancer Streamlit App

This Streamlit application trains an **SVM (SVC)** classifier on the **Breast Cancer** dataset (either from the built-in sklearn dataset or from an uploaded CSV) and provides interactive EDA + model evaluation + single-sample prediction.

## Dataset expectations

- The dataset must include a **`diagnosis`** column.
- `diagnosis` can be either:
  - numeric: `0` (benign) / `1` (malignant), or
  - string: `B` (benign) / `M` (malignant).
- Optional columns like `id` or `Unnamed: 32` are ignored if present.

## Run locally

```bash
pip install -r requirements.txt
streamlit run app.py
```

## App features

- Dataset preview and missing values
- Class distribution chart
- Correlation heatmap
- Feature distribution for a selected feature
- Train SVM with adjustable `kernel`, `C`, `gamma`, `test_size`
- Accuracy, precision, recall, F1
- Confusion matrix and classification report
- ROC curve (AUC)
- “Predict New Patient” form with sliders and a gauge for cancer probability
