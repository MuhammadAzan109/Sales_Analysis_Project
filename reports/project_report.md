# Project Report: Marketing Channels and Product Sales

## 1. Objective

Determine **which marketing technique has the greatest effect on the number of products sold**, then build a multiple linear regression model to quantify each channel's contribution and predict sales.

## 2. Data

| Item | Detail |
|---|---|
| File | `Advertising_Data.csv` |
| Rows × columns | 300 × 7 |
| Missing values | None (all 7 columns show 300 non-null values in `df.info()`) |
| Source | https://www.kaggle.com/datasets/singhnavjot2062001/product-advertising-data |

| Column | Type | Description |
|---|---|---|
| `TV` | float | Spend on TV advertising |
| `Billboards` | float | Spend on billboard advertising |
| `Google_Ads` | float | Spend on Google Ads |
| `Social_Media` | float | Spend on social media advertising |
| `Influencer_Marketing` | float | Spend on influencer marketing |
| `Affiliate_Marketing` | float | Spend on affiliate marketing |
| `Product_Sold` | int | Number of products sold (target) |

From the charts in the notebook, spend values in the plotted channels range from about 1 to 1,000, and `Product_Sold` ranges from 2,259 to 12,227 (mean ≈ 7,032). Spend units and currency are not stated in the notebook.

## 3. Method

1. **Per-channel exploration:** scatter plot of each channel against `Product_Sold` with an ordinary-least-squares trendline (Plotly Express).
2. **Correlation matrix:** Pearson correlation of all columns, shown as an annotated Seaborn heatmap.
3. **Multiple linear regression:**
   - Features `X`: the six spend columns; target `y`: `Product_Sold`
   - `train_test_split(test_size=0.3, random_state=0)` → 210 training rows, 90 test rows
   - `sklearn.linear_model.LinearRegression`
4. **Evaluation:** actual vs predicted scatter plots and R² on training and test data.

## 4. Results

### 4.1 Channel vs sales

![Scatter panel](../visuals/channel_vs_sales_scatter_panel.png)

Every channel shows a positive relationship with products sold, but the slope and tightness differ: Affiliate Marketing and Billboards show the clearest upward trends, Influencer Marketing the weakest. (The panel is a static re-plot made from the data embedded in the notebook's Plotly charts; Social Media was not plotted in the notebook.)

### 4.2 Correlation matrix

![Correlation heatmap](../visuals/correlation_heatmap.png)

| Channel | r with `Product_Sold` |
|---|---|
| Affiliate Marketing | 0.61 |
| Billboards | 0.48 |
| Social Media | 0.40 |
| TV | 0.37 |
| Google Ads | 0.20 |
| Influencer Marketing | 0.14 |

The channels are essentially uncorrelated with one another (all pairwise values between about −0.13 and 0.09), so each one carries independent information.

**Insight stated in the notebook:** Affiliate Marketing and Billboards are the two marketing techniques that increase sales the most.

### 4.3 Regression model

| Item | Value |
|---|---|
| Intercept | 0.689 |
| TV | 2.001 |
| Billboards | 2.998 |
| Google Ads | 1.499 |
| Social Media | 2.501 |
| Influencer Marketing | 1.199 |
| Affiliate Marketing | 3.998 |
| R² (train) | 0.99996 |
| R² (test) | 0.99996 |

Reading a coefficient: with all other spends unchanged, one extra unit of spend on that channel is associated with that many extra products sold. The ranking of coefficients (Affiliate > Billboards > Social Media > TV > Google Ads > Influencer) matches the correlation ranking, which backs up the notebook's insight.

| Training set | Test set |
|---|---|
| ![Train](../visuals/actual_vs_predicted_train.png) | ![Test](../visuals/actual_vs_predicted_test.png) |

The predicted values fall on a straight line against the actual values in both plots.

## 5. Notes and Limitations

These describe how the analysis was done, so readers can interpret the numbers correctly.

1. **Likely synthetic data.** R² ≈ 0.99996 on unseen data and coefficients that are almost exactly 2, 3, 1.5, 2.5, 1.2 and 4 point to data generated from a formula plus very little noise. Real marketing data has noise, overlapping channels and diminishing returns. The method is sound, but the exact results should not be generalised to real campaigns.
2. **Association, not causation.** Coefficients describe the relationship in this dataset only.
3. **One split, one metric.** Results rest on a single 70/30 split and R². RMSE/MAE, cross-validation and residual plots would give a fuller picture.
4. **Null check cell.** `df.isnull().count()` counts all rows (300 per column) rather than the null values; `isnull().sum()` is the usual form. The conclusion (no missing data) is still right, because `df.info()` shows 300 non-null values in every column.
5. **Social Media not plotted.** The per-channel scatter plots cover five of the six channels; Social Media appears only in the correlation matrix and the model.
6. **Influencer plot duplicated.** The first Influencer Marketing scatter plot has its axes swapped; the next cell plots it with spend on the x-axis like the others.
7. **Viewing.** The Plotly charts are interactive and do not display in GitHub's notebook preview; the notebook is also about 4.4 MB because of the embedded Plotly output.
8. **Environment.** `px.scatter(..., trendline='ols')` needs `statsmodels` installed alongside Plotly (included in `requirements.txt`).

## 6. Conclusions

- Affiliate Marketing and Billboards are the most effective channels in this dataset, followed by Social Media and TV; Google Ads and Influencer Marketing contribute least per unit of spend.
- A multiple linear regression on the six spend variables explains almost all of the variation in products sold, on both training and test data.
- In a real setting, the next step would be to validate the approach on noisy real-world data before using it for budget decisions.

## 7. Next Steps

- Report RMSE / MAE and cross-validated R².
- Plot residuals to check linearity and constant variance.
- Add a Social Media scatter plot and a pairplot of all channels.
- Compare Ridge, Lasso and tree-based models.
- Use the coefficients to simulate budget re-allocation (sales per unit of spend by channel).
