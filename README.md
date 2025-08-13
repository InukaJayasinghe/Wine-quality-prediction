# 🍷 Wine Quality Prediction – Streamlit App

This project is a **Machine Learning-powered web application** built with **Streamlit** that predicts whether a wine is **Good** or **Bad** based on its physicochemical properties.  
The model is trained using the **Wine Quality Dataset (Red Wine)** from Kaggle.

---

## 📌 Features
- **Data Exploration**
  - View dataset overview, sample rows, and column details.
  - Filter data interactively by feature ranges.
- **Visualizations**
  - Histogram for selected feature.
  - Correlation heatmap.
  - Boxplot (Feature vs Quality).
- **Prediction**
  - Enter wine characteristics via number inputs.
  - Get prediction (**Good** / **Bad**) with confidence score.
- **Model Performance**
  - Classification report (Accuracy, Precision, Recall, F1-score).
  - Confusion matrix heatmap.

---

## 📊 Dataset
**Source**: Wine Quality Dataset (Red Wine) – [Kaggle Link](https://www.kaggle.com/datasets/uciml/red-wine-quality-cortez-et-al-2009)  
**Features**:

| Feature | Description |
|---------|-------------|
| fixed acidity | Fixed acids in wine (g/dm³) |
| volatile acidity | Acetic acid content (g/dm³) |
| citric acid | Citric acid content (g/dm³) |
| residual sugar | Residual sugar after fermentation (g/dm³) |
| chlorides | Salt content (g/dm³) |
| free sulfur dioxide | Free SO₂ level (mg/dm³) |
| total sulfur dioxide | Total SO₂ level (mg/dm³) |
| density | Wine density (g/cm³) |
| pH | Acidity level |
| sulphates | Potassium sulphate level (g/dm³) |
| alcohol | Alcohol content (% vol.) |
| quality | Quality score (0–10, target variable) |

---

## ⚙️ Installation

1. **Clone the repository**
```bash
git clone https://github.com/<your-username>/wine-quality-prediction.git
cd wine-quality-prediction
