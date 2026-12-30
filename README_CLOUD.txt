BTC KALSHI SIGNAL BOT — MOBILE CLOUD PACKAGE (v3)

Splits the Prediction signal and Flip/Reversal Indicator onto two separate APIs
(defaults: Coinbase for Prediction, Kraken for Flip Indicator; configurable in sidebar).
Unlocks predictions when <= 12 minutes remain in the 15-minute cycle.

WHAT IS INCLUDED
- app.py: phone-friendly Streamlit dashboard with split API feeds & 12m-left unlock
- requirements.txt: Python packages
- .streamlit/config.toml: Streamlit server/theme settings
- Dockerfile: container build for cloud hosting
- README.txt: desktop setup and signal notes

DEPLOYMENT
1. Upload all files inside this folder (including .streamlit/) to your GitHub repo root.
2. Deploy on Streamlit Community Cloud (https://share.streamlit.io/) with main file path: app.py
   OR deploy as a Docker web service (uses the included Dockerfile and PORT env var).
