# 📥 Crypto Hourly Price Collector

<div align="center">

[![Node.js](https://img.shields.io/badge/Node.js-18+-339933?style=flat-square&logo=node.js&logoColor=white)](https://nodejs.org)
[![Express](https://img.shields.io/badge/Express-4.x-000000?style=flat-square&logo=express&logoColor=white)](https://expressjs.com)
[![Binance API](https://img.shields.io/badge/Binance-API-F0B90B?style=flat-square&logo=binance&logoColor=black)](https://binance-docs.github.io/apidocs)
[![ExcelJS](https://img.shields.io/badge/ExcelJS-XLSX%20Export-217346?style=flat-square)]()
[![node-cron](https://img.shields.io/badge/node--cron-Scheduler-blueviolet?style=flat-square)]()
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)](LICENSE)
[![Status](https://img.shields.io/badge/Status-Production%20Ready-brightgreen?style=flat-square)]()

**A Node.js REST API service that automatically collects hourly OHLCV cryptocurrency price data from Binance and exports it to structured Excel files — with configurable scheduling, REST endpoints, and persistent per-symbol XLSX output.**

</div>

---

## 🧭 Overview

The Crypto Hourly Price Collector runs as a persistent Express API service that fetches OHLCV candle data from Binance on a configurable cron schedule (default: every hour). Each symbol gets its own Excel workbook, with new rows appended on every collection cycle. Data is also accessible in real-time via REST endpoints, making this suitable both as a standalone data collection daemon and as a backend API for other applications.

---

## ✨ Features

- ⏰ **Automated Hourly Collection** — `node-cron` scheduler fetches OHLCV data on a configurable interval
- 📊 **Per-Symbol Excel Export** — Each trading pair gets a dedicated `.xlsx` file with formatted OHLCV rows
- 🔌 **REST API** — Query collected data and control the scheduler via HTTP endpoints
- 📝 **Structured Logging** — Winston-based logger with timestamped entries and log file persistence
- 💓 **Health Endpoint** — `/health` reports uptime, status, and environment
- 🔧 **Config-Driven** — All symbols, intervals, and API settings in `configs/config.js`
- 🔒 **Read-Only API Keys** — Designed for Binance read-only data keys — no trading permissions needed

---

## 🏗️ Architecture

```mermaid
graph TD
    subgraph Scheduler["Scheduled Collection"]
        CRON[node-cron\nHourly Trigger] -->|tick| PS[priceScheduler.js]
        PS --> AS[apiService.js\nBinance REST API]
        AS -->|OHLCV rows| DS[dataService.js\nData Processing]
        DS --> XL[excelService.js\nXLSX Writer]
        XL --> FILES[(data/\nBTCUSDT.xlsx\nETHUSDT.xlsx\n...)]
    end

    subgraph API["Express REST API"]
        APP[index.js\nExpress App] --> CR[cryptoRoutes.js\nGET /api/crypto/...]
        APP --> CRONR[cronRoutes.js\nGET POST /api/cron/...]
        CR --> CS[cronService.js]
        CRONR --> CS
    end

    subgraph Config["Configuration"]
        CFG[configs/config.js\nSymbols - Interval - Binance URL]
    end

    CFG --> PS
    CFG --> AS
    FILES -.->|Read| CR
```

---

## 🗂️ Folder Structure

```
crypto-hourly-price-collector/
├── index.js                        # Express app entry point — routes + health
├── configs/
│   └── config.js                   # All configuration (symbols, interval, API settings)
├── routes/
│   ├── cryptoRoutes.js             # GET routes for price data queries
│   └── cronRoutes.js               # GET/POST routes for scheduler control
├── schedulers/
│   └── priceScheduler.js           # node-cron scheduler (hourly trigger)
├── services/
│   ├── apiService.js               # Binance REST API client
│   ├── dataService.js              # OHLCV data processing + transformation
│   ├── cronService.js              # Scheduler management (start/stop/status)
│   └── excelService.js             # ExcelJS XLSX writer
├── utils/
│   ├── helpers.js                  # Utility functions
│   └── logger.js                   # Winston logger configuration
├── data/                           # Auto-created Excel output files
│   ├── BTCUSDT.xlsx
│   ├── ETHUSDT.xlsx
│   └── ...
├── logs/
│   └── app.log                     # Application log file
├── .env.example                    # Environment variable template
├── package.json
├── screenshots/                    # Project screenshots
└── README.md
```

---

## 🚀 Quick Start

### Prerequisites

- Node.js 18+
- Binance account with a **read-only data** API key

### Installation

```bash
git clone https://github.com/Quantech-innovation/crypto-hourly-price-collector.git
cd crypto-hourly-price-collector

npm install

cp .env.example .env
nano .env       # Add your Binance read-only API credentials
```

### Configure Symbols

Edit `configs/config.js` to set which pairs to collect:

```js
module.exports = {
  symbols: ['BTCUSDT', 'ETHUSDT', 'XRPUSDT'],
  interval: '1h',            // Binance kline interval
  cronSchedule: '0 * * * *', // Every hour at :00
  binanceBaseUrl: 'https://api.binance.com'
};
```

### Run

```bash
# Development (with auto-reload)
npm run dev

# Production
npm start

# Service starts at http://localhost:3000
```

---

## 📡 API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/` | API info and available endpoints |
| `GET` | `/health` | Health check — uptime, status, environment |
| `GET` | `/api/crypto/prices` | Latest collected prices for all symbols |
| `GET` | `/api/crypto/history/:symbol` | Historical OHLCV rows for a symbol |
| `GET` | `/api/cron/status` | Scheduler status (running / stopped) |
| `POST` | `/api/cron/start` | Start the collection scheduler |
| `POST` | `/api/cron/stop` | Stop the collection scheduler |
| `POST` | `/api/cron/trigger` | Manually trigger a collection cycle |

---

## 📊 Excel Output Format

Each `data/{SYMBOL}.xlsx` file contains:

| Column | Description |
|--------|-------------|
| `timestamp` | ISO datetime of candle open |
| `open` | Opening price |
| `high` | High price |
| `low` | Low price |
| `close` | Closing price |
| `volume` | Trading volume |
| `collected_at` | Timestamp when data was collected |

---

## 🔐 Security Notes

- Use **read-only data API keys** only — no trading or withdrawal permissions required
- Never commit `.env` to version control (gitignored by default)
- Restrict API key to specific IP addresses in your Binance API settings

---

## 📸 Screenshots

<div align="center">

| API Health Response | Excel Data Output | Scheduler Logs |
|:-:|:-:|:-:|
| ![Health](screenshots/health.png) | ![Excel](screenshots/excel_output.png) | ![Logs](screenshots/logs.png) |

*Screenshots coming soon.*

</div>

---

## 📄 License

MIT © 2024 [Quantech Innovation](https://github.com/Quantech-innovation)

---

<div align="center">
  <sub>Built with precision by <strong>Quantech Innovation</strong> — Trading Technology & AI Automation</sub>
</div>
