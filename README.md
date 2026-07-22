# XAUT/USDT Perpetual — Live Trading Terminal

Papan pemuka HTML tunggal (single-file) yang memaparkan carta *real-time* untuk **XAUT/USDT Perpetual Contract** (Binance USDⓈ-M Futures), gaya seperti TradingView, terus dari pelayar — tiada backend/server diperlukan.

## Ciri-ciri
- **Carta candlestick masa nyata** (1m / 5m / 15m / 1H / 4H / 1D) melalui WebSocket Binance Futures.
- **EMA 9 / 21 / 50** untuk kenal pasti arah trend.
- **Isyarat Entry Buy/Sell** automatik (EMA crossover + penapis trend EMA50), lengkap dengan **Re-entry Buy/Sell** semasa *pullback*.
- **TP1 / TP2 / SL** dikira automatik berdasarkan ATR(14).
- **Support & Resistance** — dikesan daripada *swing high/low*, dikelompokkan ikut jarak harga, dan disusun ikut kekuatan (bilangan sentuhan/★).
- **Bank Order / Big Trader (Whale Wall)** — memaparkan dinding bida/tawaran terbesar dalam order book (>1.3 SD daripada purata) sebagai "WHALE".
- Papar harga langsung, perubahan 24 jam, tinggi/rendah 24 jam, dan kadar *funding*.

## Sumber Data
Semua data ditarik terus dari **Binance Futures API (awam, percuma, tanpa API key)**:
- REST: `GET /fapi/v1/klines`, `/fapi/v1/ticker/24hr`, `/fapi/v1/premiumIndex`
- WebSocket: `xautusdt@kline_<tf>`, `xautusdt@depth20@500ms`

## Cara Guna
1. Muat turun / clone repo ini.
2. Buka `index.html` terus dalam pelayar (Chrome/Edge/Firefox) — tiada instalasi diperlukan.
3. Atau *host* percuma dengan **GitHub Pages**:
   - Push fail ini ke repo GitHub anda.
   - Settings → Pages → Branch: `main` → Save.
   - Dashboard akan hidup di `https://<username>.github.io/<repo>/`.

## ⚠️ Penafian (Disclaimer)
Papan pemuka ini adalah **alat analisis teknikal automatik** untuk tujuan pembelajaran/pendidikan sahaja. Isyarat entry, TP, SL, dan paras support/resistance dijana oleh formula EMA/ATR/pivot yang mudah — **ia bukan nasihat kewangan, bukan jaminan keuntungan, dan tidak menggantikan pengurusan risiko / penyelidikan sendiri**. Trading kontrak *leverage* seperti perpetual futures berisiko tinggi dan boleh menyebabkan kerugian modal yang besar.

## Struktur Fail
```
.
├── index.html   # Seluruh dashboard (HTML + CSS + JS, guna Lightweight Charts CDN)
└── README.md
```

## Teknologi
- [TradingView Lightweight Charts](https://github.com/tradingview/lightweight-charts) (CDN, tiada build step)
- Vanilla JavaScript (tiada framework/npm diperlukan)
- Binance Public Futures API & WebSocket
