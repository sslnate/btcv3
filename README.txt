# BTC 15-Minute Kalshi Signal Bot (v3)

A read-only Streamlit dashboard that polls public market-data endpoints and produces rule-based signals for Kalshi's 15-minute BTC markets (`KXBTC15M`).

## What's New in v3

- **Two separate API feeds:**
  - **Prediction API** (default: **Coinbase `BTC-USD`**) powers the 15-minute UP / DOWN / NO CLEAR EDGE score and trend chart.
  - **Flip / Reversal Indicator API** (default: **Kraken `XBTUSD`**) runs independently to detect bullish/bearish flips.
  - You can swap either source independently from the **Independent API Routing** section in the sidebar.
- **Independent display panels:** The prediction signal and flip indicator now appear in their own clearly labeled sections so a reversal warning doesn't overwrite the primary prediction.
- **Prediction unlocks at 12 minutes left:** Waits through the first 3 minutes of the 15-minute cycle and unlocks predictions when **≤ 12 minutes remain**.

## Install and run (Windows)

1. Install Python 3.11+ from https://www.python.org/downloads/windows/ (enable **Add Python to PATH**).
2. Extract the folder to a normal directory, such as `C:\BTC-Kalshi-Bot`.
3. Install dependencies: `pip install -r requirements.txt`
4. Run: `streamlit run app.py`
5. Streamlit opens the dashboard in your browser at `http://localhost:8501`.

## Important limits

- Read-only signal dashboard. Does not place trades or require API keys.
- Signals are heuristic, not calibrated probabilities or financial advice.
- Always confirm the market's exact strike, settlement source, and close time on Kalshi.
