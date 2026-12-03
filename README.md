# SANJU AI Crypto Signal Dashboard

A mobile-friendly static dashboard for BTCUSDT, ETHUSDT and SOLUSDT using Binance public spot-market candles.

## Features
- 15m, 1h and 4h candle intervals
- EMA 9/21, RSI 14 and MACD-based rule score
- BUY / SELL / HOLD labels
- ATR-based illustrative stop/target levels
- Five-minute refresh while the page is open
- No API keys and no exchange order execution

## Deploy with GitHub Pages
1. Open **Settings → Pages** in this repository.
2. Under **Build and deployment**, choose **GitHub Actions** as the source.
3. The workflow deploys automatically after a push to `main`. You can also run it from **Actions** using **Deploy SANJU AI Crypto Signal Dashboard**.
4. After a successful run, open the Pages URL shown in the workflow deployment.

## Important limitations
This first version is a transparent rule-based indicator dashboard, not a trained AI/ML model. A rule score is not a probability of profit. It is educational information, not financial advice. No trades are made and no private exchange credentials are requested.

The dashboard is a static GitHub Pages website, not a continuously running server. Data refreshes every five minutes only while the page is open in a browser. Market data is requested from Binance public endpoints and availability may depend on network access and regional/API conditions.
