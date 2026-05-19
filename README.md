# AI Financial Intelligence & Crisis Early Warning Platform

An AI-powered financial risk intelligence system that analyzes publicly traded companies using financial indicators, stock performance, and real-time market sentiment to generate explainable financial risk insights.

Developed for the Goldman Sachs Hackathon.

---

## Overview

The platform helps analyze companies such as Apple, Tesla, Microsoft, NVIDIA, and other publicly traded firms to identify potential financial risks and early warning signals.

It combines:

- Financial fundamentals
- Stock market behavior
- News sentiment analysis
- AI-based risk scoring
- Crisis early warning intelligence

The system generates an interpretable financial risk assessment instead of a black-box prediction.

---

## Problem Statement

Traditional financial analysis often requires manual interpretation of large amounts of market data, financial statements, and news.

This project aims to solve that challenge by building an AI-driven platform that:

- Detects financial risk indicators
- Monitors market sentiment
- Identifies early warning signals
- Provides explainable insights for decision-making

---

## Key Features

### Financial Risk Analysis
Evaluates company risk using:

- Debt-to-equity ratio
- Profit margins
- Revenue growth
- Return on equity
- P/E ratio
- Stock volatility

### AI-Based Risk Scoring
Generates an overall financial risk score between:

```text
0 - 100
```

Risk categories:

- Low Risk
- Moderate Risk
- High Risk

### Crisis Early Warning System
Detects possible financial instability signals such as:

- High market volatility
- Weak profitability
- Negative revenue trends
- Excessive debt burden
- Negative market sentiment

### Real-Time News Sentiment Analysis
Fetches recent company-related news and performs sentiment analysis using NLP.

Classifies news into:

- Positive
- Negative
- Neutral

### Interactive Financial Dashboard
Provides:

- Stock trend visualization
- Risk gauge meter
- Sentiment analysis chart
- Financial metrics dashboard
- AI-generated company insights

---

## Tech Stack

### Frontend/UI
- Gradio

### Data Source
- Yahoo Finance API (`yfinance`)
- Google News RSS Feed

### AI/NLP
- VADER Sentiment Analysis

### Data Processing
- Pandas
- NumPy

### Visualization
- Plotly

---

## Project Workflow

1. User enters a stock symbol

Example:

```text
AAPL
```

2. System fetches:

- Company financial data
- Historical stock data
- Latest market news

3. AI engine analyzes:

- Volatility
- Financial health
- Revenue trends
- Profitability
- Market sentiment

4. Platform generates:

- Financial Risk Score
- Risk Category
- Recommendation
- Crisis Indicators
- Visual Analytics Dashboard

---

## Example Companies

The platform supports real-world companies such as:

- Apple (`AAPL`)
- Tesla (`TSLA`)
- Microsoft (`MSFT`)
- NVIDIA (`NVDA`)
- Amazon (`AMZN`)
- Google (`GOOGL`)

---

## Sample Output

Example insights:

```text
Company: Tesla Inc.

Risk Level: Moderate Risk

Risk Score: 47/100

Recommendation: Monitor

Risk Factors:
- High volatility
- Overvaluation risk
- Negative market sentiment
```

---

## Future Enhancements

- LLM-based financial reasoning
- Multi-company comparison
- Portfolio risk analysis
- Bankruptcy probability prediction
- Insider trading analysis
- ESG risk monitoring
- Financial anomaly detection
- Real-time alerts

---

## Use Cases

- Financial risk monitoring
- Investment research
- Crisis detection
- Company health assessment
- Market intelligence
- Financial decision support

---

## Author
Velpuru Nihitha
Developed as part of the Goldman Sachs Hackathon.
