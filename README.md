# SheFits: Women's Clothing Size Prediction

A machine-learning web app that recommends a women's clothing size (**S, M, L or XL**) from body measurements, to reduce size-mismatch returns in online clothing shopping.

## Features

- Predicts a size from height, weight, bust, waist and hip measurements
- Interactive **Streamlit** app (`app.py`)
- Full workflow in notebooks: data generation, preprocessing, EDA, model training and evaluation

## Tech stack

Python · Pandas · NumPy · Scikit-learn · Streamlit · Joblib · Matplotlib · Seaborn

## Dataset

A **synthetic dataset** of 100 samples (25 per size), created in `Data_generation.ipynb` and saved as `women_clothing_size_100.csv`.

| Feature | Unit |
|---|---|
| Height | cm |
| Weight | kg |
| Bust / Waist / Hip | cm |

Target: `Size` (S, M, L, XL)

## Model

| Step | Choice |
|---|---|
| Baseline | Logistic Regression |
| Final model | Random Forest Classifier (100 trees) |
| Preprocessing | `StandardScaler` for features, `LabelEncoder` for the target |

Both models reach 100% accuracy on the held-out test set, and cross-validation also gives 100%.

> **Limitations:** the data is synthetic with clearly separated size groups, so the perfect scores show that the pipeline works, **not** that the model would be this accurate on real customers. Real use would need real measurement data, an XS size class, and testing on overlapping body shapes.

## Project structure

```
├── app.py                          # Streamlit app
├── model/                          # trained model, scaler, label encoder (.pkl)
├── women_clothing_size_100.csv     # dataset
├── Data_generation.ipynb
├── preprocessing.ipynb
├── EDA for shefits.ipynb
├── Model_Training.ipynb
└── requirements.txt
```

## How to run

```bash
git clone https://github.com/hustleradi11/Clothing-Size-Prediction.git
cd Clothing-Size-Prediction
pip install -r requirements.txt
streamlit run app.py
```

`scikit-learn` is pinned to 1.7.2 because the saved models were trained with that version. To retrain, run `Model_Training.ipynb`; it re-creates the files in `model/`.
