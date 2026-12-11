# Bramha Charts

Stock and crypto charts for Windows. Install it, open it, chart. No account, API key or setup.

**[Download the latest version](https://github.com/kalyandhara/bramha-charts/releases/latest)**

For 64-bit Windows 10 (version 1809 or later) and Windows 11. It doesn't need administrator rights.

## Before you use it

- Stock prices come from Yahoo Finance, crypto from Hyperliquid, and filings and option data from NSE and BSE.
  Your PC gets them directly, over your own internet connection.
- Prices can be late or wrong. Stocks refresh about every 30 seconds and are not live exchange prices.
- This is a research tool, not financial advice. Patterns and signals are often wrong.
- The app is not connected to TradingView, Yahoo, Hyperliquid, NSE or BSE.

## Windows shows a warning

The installer is not signed yet, so Windows may say the publisher is unknown. Download it only from this page. To
check your copy, compare its SHA-256 with the one in the release notes:

```powershell
Get-FileHash .\BramhaCharts-Setup-0.1.0.exe
```

## Your data

Drawings, settings and saved data stay on your PC. The app asks GitHub once a day whether there is a newer version.
It sends no name or ID, but GitHub sees your internet address, as with any website. You can turn this off under **About**.

Uninstall from Windows Settings > Apps. It asks whether to delete your drawings and settings too.

## Licences

Charts are drawn by [TradingView Lightweight Charts](https://www.tradingview.com/) (Apache-2.0). Notices for all
bundled software are in `Licences.txt` in the installed folder.
