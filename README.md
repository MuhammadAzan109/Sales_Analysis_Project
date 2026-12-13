# Marketing Channels & Product Sales: Analysis and Regression Model

An analysis of a company's advertising data that answers one question: **which marketing technique has the greatest effect on the number of products sold?** The project explores each channel's relationship with sales, ranks the channels with a correlation matrix, and then fits a **multiple linear regression** model to quantify each channel's impact and predict sales.

![Correlation matrix of marketing channels and product sold](visuals/correlation_heatmap.png)

## Project Overview

| | |
|---|---|
| **Business question** | Which marketing technique has a great effect on the product sold? |
| **Dataset** | `Advertising_Data.csv`: 300 rows, 7 columns, no missing values |
| **Features (spend)** | TV, Billboards, Google Ads, Social Media, Influencer Marketing, Affiliate Marketing |
| **Target** | `Product_Sold` (number of units sold) |
| **Methods** | Scatter plots with OLS trendlines, Pearson correlation, multiple linear regression (train/test split 70/30) |
| **Tools** | Python, pandas, Matplotlib, Seaborn, Plotly, scikit-learn |

## Key Findings

- **Affiliate Marketing and Billboards have the strongest relationship with sales.** Correlation with products sold: Affiliate Marketing **0.61**, Billboards **0.48**, Social Media 0.40, TV 0.37, Google Ads 0.20, Influencer Marketing 0.14.
- **The regression model agrees.** Estimated change in products sold per extra unit of spend (other channels held constant): Affiliate Marketing **≈ 4.0**, Billboards **≈ 3.0**, Social Media ≈ 2.5, TV ≈ 2.0, Google Ads ≈ 1.5, Influencer Marketing ≈ 1.2.
- **The model fits extremely well:** R² of **0.99996** on the training set and **0.99996** on the test set.
- **Channels are independent of each other** (correlations between channels are all close to 0), which makes the individual effects easy to read.

| Channel | Correlation with `Product_Sold` | Regression coefficient |
|---|---|---|
| Affiliate Marketing | 0.61 | 3.998 |
| Billboards | 0.48 | 2.998 |
| Social Media | 0.40 | 2.501 |
| TV | 0.37 | 2.001 |
| Google Ads | 0.20 | 1.499 |
| Influencer Marketing | 0.14 | 1.199 |

![Channel vs products sold](visuals/channel_vs_sales_scatter_panel.png)

> **Note on the near-perfect fit:** an R² this close to 1, with coefficients that are almost exactly round numbers (2, 3, 1.5, 2.5, 1.2, 4), strongly suggests the dataset is **synthetic or generated from a formula**. The workflow and methods are valid, but real-world marketing data is rarely this clean, so treat the numbers as a demonstration. See the [report](reports/project_report.md).

Details, tables and notes are in [`reports/project_report.md`](reports/project_report.md).

## Project Structure

```
sales-analysis-project/
├── README.md
├── requirements.txt
├── LICENSE
├── .gitignore
├── notebooks/
│   └── Sales_analysis_of_a_company_s_product.ipynb   # the full analysis (unchanged)
├── data/
│   ├── raw/                                          # put Advertising_Data.csv here
│   ├── processed/
│   └── README.md                                     # data dictionary and source
├── visuals/
│   ├── correlation_heatmap.png
│   ├── channel_vs_sales_scatter_panel.png
│   ├── actual_vs_predicted_train.png
│   └── actual_vs_predicted_test.png
└── reports/
    └── project_report.md                             # methodology, results, notes & limitations
```

## Getting Started

```bash
git clone https://github.com/<your-username>/sales-analysis-project.git
cd sales-analysis-project
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

1. Download the dataset (see [`data/README.md`](data/README.md)) and save it as `data/raw/Advertising_Data.csv`.
2. Open `notebooks/Sales_analysis_of_a_company_s_product.ipynb`. The path in the third code cell points to the original author's computer (`\Users\...\Advertising_Data.csv`), so **change that path** to `../data/raw/Advertising_Data.csv` before running.
3. Run all cells.

> **Viewing on GitHub:** the notebook's six scatter plots are interactive Plotly charts, which GitHub's notebook preview does not display. Run the notebook locally to see them; static versions are in [`visuals/`](visuals/).

## Analysis Steps

1. **Define the objective:** which marketing technique affects product sales the most?
2. **Inspect the data:** `head()`, `info()` (300 non-null rows in every column).
3. **Explore each channel:** scatter plot of spend vs products sold with an OLS trendline, one chart per channel.
4. **Rank the channels:** Pearson correlation matrix and heatmap.
5. **Build the model:** split the data 70/30 (`random_state=0`), fit `LinearRegression` on the six spend columns.
6. **Evaluate:** actual vs predicted plots and R² on both the training and test sets.

## Notes & Limitations

- The data looks synthetic (R² ≈ 1, near-round coefficients), so the results show the method rather than real-world marketing effectiveness.
- Correlation and regression coefficients show association, not proof of cause and effect.
- Only one train/test split and R² were used; no cross-validation or error metrics such as RMSE/MAE.
- Spend units/currency are not described in the notebook.

## Possible Next Steps

- Add RMSE / MAE and cross-validation
- Plot residuals to check model assumptions
- Add a scatter plot for Social Media (the only channel not plotted)
- Compare against other models (Ridge, Lasso, random forest)
- Build a budget-allocation what-if tool from the coefficients

## License

Released under the [MIT License](LICENSE).

## Author

**[Your Name]** · [LinkedIn](https://www.linkedin.com/in/your-profile) · [GitHub](https://github.com/your-username)
