# YES BANK Stock Closing Price Prediction

A machine learning regression project that explores historical YES BANK stock data and builds models to estimate closing prices from historical market information.

## Project files

| File | Description |
|---|---|
| `yes_bank_ML_code.ipynb` | Main exploratory data analysis and regression notebook |
| `YesBank_Stock_Price_Prediction_Presentation.pptx` | Project presentation |

## Objectives

- Explore historical stock price trends.
- Understand relationships among available market variables.
- Prepare features for a regression task.
- Train and compare regression models.
- Evaluate predictions using appropriate regression metrics.

## Tools and technologies

- Python and Jupyter Notebook
- pandas and NumPy
- Matplotlib and Seaborn
- scikit-learn
- Regression and exploratory data analysis

## Setup

Python 3.9 or later is recommended.

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate
python -m pip install --upgrade pip
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
jupyter notebook
```

Open `yes_bank_ML_code.ipynb` and run the notebook from top to bottom. Check its data-loading cells for the required dataset filename and path; the dataset may need to be obtained separately.

## Evaluation

Use regression metrics such as MAE, RMSE, and R² together with residual analysis. Compare model performance against a simple baseline and avoid relying on a single metric.

## Disclaimer

This is an educational machine learning project. It is not investment research, a trading system, or financial advice. Historical data and model estimates do not predict or guarantee future stock prices.

## Author

**Hiren Keraliya**  
[GitHub](https://github.com/keraliyahiren) · [LinkedIn](https://linkedin.com/in/keraliyahiren/)
