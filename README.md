# TradingVerse

A self-hosted quantitative research, signal-delivery and trade-automation platform for **crypto, gold and FX**.

**141 orchestrated services** on a single Windows 11 host, running inside WSL2 Ubuntu under `systemd`: 19 always-on daemons, 68 interval jobs and 54 calendar-scheduled jobs. ~165,000 lines of Python 3.13 across ~1,040 modules, 48 local SQLite databases, 175 automated guard tests, 17 live dashboard pages and an MQL5 Expert Advisor on the execution side.

> **About this repository.** This is an architecture and design overview. The implementation is private: no strategy logic, signal rules, model parameters, performance figures or credentials are published here. The purpose is to document how the system is built, how changes are decided, and why.
>
> *Last updated: 11 December 2026.*

## Available to rent or acquire

TradingVerse is open to partners for the first time. It has never been marketed, so the product is complete and the growth is still ahead.

| Option | For | Price |
|---|---|---|
| Signals feed (white-label) | Discord and Telegram communities | $990 / month |
| Full system (white-label) | Brokers, prop firms, bot platforms | $2,490 / month + $4,900 setup |
| Revenue share | Communities that prefer no fixed fee | 40% of member revenue |
| Full acquisition | Code, data, brand, community, 60-day handover | $390,000 (via Escrow.com) |

**Backtest totals:** 10 years of real 1-minute gold prices (2016–2026, broker bid/ask), 11,588 trades, every live strategy profitable in both halves (2016–21 and 2022–26). Breakout and trend strategies: +970R in 2022–26 and +527R in the last 12 months after spread (R = one unit of risk). Backtests do not guarantee future results.

