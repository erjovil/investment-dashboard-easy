# 💰 Investment Dashboard Easy

[![Node.js](https://img.shields.io/badge/Node.js-18%2B-339933?logo=node.js&logoColor=white)](https://nodejs.org)
[![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=white)](https://reactjs.org)
[![Express](https://img.shields.io/badge/Express-4.x-000000?logo=express&logoColor=white)](https://expressjs.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A self-contained investment analysis platform with real-time stock data, AI-powered PDF market outlook analysis, portfolio management, and quality scoring — all running locally on your machine.

> **⚠️ IMPORTANT DISCLAIMER:** This tool is for **informational and educational purposes only**. It is **not financial advice**, investment recommendations, or a substitute for professional financial planning. AI-generated analysis can contain errors. Always verify information independently and consult a qualified financial advisor before making investment decisions. See [Disclaimer](#disclaimer) for full details.

---

## Table of Contents

- [Quick Start](#quick-start)
- [API Keys](#api-keys)
- [Features](#features)
- [Architecture](#architecture)
- [Manual Setup](#manual-setup)
- [Environment Variables](#environment-variables)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)
- [Disclaimer](#disclaimer)
- [License](#license)

---

## Quick Start

### Prerequisites

- **Node.js 18+** — [Download here](https://nodejs.org)

### Launch

| Platform | How |
|----------|-----|
| **Mac** | Double-click `start.command` in Finder |
| **Windows** | Double-click `start.bat` |
| **Terminal** | `bash start.sh` |

The launcher handles everything automatically: installs dependencies, creates your config file, starts both servers, and opens the app in your browser. On first launch, you'll be prompted to enter your API keys through the in-app settings modal.

---

## API Keys

The app uses three external APIs. You can configure all of them through the **API Settings** button in the app header — no need to manually edit files.

### 1. Financial Modeling Prep (FMP) — Required

**What it does:** Provides all real-time and historical stock market data — company profiles, live quotes, income statements, balance sheets, cash flow statements, and quarterly financials. This powers the Stock Analyzer, portfolio analysis, quality scores (Piotroski F-Score, Altman Z-Score, Beneish M-Score), and financial charting.

**Cost:** Free tier available (250 API requests/day), which is plenty for personal use. Paid plans available for heavier usage.

**Get your key:**
1. Go to [financialmodelingprep.com/developer/docs](https://financialmodelingprep.com/developer/docs/)
2. Create a free account
3. Copy your API key from the dashboard

> *This project is not affiliated with Financial Modeling Prep. FMP is a third-party service with its own [terms of service](https://site.financialmodelingprep.com/terms-of-service).*

### 2. Anthropic Claude API — Required for AI Features

**What it does:** Powers the AI-driven analysis features — specifically the PDF Market Outlook analyzer. When you upload a market outlook PDF (e.g., JPMorgan LTCMA, Goldman Sachs Year Ahead), the app sends it to Claude which extracts key themes, sector views, return assumptions, and generates portfolio-specific recommendations with page citations. Also used for the AI sector lookup and financial statement parsing features.

**Cost:** Pay-per-use. A typical PDF analysis costs roughly $0.03–$0.08 depending on PDF length. The app uses Claude Sonnet for cost efficiency. You only pay when you use AI features — stock data and portfolio uploads don't touch this API.

**Get your key:**
1. Go to [console.anthropic.com](https://console.anthropic.com/)
2. Create an account and add billing
3. Go to API Keys → Create Key
4. Copy the key (starts with `sk-ant-`)

> *This project is not affiliated with Anthropic. Claude is a third-party AI service with its own [terms of service](https://www.anthropic.com/policies/terms-of-service) and [usage policy](https://www.anthropic.com/policies/usage-policy).*

### 3. Upstash Redis — Optional (Saves Money)

**What it does:** Provides persistent caching for PDF analysis results. When you upload and analyze a market outlook PDF, the result is cached using a hash of the PDF content. If you upload the same PDF again, the cached result is returned instantly instead of making another Anthropic API call. This saves both time and money.

**Cost:** Free tier available (10,000 commands/day, 256MB storage), which is more than sufficient. The app works perfectly without it — you just won't get caching, so re-analyzing the same PDF will cost another API call.

**Get your keys:**
1. Go to [upstash.com](https://upstash.com/)
2. Create a free account
3. Create a new Redis database (any region)
4. Copy the **REST URL** and **REST Token** from the database details page

> *This project is not affiliated with Upstash. Upstash is a third-party service with its own [terms of service](https://upstash.com/trust/terms.html).*

---

## Features

- **Stock Analyzer** — Look up any ticker for real-time price, company profile, and 5 years of financial statements. Includes automated quality scoring: Piotroski F-Score (financial strength), Altman Z-Score (bankruptcy risk), Beneish M-Score (earnings manipulation detection), and the composite CQVS score.

- **Portfolio Upload** — Import your holdings via CSV or Excel. The app calculates portfolio-level metrics, theme groupings, sector breakdown, risk profile, and concentration analysis.

- **PDF Market Outlook Analysis** — Upload institutional research PDFs (JPMorgan, Goldman Sachs, HSBC, etc.) and get AI-extracted key themes, sector views, and return assumptions. When combined with a portfolio upload, generates cash-neutral rebalancing recommendations with page citations.

- **Financial Statement Parsing** — Upload income statements, balance sheets, and cash flow statements as PDFs for AI-powered data extraction and analysis.

- **Export** — Download analysis results as formatted Excel files.

---

## Architecture

```
investment-dashboard-easy/
├── start.command                   ← Mac double-click launcher
├── start.sh                       ← Mac/Linux terminal launcher
├── start.bat                      ← Windows launcher
├── .env                           ← Your API keys (auto-created on first run)
├── server.js                      ← Express backend API (port 3001)
├── package.json                   ← Backend dependencies
├── LICENSE
├── README.md
└── frontend/
    ├── src/
    │   ├── App.js                 ← Main React application
    │   └── index.js               ← React entry point
    ├── public/
    │   └── index.html
    └── package.json               ← Frontend dependencies
```

**How it works:** The React frontend runs on `localhost:3000` and makes API calls to the Express backend on `localhost:3001`. The backend proxies requests to FMP (stock data) and Anthropic (AI analysis), keeping your API keys server-side and never exposed to the browser. Everything runs locally on your machine — no external servers, no accounts with us, no data collection.

---

## Manual Setup

If you prefer not to use the launcher scripts:

```bash
# 1. Install backend dependencies
npm install

# 2. Install frontend dependencies
cd frontend && npm install && cd ..

# 3. Start backend (in one terminal)
node server.js

# 4. Start frontend (in another terminal)
cd frontend && npm start
```

Then open `http://localhost:3000` and configure your API keys through the settings modal.

---

## Environment Variables

All of these can be configured through the in-app settings modal. The `.env` file is auto-created on first launch.

| Variable | Required | Description |
|----------|----------|-------------|
| `FMP_API_KEY` | ✅ | Financial Modeling Prep key for stock/financial data |
| `ANTHROPIC_API_KEY` | ✅* | Anthropic Claude key for AI analysis (*only for AI features) |
| `UPSTASH_REDIS_REST_URL` | ❌ | Upstash Redis URL for caching PDF analyses |
| `UPSTASH_REDIS_REST_TOKEN` | ❌ | Upstash Redis auth token |
| `ADMIN_PASSWORD` | ❌ | Password for admin analytics dashboard (default: `admin123`) |
| `PORT` | ❌ | Backend port (default: `3001`) |
| `ALLOWED_ORIGINS` | ❌ | CORS origins (default: `localhost:3000,3001`) |
| `SESSION_SECRET` | ❌ | Session encryption key (auto-generated if empty) |

---

## Troubleshooting

**"Could not connect to server. Is the backend running?"**
- Make sure the backend started successfully (check the terminal for errors)
- Verify port 3001 is not used by another app: `lsof -i :3001`
- Re-run the launcher — it auto-kills conflicting processes

**"FMP_API_KEY not configured"**
- Click the API Settings button in the header and enter your FMP key
- Or add it directly to `.env` and restart the backend

**Stock lookups return "not found"**
- FMP free tier only covers US-listed stocks. Try common tickers: AAPL, MSFT, GOOGL, TSLA
- Check if you've hit the 250 request/day limit on the free tier

**PDF analysis not working**
- Make sure your Anthropic API key is set and has billing enabled
- Check the backend terminal for error details
- PDF must be under 15MB

**Mac: "App can't be opened because it is from an unidentified developer"**
- Right-click `start.command` → Open (first time only)

**Port already in use**
- The launcher scripts auto-kill conflicting processes
- Manual fix: `lsof -ti:3001 | xargs kill -9` and `lsof -ti:3000 | xargs kill -9`

---

## Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/your-feature`)
3. Commit your changes (`git commit -m 'Add your feature'`)
4. Push to the branch (`git push origin feature/your-feature`)
5. Open a Pull Request

Please make sure to update tests as appropriate and adhere to the existing code style.

---

## Disclaimer

**THIS SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND.**

This tool provides AI-generated analysis for **informational and educational purposes only**. It does **not** constitute financial advice, investment recommendations, or a solicitation to buy or sell any securities.

- **AI can make mistakes.** All AI-generated analysis, recommendations, scores, and data should be independently verified before making any financial decisions.
- **Past performance does not guarantee future results.** All investments involve risk, including the potential loss of principal.
- **Not a registered investment advisor.** This tool does not consider your personal financial situation, investment objectives, or risk tolerance. Consult a qualified financial advisor before making investment decisions.
- **Data accuracy not guaranteed.** Stock data, financial statements, and market information are sourced from third-party APIs and may contain errors, delays, or omissions.
- **No liability.** The authors and contributors of this project are not responsible for any financial losses, damages, or other consequences resulting from the use of this tool.
- **Third-party services.** This tool integrates with Financial Modeling Prep, Anthropic Claude, and Upstash Redis. Use of these services is subject to their respective terms of service and privacy policies. This project is not affiliated with, endorsed by, or sponsored by any of these companies.
- **Security.** API keys are stored locally in a `.env` file on your machine. You are responsible for keeping your API keys secure. Never commit your `.env` file to version control.

By using this software, you acknowledge that you understand these limitations and accept full responsibility for any decisions made based on information provided by this tool.

---

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

```
MIT License

Copyright (c) 2025

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
