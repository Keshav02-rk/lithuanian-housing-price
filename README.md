# Lithuanian Apartment Price Prediction

Predicting apartment listing prices in Lithuania from property features such as area, build year, floor and heating type.

## Data
7,599 listings, of which 6,634 remain after removing duplicates and invalid build years. The data was split 80% for training and 20% (1,327 listings) for testing.

## Method
1. Cleaned the data
2. Converted text features to 0/1 columns
3. Analysed correlations with price
4. Removed overlapping features
5. Compared Linear Regression and Random Forest
6. Checked for data leakage

## Results

| Model | Test R² | Average error (MAE) | Median error |
|---|---:|---:|---:|
| Random Forest | 0.71 | €43,680 | €24,621 |
| Linear Regression | 0.52 | €57,513 | €38,194 |

With grouped 5-fold validation, the Random Forest R² is about 0.67 on average.

## Limitations
- The model overfits (training R² 0.95, test R² 0.71).
- Feature screening used all the data, including test rows.
- Location is not used.
- Prices are listing prices, not final sale prices.

## Next steps
- Add location and evaluate it with a grouped split
- Select features using training data only
- Reduce overfitting

## Project structure
```
data/        raw and cleaned data
notebooks/   analysis notebooks
reports/     results and figures
```

## How to run
```
pip install -r requirements.txt
jupyter notebook notebooks/housing_analysis.ipynb
```

`notebooks/original_full_analysis.ipynb` contains my wider experiments, including a decision tree, MLP and CNN models.

## Author
Keshav Sarmoria, Informatics Systems student, Vytautas Magnus University
