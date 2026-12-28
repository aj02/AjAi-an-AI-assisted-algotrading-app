# AjAi: AI-assisted options trading platform

AjAi is a full-stack platform for researching, backtesting and paper-trading options on Indian markets (NSE). It brings live charts, option-chain analytics, a strategy engine and LLM trading agents into one application.

I designed and built it as a personal project. **This repository is a showcase:** it holds the overview and screenshots, and the source code is private.

## Highlights

- **One engine for backtest and live replay.** The same replay function runs past sessions and the current one, so a strategy follows the same rules in both.
- **The model decides, the code disposes.** LLM agents propose trades. Risk checks in code can refuse them, and every decision is recorded.
- **Built around broker limits.** All broker requests pass through one client with shared rate limits, retries and request coalescing.
- **Paper first.** The autonomous AI Trading Agent can only paper trade. Live orders on other modules need a privileged role, and a kill switch blocks new live strategy entries.

## Screens

### Options Lab
Option chain, open interest structure, implied volatility, dealer gamma, max pain and a strategy builder with a live payoff chart.

![Options Lab](screenshots/options-lab.png)

### Strategy Lab
Plug-in strategies written in Python. The interface is generated from each strategy's schema, so a new strategy needs no frontend work.

![Strategy Lab](screenshots/strategy-lab.png)

### AI Trading Agent
On each closed 5-minute bar, a language model reads the market state and decides whether to open a position. Code then checks the risk before the engine acts.

![AI Trading Agent](screenshots/ai-agent.png)

### OI Flow
Changes in call and put open interest through the session.

![OI Flow](screenshots/oi-flow.png)

### NSE Filings
Picks up company filings as NSE publishes them and turns each one into a short, structured summary.

![NSE Filings](screenshots/filings.png)

## Architecture

```mermaid
flowchart LR
    UI["React UI"] -->|"REST and event streams"| WEB["FastAPI web service"]
    BROKER["Broker API and market feed"] <--> WEB
    WEB <--> REDIS[("Redis")]
    WORKER["FastAPI worker: strategies, agents, schedulers"] <--> REDIS
    WEB --> MYSQL[("MySQL")]
    WORKER --> MYSQL
    WORKER <--> BROKER
    WORKER --> LLM["LLM providers"]
    WORKER --> TG["Telegram alerts"]
```

The web service owns the live market feed and serves the interface. The worker runs the strategies, agents and scheduled jobs, so they continue when no browser is open.

## Technology

| Area | Tools |
|---|---|
| Backend | Python, FastAPI, SQLAlchemy, Pandas, NumPy |
| Frontend | React, Lightweight Charts |
| Data | MySQL, Redis |
| AI | Claude API, open models through DeepInfra |
| Delivery | Docker Compose, Nginx |
| Testing | Pytest, Jest |

## Engineering decisions

- **Signals and execution use separate clocks.** Signals use closed 5-minute bars, while fills, stops and targets resolve on 1-minute bars.
- **Settings changes never rewrite history.** Each change applies only from its own timestamp, so a change at noon does not re-trade the morning.
- **The execution journal is append-only.** Fixed event IDs make replays safe to repeat.
- **AI scoring fails open.** If the decision-scoring service is unavailable, the platform falls back to its normal rules.

## Status

Active personal project, used mainly for research and paper trading.

## Disclaimer

This project is for education and research. It is not investment advice. Options trading carries a high risk of loss.

## Author

**Ajay Tambe**, Full-Stack Engineer and Team Lead: [LinkedIn](https://www.linkedin.com/in/ajay-tambe-32864856/) | [GitHub](https://github.com/aj02)
