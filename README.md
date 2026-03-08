# oil-well-region-analysis

# 🛢️ OilyGiant — Region Selection for Oil Well Development

## 📋 Project Description

This project was developed for the mining company **OilyGiant** with the goal of identifying the **best region for new oil well development** among three candidate regions.

The analysis combines predictive modeling with linear regression and financial risk assessment using the **Bootstrapping** technique, ensuring a statistically grounded decision for a **$100 million investment**.

---

## 📁 Data Structure

The geological exploration data is distributed across three files:

| File | Description |
|---|---|
| `geo_data_0.csv` | Region 0 data |
| `geo_data_1.csv` | Region 1 data |
| `geo_data_2.csv` | Region 2 data |

Each dataset contains **100,000 records** with the following columns:

- `id` — Unique well identifier
- `f0`, `f1`, `f2` — Geological features of the point
- `product` — Volume of reserves in the well (thousands of barrels)

---

## 🔧 Methodology

### 1. Data Preparation
- Loaded all three datasets
- Checked for missing values → **none found**
- Checked for duplicates → **none found**
- Full exploratory analysis: histograms, boxplots and correlation matrices

### 2. Predictive Modeling
- Exclusively used **Linear Regression** (as per project requirement)
- Data split: **75% training / 25% validation**
- Reusable function `train_and_evaluate_model()` applied to all 3 regions
- Metrics calculated: **RMSE** and **average predicted volume**

### 3. Business Analysis (Break-even)
- Total budget: **$100,000,000**
- Number of wells to develop: **200**
- Investment per well: **$500,000**
- Minimum volume per well to avoid losses: **111.11 thousand barrels**

### 4. Profit Calculation
- `calculate_profit()` selects the **top 200 wells** by predicted value
- Profit calculated using **actual reserve values** (not predicted)

### 5. Bootstrapping
- **1,000 samples** with resampling
- Metrics per region: average profit, 95% confidence interval and risk of loss
- Cutoff criterion: **risk of loss < 2.5%**

---

## 📊 Results

### Model Performance

| Region | Average Predicted Volume | RMSE |
|---|---|---|
| Region 0 | 92.59 thousand barrels | 37.58 |
| Region 1 | 68.73 thousand barrels | 0.89 |
| Region 2 | 94.97 thousand barrels | 40.03 |

> Region 1 stands out with an RMSE of just **0.89**, indicating far more precise predictions due to the near-perfect correlation between `f2` and `product` (0.999).

### Correlation Analysis
- **Region 0:** `f2` → moderate correlation with `product` (0.48)
- **Region 1:** `f2` → near-perfect correlation with `product` (0.999) ⭐
- **Region 2:** `f2` → moderate correlation with `product` (0.45)

### Estimated Profit — Top 200 Wells (Preliminary Analysis)

| Region | Estimated Profit |
|---|---|
| Region 0 | $33,208,260.43 |
| Region 1 | $24,150,866.97 |
| Region 2 | $27,103,499.64 |

### Bootstrapping Results (1,000 samples)

| Region | Average Profit | Risk of Loss | Approved (risk < 2.5%) |
|---|---|---|---|
| Region 0 | — | > 2.5% | ❌ |
| Region 1 | $4,560,451.06 | 1.50% | ✅ |
| Region 2 | — | > 2.5% | ❌ |

---

## ✅ Conclusion and Decision

### Recommended Region: **Region 1** 🏆

Although it does not show the highest profit in the preliminary analysis, **Region 1** is the only one that meets the risk threshold below 2.5%, with just **1.50% probability of loss**.

**Justification:**
- ✅ Only region with risk of loss within the acceptable limit (1.50%)
- ✅ Most accurate predictive model (RMSE = 0.89)
- ✅ High correlation between features and production volume
- ✅ Expected average profit of **$4,560,451.06** with proven statistical confidence

The Bootstrapping analysis is more robust than the preliminary analysis as it accounts for **data variability** and **quantifies risk probabilistically**, ensuring a safer decision for the $100 million investment.

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn (LinearRegression, train_test_split, mean_squared_error)
- Matplotlib
- Seaborn

---

## ▶️ How to Run

1. Clone the repository:
```bash
git clone https://github.com/your-username/oilygiant-well-selection.git

2. Install dependencies:
```bash
pip install pandas numpy scikit-learn matplotlib seaborn
```

3. Run the main notebook with all three datasets in the same folder.
