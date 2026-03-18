# Trader Performance vs Market Sentiment — Primetrade.ai Round-0 Assignment

Analysis of how Bitcoin Fear/Greed sentiment relates to trader behavior and
performance on Hyperliquid. Uncovers actionable patterns for smarter trading strategies.

---

## Datasets

| Dataset | Rows | Source |
|---------|------|--------|
| Hyperliquid Historical Trades | 211,224 | Provided by Primetrade.ai |
| Bitcoin Fear/Greed Index | 2,644 | Provided by Primetrade.ai |

---

## Setup & How to Run

### Option A — Google Colab (recommended)
1. Open [Google Colab](https://colab.research.google.com) → New Notebook
2. Upload both CSV files using the first cell:
   ```python
   from google.colab import files
   uploaded = files.upload()  # select both CSVs
   ```
3. Paste each cell from `notebook.ipynb` in order
4. Run all cells top to bottom (`Runtime → Run all`)
5. Cell 10 auto-downloads all output charts as a ZIP

### Option B — Local Jupyter
```bash
# 1. Clone this repo
git clone https://github.com/YOUR_USERNAME/primetrade-assignment.git
cd primetrade-assignment

# 2. Install dependencies
pip install pandas numpy matplotlib seaborn scikit-learn jupyter

# 3. Place both CSV files in the repo root folder

# 4. Launch notebook
jupyter notebook notebook.ipynb
```

---

## Project Structure

```
primetrade-assignment/
│
├── notebook.ipynb                  ← Main analysis notebook (10 cells)
├── README.md                       ← This file
│
├── data/                           ← Place your CSV files here
│   ├── historical_data.csv
│   └── fear_greed_index.csv
│
└── charts/                         ← Output charts (auto-generated)
    ├── chart1_performance_sentiment.png
    ├── chart2_behavior_sentiment.png
    ├── chart3_segments.png
    ├── chart4_additional_insights.png
    ├── chart5_archetypes.png
    └── chart6_feature_importance.png
```

---

## Notebook Structure

| Cell | Part | What it does |
|------|------|--------------|
| 1 | Setup | Install dependencies, imports |
| 2 | Part A | Load datasets, document quality (rows, nulls, duplicates) |
| 3 | Part A | Clean, merge, engineer metrics (PnL, win rate, L/S ratio, leverage proxy) |
| 4 | Part B | Performance comparison: Fear vs Greed (PnL, win rate, distribution) |
| 5 | Part B | Behavior comparison: trade frequency, position size, long/short ratio |
| 6 | Part B | Segment analysis: leverage, frequency, consistency |
| 7 | Part B | Additional insights: top coins by volume, rolling PnL trend |
| 8 | Bonus | K-Means clustering → 4 behavioral archetypes |
| 9 | Bonus | Random Forest → predict next-day profitability |
| 10 | Output | Download all charts as ZIP |

---

## Key Findings

### Insight 1 — Fear days reduce returns AND increase unpredictability
Average daily PnL is lower on Fear days. More critically, PnL variance is *higher*
on Fear days — outcomes are more extreme in both directions, making sentiment a
**risk management signal**, not just a directional one.

### Insight 2 — Traders paradoxically oversize on Fear days
Despite lower win rates on Fear days, average position size is *higher*.
This behavioural pattern — consistent with loss-aversion and revenge trading —
means market risk and behavioural risk compound simultaneously on Fear days.

### Insight 3 — High-leverage traders have the widest sentiment-driven performance gap
Low-leverage traders show small, stable PnL regardless of sentiment.
High-leverage traders capture the most Greed-day upside but suffer the steepest
Fear-day losses. **Leverage is the most actionable lever for a sentiment-aware risk rule.**

---

## Strategy Recommendations

### Strategy 1 — Sentiment-Gated Leverage Cap
> *When the Fear/Greed index falls below 40, cap leverage at 5×.
> When above 60, allow leverage up to the trader's usual maximum.*

- **Target:** High-leverage traders (Aggressive Gambler archetype)
- **Rationale:** Caps the downside on Fear days without removing Greed-day upside.
  Directly counteracts the observed behaviour of oversizing during fearful markets.

### Strategy 2 — Frequency Scaling by Sentiment
> *On Greed days (index > 60), increase trade frequency by up to 30%.
> On Fear days (index < 40), reduce to minimum planned trades only.*

- **Target:** Frequent and Moderate traders
- **Rationale:** Win rates for active traders spike on Greed days.
  Consistent Winners already exhibit this pattern naturally — applying it
  systematically replicates their behaviour for other trader segments.

---

## Bonus Features
- **K-Means clustering (k=4)** identifies 4 behavioral archetypes:
  Disciplined Pro, Aggressive Gambler, Cautious Casual, Moderate Trader
- **Random Forest classifier** predicts next-day trader profitability using
  sentiment + behavioral features. Sentiment ranks as a top feature.

---

## Limitations
- No explicit leverage column in the dataset — proxy uses position size tercile
- Fear/Greed index is Bitcoin-specific; altcoin traders may face different dynamics
- Predictive model uses same-day features — real deployment needs lag handling
  to avoid look-ahead bias

---

## Dependencies

```
pandas
numpy
matplotlib
seaborn
scikit-learn
jupyter
```

Install all: `pip install pandas numpy matplotlib seaborn scikit-learn jupyter`

---

## Submission
**Role:** Data Science / Analytics Intern — Round-0  
**Company:** Primetrade.ai  
**Contact:** sonika@primetrade.ai
