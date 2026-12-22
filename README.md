# Boston House Price Prediction

Predicting median house prices in Boston suburbs with linear regression, as an end-to-end
machine learning exercise: loading and exploring the data, splitting it into training and test
sets, fitting a model and evaluating it.

## What's inside

| File | Contents |
| --- | --- |
| `Code.ipynb` | The full workflow: exploration, preprocessing, training and evaluation |
| `Data.csv` | The Boston Housing dataset |

## Approach

1. **Explore** the dataset with pandas and matplotlib.
2. **Split** the data into training and test sets (`train_test_split`).
3. **Train** a `LinearRegression` model with scikit-learn.
4. **Evaluate** on both sets with R², mean squared error and mean absolute error.

## Tech stack

Python · Jupyter · pandas · NumPy · scikit-learn · matplotlib

## Run it

```bash
git clone https://github.com/PagarwaL003/Boston-house-predictor.git
cd Boston-house-predictor
pip install pandas numpy scikit-learn matplotlib jupyter
jupyter notebook Code.ipynb
```

> The Boston Housing dataset is a classic teaching dataset. It has known ethical issues in one of
> its features, which is why scikit-learn removed its built-in loader; it is used here for learning only.
