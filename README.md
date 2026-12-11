# RazTrade — Releases

Installer downloads for **RazTrade**, a Windows multi-account MetaTrader 5 trading terminal (charting + orderflow, prop-firm risk guardian, automatic journal, news/alerts, replay, strategy bot). Application source is developed privately; this repo hosts the signed releases the app updates from.

## Download & install

1. Open the [latest release](https://github.com/razhil1/raztrade-releases/releases/latest) and download `RazTrade_<version>_x64-setup.exe`.
2. Run it. If Windows SmartScreen warns the app is unrecognized, click **More info → Run anyway** (builds are not Authenticode-signed yet).
3. Launch RazTrade — the trading engine starts automatically. No account yet? Charts run on a free fallback feed (labelled `BIQUOTE`) so you can look around immediately.

## Quick start

1. **Connect MT5 (DEMO first):** right dock → **Accounts** → add account with your exact MT5 server name, login, password, and the path to your MT5 terminal folder. Passwords are DPAPI-encrypted to your Windows user.
2. **Set your risk limits:** **Prop Guardian** workspace → pick a preset (FTMO/THE5ERS/FUNDEDNEXT/CUSTOM) or set daily/max drawdown limits yourself. Do this before any LIVE trading.
3. **Charts:** per-pane mode dropdown — Candles, Line, Heatmap, Footprint, OF + Candles. Heatmap/footprint volumes are tick counts (tick-rule aggressor split) from the live tape; the pane tooltip says so. Indicators/drawings on the left rail; drag SL/TP pills to modify trades.
4. **Journal:** Journal workspace → **Sync MT5 deals** — trades, equity curve, and P&L heatmap build automatically.
5. **Alerts:** Execution workspace → bottom **Alerts** tab — price-cross (BID/ASK) and indicator alerts with cooldowns. **Send test** verifies desktop/Telegram/Discord/webhook delivery (tokens in Settings).
6. **Replay:** Multi-Chart strip → set dates → **Start replay** (paper sandbox only, live execution disabled).

DEMO is cyan, LIVE is amber/red and always asks for confirmation. The red **Kill** button in the top bar cancels all pending orders, closes all positions, and locks the account.

## Staying updated

The app checks this repo on startup and via the **download icon next to the gear** (green dot = update available). Click it to read release notes and install — RazTrade restarts itself. Manual route: download the newest setup from the latest release and run it over your install.

## Troubleshooting

- **Reconnecting / no data:** wait a few seconds, else restart the app. Log: `%LOCALAPPDATA%\RazTrade\logs\engine.log`.
- **Charts empty:** fallback feed needs internet; with an account, verify the exact MT5 server name and terminal path.
- **Order rejected:** the toast and Execution Audit tab show the guardian/broker reason (margin, spread limit, AutoTrading off in MT5, …).
- **Uninstall:** Windows Settings → Apps. Data in `%LOCALAPPDATA%\RazTrade\` (journal database included) survives uninstall unless you delete it.

Everything runs locally on your PC. No cloud, no telemetry.