Rent: [whop.com/tradingverse-ddec](https://whop.com/tradingverse-ddec/) · Acquire: [waitlist](https://whop.com/tradingverse-ddec/buy-tradingverse-outright-full-system-acquisition/) · Live demo: message on [LinkedIn](https://www.linkedin.com/in/malik-sikandar-400baa144).

---

## What it does

1. **Ingests** real-time market data and microstructure: bars, trade tape, L2 order-book depth, liquidations, open interest, funding, futures positioning, options walls, and macro and rates context.
2. **Stores** it across 48 local SQLite databases, each with its own retention policy.
3. **Researches** it. Signal engines, regime detection, a forward "shadow" book and a graduation pipeline run on staggered schedules.
4. **Validates** every idea against history before it can reach a member, then keeps measuring it after it goes live.
5. **Delivers** signals and trade-management updates to a paid Discord community within seconds of a candle closing.
6. **Executes** approved setups on a broker account through a guarded order manager. Every order carries its stop and target from the moment it is placed.
7. **Shows** everything on a live, self-refreshing web dashboard: per-pair desks, positioning, upcoming news, options and order flow, and system health.

**Markets:** 9 crypto majors, gold (real XAU/USD pricing), and 3 FX majors.
**Timeframes:** 5-minute gold setups through 15m, 1H, 4H and daily signals.

---

## Architecture

```
          ┌──────────────────────────────────────────────────────────┐
          │  Windows 11  →  WSL2 Ubuntu  →  systemd --user (linger)  │
          │  141 services · auto sign-in · keeper task restarts WSL  │
          └────────────────────────────┬─────────────────────────────┘
                                       │
      ┌────────────────────────────────┼─────────────────────────────────┐
      │                                │                                 │
┌─────▼──────────┐            ┌────────▼─────────┐             ┌─────────▼─────────┐
│  COLLECTORS    │            │    RESEARCH      │             │    DELIVERY       │
│  19 daemons    │            │  interval jobs   │             │                   │
│                │            │                  │             │                   │
│ • bars / WS    │── SQLite ─▶│ • signal engines │────────────▶│ • bar-close cards │
│ • trade tape   │  (48 DBs)  │ • regime labels  │             │ • trade updates   │
│ • L2 depth     │            │ • shadow books   │             │ • Discord bot     │
│ • liquidations │            │ • graduation     │             │ • profit board    │
│ • OI / funding │            │ • outcome track  │             │ • live dashboard  │
│ • COT / options│            │ • 1-min re-trade │             │   (17 pages)      │
│ • macro / rates│            │ • backtest labs  │             │                   │
└────────────────┘            └────────┬─────────┘             └───────────────────┘
                                       │
                              ┌────────▼─────────┐
                              │  ORDER MANAGER   │
                              │ broker-side SL/TP│
                              │ risk + loss caps │
                              └──────────────────┘

      ┌───────────────────────────────────────────────────────────────┐
      │ RELIABILITY: watchdogs, network watch + recovery sweep, DNS   │
      │ fallback, venue fail-over, re-auth, 429 backoff, stale-price  │
      │ gating, single-instance locks, WAL limits, log rotation       │
      └───────────────────────────────────────────────────────────────┘
      ┌───────────────────────────────────────────────────────────────┐
      │ CHANGE CONTROL: kill flags, fail-open hooks, guard tests,     │
      │ self-retiring pilots, admin approval for anything live        │
      └───────────────────────────────────────────────────────────────┘
```

---

## Components

| Layer | Count | What it does |
|---|---|---|
| **Always-on daemons** | 19 | Real-time collectors (crypto, FX, gold, trade tape, L2 depth, liquidations), bar-close signal listeners, Discord gateway, dashboard server, network watch |
| **Interval jobs** | 68 | Signal engines, the gold publisher, running-trade checks, health watchdogs, news pipeline, scan-and-broadcast cycle, dashboard feeds, research agents. Cadences run from 60 s to several days |
| **Scheduled jobs** | 54 | Nightly maintenance, log rotation, cache pruning, outcome tracking, weekly desks, market-hours notices, dashboard rebuilds |

### Data collection
WebSocket bar listeners on two crypto venues, with one primary and one automatic backup; trade tape and L2 order-book collectors; liquidation, open-interest and funding feeds; CFTC futures positioning and CME settlement and open-interest history; options gamma-wall snapshots; and macro, rates and economic-calendar context. Gold is priced from a live bank quote with a broker backup, so the levels on a card match the price members actually trade. Sources include Binance, Bybit, Capital.com, CFTC, CBOE and FRED, plus public data mirrors.

### Research
Momentum, regime and market-structure labelling, support/resistance, range, liquidity and order-flow studies, each on its own schedule. Gold has its own intraday-to-daily system of breakout and trend setups, published to members under plain-language names. New ideas first run in a **shadow book** that is recorded per signal but never shown to members. A **graduation pipeline** promotes a shadow idea only when it passes rules that were written down before the data arrived. Live overlays retire themselves if they start to hurt.

### Delivery
- **Real-time cards** posted within seconds of a candle closing. Each carries a daily signal ID, a star rating, entry, stop, targets, a management plan and the market-structure label for its own timeframe.
- **Trade-management updates.** Members get a short update when a new signal stacks on a running one, when a trade should be protected, and when an opposite signal arrives.
- **Results and profit board.** Wins are announced only once they actually happen. A daily board shows how far each trade went towards its target.
- **Discord bot** (`discord.py`, 19 slash commands) with the full subscription lifecycle: onboarding, payment verification, premium roles and expiry. Channel locks are audited automatically.
- **Bilingual.** Every card and desk is written in English first, with a short Roman Urdu line after it.

### Live dashboard
A self-hosted dashboard (17 pages, rebuilt continuously) organised **pair by pair**. Each market has its own desk: overview and verdict, futures positioning with a weekly-report chart and a live nowcast, trade plan, order flow and options walls. It also has an **upcoming-news** calendar with each release's historical reaction per pair, a cross-market view and a system-health panel. Prices refresh every 30 seconds. Pages survive dropped requests by retrying and falling back to the last good copy.

### Automated execution
An order manager reads newly approved signals and places them on a broker account (demo and live accounts are supported).
- Stop-loss and take-profit sit **on the broker** from the moment of the order. Stops only ever tighten.
- Position size comes from a fixed fraction of account risk, with a margin check, a cap on open positions, a per-session loss guard and a drawdown brake.
- Nothing is changed while the market is closed. Signals that arrive late or out of range are skipped and logged.
- **Live trading needs an enable file that only the admin creates.** A config flag alone cannot switch it on. One stop flag closes everything.
- Every order, adjustment and skip goes to a journal. Nightly maintenance checks that each approved signal has a matching journal event and re-runs the order manager's own test suites.

---

## How changes are decided

The research layer is only as good as the rules about what is allowed to go live. These are the rules.

1. **History first, not opinions.** Every proposed change is re-traded on the actual historical candles, with the same entries, stops and exits members would have had. It is scored by one standard rule shared by every report, card and review. Where it matters, it is also re-traded minute by minute with real spreads and fees.
2. **Robustness, not a single number.** A result has to hold in both halves of the history, survive a bootstrap confidence interval and beat a random-entry null. It also has to hold within each timeframe, because pooling timeframes is a known trap: bigger moves on higher timeframes fake an edge. When many variants are tried at once, false-discovery control is applied.
3. **Confluence over isolation.** New ideas are tested *together with* the existing setups they would join, not only on their own.
4. **Every live change has an off switch.** Each feature ships behind a kill flag and fails open: an error leaves the signal exactly as it was built. Each one is covered by a guard test.
5. **Pilots retire themselves.** New setup types carry a self-retire rule. If their live record turns negative after a set number of trades, they switch off and alert the admin.
6. **Admin approval for anything members see**, and for anything that touches real money.
7. **Look back honestly.** When results dip, every change from that period is re-traded against the version before it. Rules that fail the check are switched to information-only or removed.

---

## Operations

- **Self-healing by default.** A 38-point system check runs with automatic fixes, and a nightly deep-maintenance pass looks for what is silently broken: stale feeds, dead publishers, missing results, oversized write-ahead logs.
- **Liveness is judged by output.** A job counts as alive when its output is fresh and its heartbeat ticks, not just because its process exists.
- **Ops telemetry stays private.** Health alerts go to an admin-only channel and never reach subscribers.
- **AI-assisted maintenance.** Scheduled Claude Code tasks run a nightly fixer and a weekly research hunt. Each run is visible in the Claude desktop app.
- **Host move, December 2026.** The whole platform moved from macOS `launchd` to Windows 11 + WSL2 `systemd` with the same paths. The service definitions were converted automatically, a shim keeps the old service-control commands working, and every file was checked by checksum after the move.

---

## What's new since October 2026

- **Crypto data** moved to a primary/backup venue pair with automatic fail-over. Each candle frame always comes from one venue.
- **Gold** now uses real spot XAU/USD pricing: a bank quote with a broker backup. A new gold system with its own cards, ratings and trade-management plans replaced the previous one.
- **Automated execution** went from "written but disabled" to a guarded order manager on demo and live broker accounts.
- **Dashboard v2**: per-pair desks, a futures-positioning chart with a live nowcast, an upcoming-news calendar with historical reactions, options and order-flow pages, and self-healing data fetches.
- **Free data replacements** for paid feeds, each one verified against the official source before it is used.
- **CFTC release watch.** The whole dashboard rebuilds minutes after each weekly positioning report, including holiday-shifted weeks.
- **Signal layers.** Swing-based stop placement, stacked-signal handling, opposite-signal management, market-structure labels on every card, and a realistic minute-by-minute re-trade shown next to the rules-based score in the admin's daily report.
- **Network resilience.** Outage detection with a recovery sweep, and single-instance locks so overlapping runs can't pile up on a loaded host.
- **Host move** to Windows 11 + WSL2 with `systemd`, auto sign-in and a keeper task, so the whole system comes back on its own after a restart.

---

## Tech stack

| | |
|---|---|
| **Language** | Python 3.13, MQL5, Bash |
| **Data** | pandas, numpy, scipy, SQLite, DuckDB (research) |
| **ML** | scikit-learn, LightGBM; PyTorch (experimental) |
| **Async / networking** | asyncio, aiohttp, websockets, exchange and broker REST/WebSocket APIs |
| **Discord** | discord.py |
| **Visualisation** | matplotlib, custom HTML/CSS/JS dashboards |
| **Orchestration** | `systemd --user` on WSL2 Ubuntu (Windows 11 host) |
| **Code health** | ruff, pyright, semgrep, 175 guard tests |
| **Source control** | Git / GitHub as the single source of truth for every live change |

---

## Known limitations

These are listed on purpose. They are real, and they are the roadmap.

- **Single host.** Everything runs on one machine, with no redundancy and no failover. The host is a single point of failure, although it now restarts the whole stack by itself after a reboot.
- **No containerisation.** Services run directly under `systemd`. The move from macOS showed what porting costs, and containers would make the next move cheaper.
- **Tests, but no CI gate.** 175 guard tests run before changes and nightly, but nothing yet blocks a deploy automatically.
- **Local storage.** 48 SQLite databases on local disk. This is fine at the current volume but will not scale horizontally, and disk speed directly limits the heaviest readers.

Next steps: containerise the collectors, add a second host or cloud fallback, and make the guard tests an automatic gate before deploys.

---

## Security

- No credentials, keys or tokens in this repository or in the implementation repo. Every commit is scanned for secrets before it is pushed.
- All secrets are loaded from environment variables or untracked secret files. Example configs contain variable names only.
- Local databases, logs and broker journals are untracked.

---

## Contact

**Malik Sikandar Sohail** — Rawalpindi, Pakistan
[LinkedIn](https://www.linkedin.com/in/malik-sikandar-400baa144) · maliksikandar179@gmail.com

*All published market content is educational and reflects personal analysis. Nothing constitutes financial advice.*
