# Marketing ROI & Budget Reallocation

End-to-end marketing analytics project: ETL, KPI framework, multi-touch attribution, regression-based budget simulation, segment analysis, and an interactive Tableau dashboard.

![Dashboard preview](images/dashboard.png)

**Live dashboard:** [View on Tableau Public](https://public.tableau.com/app/profile/sheetal.sharma2580/viz/marketing_roi_dashboard/MarketingROIDashboard)

## Business problem

An e-commerce company spends on 5 marketing channels (email, organic, paid social, referral, search). Which channels actually generate revenue efficiently, and how should the budget be reallocated?

## Dataset

Course-provided dataset (BITS School of Management × Masai School, Business Analytics program), covering July 2025 to January 2026:
users (2,600), campaigns (40), daily ad spend (8,461 rows), sessions (~660k), orders (16,225 raw; 16,193 after removing 32 duplicate records), order items (40,456), products (240).

## Approach

1. **ETL (Python, Pandas):** joined 6 relational tables into analysis-ready fact tables (channel-daily, campaign-daily); handled missing values, duplicates, and inconsistent channel naming.
2. **KPI framework:** North Star metric = Incremental Revenue per ₹ Spent, with ROAS, CAC, CVR, CTR, CPC, and AOV as supporting KPIs.
3. **Attribution:** compared last-touch, first-touch, and linear multi-touch models.
4. **Regression:** linear regression estimating each channel's revenue impact coefficient; used for a budget reallocation simulation.
5. **Segmentation:** channel, device, city tier, new vs. returning users, product category.
6. **Dashboard:** interactive Tableau dashboard (`dashboard/marketing_roi_dashboard.twbx`).

## Key findings

| Channel     | Spend share | Revenue share | ROAS  |
| ----------- | ----------- | ------------- | ----- |
| Organic     | 1.3%        | 11.8%         | 12.99 |
| Email       | 5.1%        | 18.3%         | 5.05  |
| Search      | 46.2%       | 43.4%         | 1.33  |
| Referral    | 9.0%        | 8.3%          | 1.31  |
| Paid social | 38.4%       | 18.2%         | 0.67  |

- Organic and email are the most efficient channels.
- Paid social takes 38% of spend but returns 18% of revenue (ROAS 0.67), the weakest channel.
- Recommendation: shift budget away from paid social toward higher-ROAS channels.

## Limitations

- Linear regression shows association, not causation. Channel spends may be correlated with each other (multicollinearity), which makes individual coefficients unstable. For example, the email coefficient is negative even though email's ROAS is high.
- The simulation scales each channel's spend linearly. In practice, returns diminish, and organic traffic can't be bought at will, so the simulated revenue figures are directional, not forecasts.
- The analysis has no statistical significance testing and no control for seasonality.

## Tech stack

Python (Pandas, NumPy, scikit-learn, Matplotlib, Seaborn), Tableau

## Repository structure

```
├── README.md
├── requirements.txt
├── Sheetal_Capstone_MarketingROI/
│   ├── analysis/analysis.ipynb   # full analysis notebook
│   ├── data/                     # source CSVs (course-provided) and processed fact tables
│   └── dashboard/                # Tableau workbook
└── images/                       # dashboard screenshots
```

## How to run

1. Download `sessions.csv` from [Google Drive](https://drive.google.com/file/d/1Icbw9hv_10_js57YEoxm4lIpmRzsAGwo/view?usp=sharing) (too large for GitHub) and place it in `Sheetal_Capstone_MarketingROI/data/`.
2. Run:

```bash
pip install -r requirements.txt
jupyter notebook Sheetal_Capstone_MarketingROI/analysis/analysis.ipynb
```
## Author

Sheetal Sharma | [LinkedIn](https://www.linkedin.com/in/sheetalsharma232/)
