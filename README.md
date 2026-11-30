# Does 10-K Tone Predict Stock Volatility?

## Question

Does the tone of a company's annual report (10-K) help predict how volatile its stock will be over the next year, beyond what past volatility already tells us?

## Data

- **Companies:** 60 current S&P 500 members (the first 60 unique companies in Wikipedia's list).
- **Filings:** 664 10-Ks for report years 2012 to 2023, from SEC EDGAR.
- **Prices:** adjusted daily closes from Yahoo Finance (`yfinance`).
- **Word lists:** the Loughran-McDonald Master Dictionary.
- **Final dataset:** 660 filings with a year of prices on both sides of the filing date.

## Method

- **Volatility:** standard deviation of daily returns times the square root of 252.
- **Target:** volatility over the 12 months starting the day after the filing date.
- **Control:** volatility over the 12 months ending on the filing date.
- **Text features:** share of all words in the filing that are Negative, Uncertainty or Litigious. Hidden XBRL header data is removed before counting.
- **Baseline:** next year's volatility equals the control.
- **Models:** OLS on the control only, then OLS, Ridge and Lasso on the control plus the three text features.
- **Testing:** walk-forward over filing years 2019 to 2023. Each model trains only on filings whose 12-month target ended before the test year. Scaling and alpha tuning use training data only.

## Results

Out-of-sample RMSE (lower is better):

| Test year | Baseline | OLS, control only | OLS | Ridge | Lasso |
|---|---|---|---|---|---|
| 2019 | 0.1030 | 0.1002 | 0.1002 | 0.1002 | 0.1001 |
| 2020 | 0.2587 | 0.2507 | 0.2501 | 0.2499 | 0.2499 |
| 2021 | 0.2272 | 0.1805 | 0.1769 | 0.1757 | 0.1740 |
| 2022 | 0.1035 | 0.1035 | 0.1011 | 0.1019 | 0.1066 |
| 2023 | 0.1027 | 0.0582 | 0.0589 | 0.0594 | 0.0721 |
| **All (2019-2023)** | 0.1721 | 0.1533 | 0.1520 | **0.1518** | 0.1532 |
| **Excluding 2020** | 0.1434 | 0.1181 | 0.1163 | **0.1161** | 0.1184 |

- Ridge had about 12% lower error than the baseline over 2019 to 2023.
- Most of that gain came from prior volatility alone. Adding tone to it lowered error by only about 1%, which has not been tested for statistical significance.
- Lasso set all three text features to zero in the 2023 model.
- In-sample, adding tone raised R² from 0.254 to 0.270.
- Filings from 2020 have the market crash inside their target window, and filings from 2021 have it inside their control window, so errors in both years are large.

![Predicted vs actual volatility](notebooks/chart1_pred_vs_actual.png)

![Lasso coefficients](notebooks/chart2_lasso_coefs.png)

![RMSE by model](notebooks/chart3_rmse_by_model.png)

## Limits

- The companies are today's S&P 500 members, so survivors are over-represented.
- The sample is small and not random: 60 companies from the start of an alphabetical list.
- Some companies have fewer years of filings.
- 17 filings (AT&T and Avery Dennison) are under 20,000 words, probably because only the main document is scored and not separate exhibits.
- Word counting ignores context, such as negation.
- The in-sample t-statistics treat repeated filings from one company as independent.

## Run it

1. Clone the repo, then create an environment (Windows PowerShell):

   ```
   python -m venv .venv
   .venv\Scripts\activate
   pip install -r requirements.txt
   ```

2. Download the [Loughran-McDonald Master Dictionary](https://sraf.nd.edu/loughranmcdonald-master-dictionary/) CSV into `notebooks/` as `Loughran-McDonald_MasterDictionary_1993-2025.csv`.
3. The SEC requires a name and email with each request. Set yours, then restart your editor:

   ```
   setx SEC_USER_AGENT "Your Name you@example.com"
   ```

4. Open `notebooks/10k_volatility_analysis.ipynb` and run all cells. The download step takes about 20 minutes.

Results can shift slightly on a new run because the S&P 500 list and Yahoo's adjusted prices change over time.

## Structure

- `notebooks/10k_volatility_analysis.ipynb` - the full analysis and charts
- `notebooks/data/` - generated datasets (git-ignored)
- `src/` - starter script

## Citation

Loughran, T., and McDonald, B. (2011). When Is a Liability Not a Liability? Textual Analysis, Dictionaries, and 10-Ks. *Journal of Finance*, 66(1), 35-65.
