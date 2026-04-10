<div align="center">

# PropSyncPro

### AI-Powered Futures Account Management

**One dashboard. Every account. Total control.**

[Website](https://propsyncpro.com) · [Contact](mailto:fetty@propsyncpro.com)

---

</div>

## What We Build

PropSyncPro is a SaaS platform purpose-built for futures traders managing multiple funded accounts across proprietary trading firms. Our users manage 10–50+ accounts simultaneously — we give them the tools to do it without losing their minds.

### Core Platform

- **Multi-Firm Dashboard** — Real-time P&L aggregation, drawdown tracking, and payout management across all major prop firms (Take Profit Trader, My Funded Futures, Lucid Trading, TradeDay, and more)
- **AI Trade Journal** — Pre-session analysis, end-of-day review, and behavioral accountability grading powered by Google Gemini
- **Trading Mode Workspace** — Unified charting, order management, and fleet-level account control in a single interface
- **Accountability Engine** — Automated rule compliance tracking, session grading (A–F), and payout impact estimation
- **Economic Calendar** — Time-aware news alerts with impact-based filtering integrated directly into the trading workflow

### Integrations

| Platform | Protocol | Status |
|----------|----------|--------|
| **Tradovate** | OAuth 2.0 + WebSocket | ✅ Approved Vendor (CID 10244) |
| **Rithmic** | R\|Protocol API+ (Protocol Buffers) | ✅ Conformance Passed, Production Access Granted |
| **Advanced Charts** | Charting Libraries | 🔄 Integration In Progress |

### Copy Trading Engine *(In Development)*

- Rate-limit-aware order routing across 20+ accounts
- AI Pre-Trade Guardian — behavioral pattern detection before execution
- Sub-5ms order routing from Fly.io Chicago (co-located with CME infrastructure)
- Cross-firm copy trading with per-account risk management

## Tech Stack

| Layer | Technology |
|-------|-----------|
| **Frontend** | React 18 · TypeScript · Vite · Tailwind CSS |
| **Backend** | Supabase (PostgreSQL + Edge Functions + Realtime) |
| **Infrastructure** | Cloudflare Pages · Fly.io (Chicago) · Upstash Redis |
| **Data Feeds** | Tradovate WebSocket · Rithmic R\|API+ v0.89.0 (Protocol Buffers) |
| **AI/ML** | Google Gemini · Custom behavioral pattern detection · XGBoost regime classification |
| **Backtesting** | Nautilus Trader · pandas-ta · 126 MB Parquet dataset (4 instruments × 13 timeframes) |

## Research & Quantitative Analysis

Our **Edge Scanner** backtesting engine processes 967,000+ M1 bars of MNQ data (June 2023 – present) across 13 timeframes. We've developed proprietary indicators including:

- **True Extension** — Measures wick-to-EMA distance rather than traditional close-to-EMA, capturing the actual mean reversion opportunity
- **MTF Alignment** — Aggregates momentum across 7 timeframes into a single confluence score
- **Regime Classification** — Statistical regime identification (trend, range, extreme extension) calibrated against 2.5 years of futures data

## Company

**PropSyncPro LLC** — a subsidiary of **FH Legacy Holdings LLC**

Based in the San Francisco Bay Area, California.

<div align="center">

---

*Building the future of multi-account futures trading.*

© 2026 PropSyncPro LLC. All rights reserved.

</div>
