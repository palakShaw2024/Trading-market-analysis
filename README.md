## Trader Performance vs Market Sentiment Analysis
## Overview

This project analyzes how Bitcoin market sentiment (Fear/Greed Index) relates to trader behavior and performance on Hyperliquid.

The goal is to identify patterns in trader activity and uncover insights that could inform smarter trading strategies.

The analysis focuses on:

Trader profitability

Behavioral changes across sentiment conditions

Segmentation of traders based on activity and consistency

Actionable strategy recommendations

## Dataset Description
## Bitcoin Market Sentiment Dataset

Contains daily market sentiment classification:

Date

Classification (fear, greed, extreme fear, extreme greed, neutral)

##  Hyperliquid Trader Dataset

Contains historical trade execution data:

Account

Coin

Execution price

Trade size

Side (buy/sell)

Timestamp

Closed PnL

Transaction details

Trade identifiers

## Methodology Data Preparation

Converted timestamps to daily date level

Cleaned and standardized sentiment labels

Converted PnL and numeric fields

Checked missing values and duplicates

Aligned sentiment and trading data by date

Feature Engineering

Created key analytical metrics:

Daily PnL per trader

Trade count per day

Average trade size

Daily win rate

Trader activity frequency

Trader consistency (PnL stability)

Trader Segmentation

Traders were grouped into behavioral segments:

Frequent vs Infrequent traders

Consistent vs Volatile traders

Large vs Small traders

Analysis Performed

Performance comparison across sentiment regimes

Behavioral changes under Fear vs Greed markets

Segment-level performance analysis

Statistical summaries of trader performance

## Visualizations

The notebook includes:

Average Daily PnL by Market Sentiment

Trade Frequency by Market Sentiment

Win Rate Distribution Across Sentiment Categories

##  Key Insights

Frequent traders tend to maintain stronger PnL during fear markets.

Extreme greed periods show increased volatility in performance.

Smaller traders tend to increase trading frequency during neutral or uncertain sentiment phases.

Win rate improves slightly during extreme greed conditions.

## Strategy Recommendations

During fear markets:

Favor disciplined, frequent traders with stable performance.
Reduce aggressive leverage exposure.
During extreme greed:
Expect higher volatility.
Avoid overtrading without clear risk controls.


## Requirements

Python 3.10+
pandas
numpy
matplotlib
seaborn
jupyter notebook

## Install dependencies:

pip install pandas numpy matplotlib seaborn notebook

Run the Analysis
jupyter notebook


Open:analysis.ipynb
Run all cells sequentially.

## Repository Structure
project-folder/
│
├── analysis.ipynb
├── README.md
├── trades.csv
└── fear_greed.csv

 Submission

## Prepared for:

Topic: Trader Performance vs Market Sentiment


## Author

Palak Shaw
