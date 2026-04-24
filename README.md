# 🧪 ShopSmart Nigeria — A/B Testing Analysis

## 📌 Project Overview
A complete A/B testing project for ShopSmart Nigeria, a fictional Nigerian e-commerce company. Tests whether a simplified checkout page design increases conversion rates using proper statistical hypothesis testing methodology.

## 🛠️ Tools & Technologies
- **Python** — Pandas, NumPy, Matplotlib, Seaborn, SciPy, Statsmodels
- **Statistical Tests** — Chi-square, Independent T-test, Cohen's h, Confidence Intervals
- **Power BI** — Interactive A/B test results dashboard
- **Git & GitHub** — Version control

## 🧬 Experiment Design
- **Hypothesis:** Simplified checkout increases conversion rate
- **Control (A):** Original checkout page — 1,000 users
- **Treatment (B):** New simplified checkout page — 1,000 users
- **Duration:** 90 days (January — March 2024)
- **Primary Metric:** Conversion rate
- **Secondary Metric:** Average order value

## 📊 Results
| Metric | Control (A) | Treatment (B) | Lift |
|--------|-------------|---------------|------|
| Conversion Rate | 10.9% | 15.5% | +42.2% |
| Avg Order Value | NGN 18,500 | NGN 21,200 | +14.6% |
| Statistical Significance | — | — | p < 0.05 ✅ |

## 🔍 Key Findings
- Treatment B shows statistically significant improvement (p < 0.05)
- 42.2% relative lift in conversion rate
- Mobile segment shows the biggest improvement
- Returning customers respond better to the new design
- Direct traffic converts best in both groups
- Projected annual revenue run-rate: ~NGN 21M (based on test data)

## 📁 Files
| File | Description |
|------|-------------|
| ab_testing_analysis.ipynb | Complete analysis notebook |
| shopsmart_ab_test.csv | Raw A/B test dataset (2,000 users) |
| shopsmart_ab_clean.csv | Cleaned dataset |
| segment_analysis.csv | Segment breakdown summary |
| ShopSmart_AB_Dashboard.pbix | Power BI dashboard |
| chart1_ab_test_results.png | Python visualisations |

## 💡 Business Recommendations
1. Deploy Treatment B — statistically significant improvement confirmed
2. Prioritise mobile checkout UX — largest improvement in mobile segment
3. Target returning customers with personalised checkout flow
4. Monitor conversion rate for 30 days post-launch
5. Run follow-up test on payment page to compound gains

## 🚀 How to Run
1. Clone the repository
2. Open ab_testing_analysis.ipynb in Jupyter Notebook
3. Run all cells sequentially
4. Open ShopSmart_AB_Dashboard.pbix in Power BI Desktop
