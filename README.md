# TH LIVE SCANNER — GitHub Pages Edition

This is a browser-based conversion of the supplied TH Live Scanner Trader Edition v6 project.

## Deploy on GitHub Pages

1. Sign in to GitHub and create a **public** repository, for example `th-live-scanner`.
2. Extract this ZIP on your laptop.
3. Upload `index.html` and `README.md` to the repository's root (not inside another folder).
4. Open **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Select branch **main** and folder **/(root)**, then press **Save**.
7. Wait for GitHub Pages to publish. Your address will look like:
   `https://YOUR-GITHUB-USERNAME.github.io/th-live-scanner/`

## Run locally

Open `index.html` in a modern browser while connected to the internet.

## Important technical notes

- Uses Binance public Spot market-data endpoints; no API key or account login is required.
- The browser fetches the top 200 eligible USDT Spot pairs and requests 1H, 30M and 15M candles.
- Press **START SCANNER** for automatic 60-second rescans. **SCAN NOW** performs a one-off scan.
- GitHub Pages is static hosting; it cannot run the original Python/Streamlit server.
- Binance API access may fail on some networks/regions due to connectivity, browser CORS, or API restrictions. This build reports the error rather than fabricating market data.
- The Order Block tab uses a transparent simplified browser-side approximation based on closed 1H candles. Verify zones independently.
- Scanner output is informational only, not financial advice or a guaranteed trading signal.
