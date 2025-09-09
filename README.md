📊 Trader Behavior Insights – Bitcoin Sentiment Analysis
📌 Project Overview

This project explores the relationship between trader performance (from Hyperliquid historical trade data) and the Bitcoin Fear & Greed Index.
The objective is to uncover hidden patterns between market sentiment and PnL outcomes that can drive smarter trading strategies.

📂 Dataset Details
1. Historical Trader Data (Hyperliquid)

Columns include:

account – Trader account ID

symbol – Trading pair / asset

execution_price – Price of execution

size_usd – Trade size in USD

side – Buy/Sell direction

closed_pnl – Closed profit or loss

timestamp – Trade execution time (converted to daily date)

2. Fear & Greed Index Data

Columns include:

date – Daily date

Classification – Market sentiment category (Fear, Neutral, Greed, Extreme Greed)

🔄 Data Processing

Data Cleaning

Standardized column names

Converted timestamps to daily date

Handled missing/duplicate entries

Merging

Merged historical trader data with Fear & Greed index on daily date.

Aggregation

Built per-account and per-day summaries with:

total_trades

total_volume

avg_pnl

total_pnl

📊 Analysis & Visuals

Key analyses performed:

PnL distributions across sentiment regimes (boxplots, histograms)

Time-series of aggregated PnL vs sentiment

Clustering of trader behaviors (k-means)

Correlation analysis between sentiment and performance

One-page strategy playbook infographic

📁 Repository Structure
📦 trader-behavior-insights
 ┣ 📜 Trader_Behavior_Notebook.ipynb      # Full analysis notebook
 ┣ 📜 merged_trades_with_sentiment.csv    # Cleaned + merged dataset
 ┣ 📜 account_day_agg_with_sentiment.csv  # Per-account/day aggregation
 ┣ 📜 Trader_Sentiment_Report.pdf         # Final written report
 ┣ 📜 strategy_playbook.png               # Visual playbook infographic
 ┗ 📜 README.md                           # Project documentation

🚀 Insights & Strategy Rules

Fear: Contrarian traders tend to perform better.

Neutral: Flat outcomes → reduce exposure.

Greed: Momentum traders profit, but with higher risk.

Extreme Greed: High volatility → derisk, take profits.

🛠️ Tech Stack

Python: pandas, numpy, matplotlib, seaborn, scikit-learn

Report generation: reportlab (PDF), matplotlib (visuals)

Data sources: Hyperliquid (trader data), Alternative.me (Fear & Greed Index)

👤 Author

Anamika Verma

📧 your.anamikaav786@gmail.com

🔗 https://www.linkedin.com/in/anamika-verma-4700b1365

🔗 github.com/Anamika29-05
