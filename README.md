# Trader Performance vs Market Sentiment — Primetrade.ai Intern Assignment

## Overview
This project analyses how Bitcoin market sentiment (Fear/Greed Index) relates to trader behaviour and profitability on the Hyperliquid DEX, using 211,000+ trade records spanning May 2023 – May 2025.

---

## Setup & How to Run

### Requirements
```
pandas
numpy
matplotlib
seaborn
scikit-learn
scipy
```

Install all dependencies:
```bash
pip install pandas numpy matplotlib seaborn scikit-learn scipy
```

### Data Files
Place both CSV files in the same directory as the notebook (or update the paths at the top of `Part A`):
- `fear_greed_index.csv` — daily Bitcoin Fear/Greed Index
- `historical_data.csv`  — Hyperliquid historical trade records

### Run the Notebook
```bash
jupyter notebook trader_sentiment_analysis.ipynb
```
Run all cells top-to-bottom (`Kernel → Restart & Run All`).  
All 11 charts will be saved as PNG files in the same directory.

---

## Project Structure
```
├── trader_sentiment_analysis.ipynb   ← Main notebook (all analysis)
├── README.md                         ← This file
├── chart_01_performance_by_sentiment.png
├── chart_02_behaviour_by_sentiment.png
├── chart_03_segmentation.png
├── chart_04_insight1_pnl_distribution.png
├── chart_05_insight2_longratio_vs_fg.png
├── chart_06_insight3_leverage_heatmap.png
├── chart_07_insight4_volume_5class.png
├── chart_08_bonus_model.png
├── chart_09_elbow.png
├── chart_10_clusters_pca.png
└── chart_11_cluster_sentiment_heatmap.png
```

---

