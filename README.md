# Water Quality Prediction and Analysis

A machine learning project that predicts whether a water sample is safe to drink (potable) from its measured chemical properties, and analyses which parameters matter most.

**Author:** Vimal D, B.Tech Artificial Intelligence & Data Science, Rajalakshmi Institute of Technology
**Program:** VOIS Major Project

## Problem Statement

Laboratory testing of water is slow, costly and not available everywhere. This project builds a classifier that predicts potability from nine water-quality parameters, so samples can be screened quickly.

## Dataset

`water_potability.csv` (Kaggle: Water Potability) with 9 features and a binary target:

| Feature | Description |
|---|---|
| ph | pH of the water |
| Hardness | Capacity of water to precipitate soap |
| Solids | Total dissolved solids |
| Chloramines | Amount of chloramines |
| Sulfate | Amount of sulfates |
| Conductivity | Electrical conductivity |
| Organic_carbon | Organic carbon content |
| Trihalomethanes | Amount of trihalomethanes |
| Turbidity | Measure of light-emitting property |
| **Potability** | **Target: 1 = safe to drink, 0 = not safe** |

## Approach

1. Load the data and inspect it (head, info, missing values)
2. Clean the data: fill missing values with the column median
3. Exploratory analysis: class distribution and correlation heatmap
4. Split the data 80/20 (stratified)
5. Train and compare Logistic Regression, Decision Tree and Random Forest
6. Evaluate with accuracy, precision, recall, F1-score and a confusion matrix
7. Analyse feature importance from the Random Forest

## Results

| Model | Accuracy |
|---|---|
| Logistic Regression | XX.XX% |
| Decision Tree | XX.XX% |
| Random Forest | XX.XX% |

## Technologies

Python 3, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, Jupyter Notebook / Google Colab

## How to Run

1. Clone the repository:
   ```bash
   git clone <your-repo-link>
   ```
2. Install the dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn jupyter
   ```
3. Keep `water_potability.csv` in the same folder as the notebook.
4. Open `Water_Quality_Prediction.ipynb` and run all cells (or upload both files to Google Colab).

## Project Structure

```
├── Water_Quality_Prediction.ipynb
├── water_potability.csv
└── README.md
```

## Future Scope

- Try XGBoost / LightGBM and hyper-parameter tuning
- Handle class imbalance with SMOTE or class weights
- Integrate IoT sensors for real-time monitoring
- Deploy as a web or mobile app
- Extend to predicting a Water Quality Index

## Acknowledgement

Completed as part of the VOIS Major Project (Introduction to Machine Learning).
