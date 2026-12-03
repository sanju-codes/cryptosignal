# SANJU AI Crypto Signal Dashboard

A static, mobile-friendly crypto dashboard for BTCUSDT, ETHUSDT and SOLUSDT.

## Live data
- Binance public WebSocket trade streams update displayed prices as ticks arrive (the UI display is throttled to about once per second).
- Candle history is loaded when the page opens, when timeframe changes, or when **Retrain / refresh** is pressed.
- Supported candle intervals: 15m, 1h and 4h.

## Experimental machine-learning models
The browser trains three small logistic-regression classifiers from up to 1,000 recent Binance candles for each pair:
- Trend classifier
- Momentum classifier
- Volatility classifier

The Trend and Momentum model outputs are combined into an experimental BUY / SELL / HOLD direction. The Volatility model estimates a high-volatility regime. Training happens in the visitor's browser; weights are held only in memory for that page session and are not uploaded or persisted. Changing timeframe or pressing Retrain rebuilds the models.

These are prototype ML models, not a proven trading system. Scores are not calibrated probabilities of profit and should not be used as financial guarantees. No exchange orders are placed, and no API keys are requested.

## Deploy with GitHub Pages
1. Open **Settings → Pages**.
2. Under **Build and deployment**, choose **GitHub Actions** as the source.
3. Pushes to `main` trigger deployment automatically. You can also run the workflow manually from **Actions**.
4. Open the Pages URL shown after a successful deployment.

## Technical notes
- GitHub Pages hosts a static website; it is not a continuously running trading server.
- Live prices stream while the page is open and the browser has an internet connection.
- Historical candles are fetched from Binance public REST endpoints. Public endpoint availability may vary by network or region.
- WebSocket prices update as trades arrive; the UI refreshes at most about once per second to avoid unnecessary rendering.
- This project is educational and not financial advice.
