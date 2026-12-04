VIP Whale OTC — iPhone PWA starter

This is a prototype, not a live Quotex integration.

Files:
- index.html: user interface and local CSV analysis
- manifest.webmanifest: installable web-app metadata
- sw.js: basic offline cache

CSV format:
time,open,high,low,close
2026-01-01 10:00,1.1000,1.1005,1.0998,1.1002

iPhone installation:
1. Host this folder on an HTTPS static host.
2. Open its URL in Safari on iPhone.
3. Tap Share -> Add to Home Screen.

Important limitations:
- No API key, live OTC feed, Quotex login, or trade execution is included.
- CSV analysis is a preliminary JavaScript port and is not yet validated candle-for-candle against Pine Script v5.
- The 5-minute pivot calculation is an approximation when only 1-minute CSV is supplied.
- Validate with historical/demo data before considering any real trading.
- Do not embed API secrets in the iPhone app; use a secured backend if a provider is added.
