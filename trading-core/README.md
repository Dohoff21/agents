# Trading Core

A trimmed, trading-only extraction of the Moon Dev AI agents project. The
content-creation, social, and productivity agents (chat/clips/tweet/tiktok/
phone/focus/compliance/stream) have been removed so this repo contains **only**
the market-facing agents and the RBI strategy-research/backtesting pipeline,
plus the shared infrastructure they depend on.

> ⚠️ Experimental and educational. No guarantees of profitability. Trading
> involves substantial risk of loss.

## What's inside

```
src/
├── agents/              # Trading + RBI agents only
├── models/              # Unified LLM provider abstraction (ModelFactory)
├── strategies/          # User-defined trading strategies
├── scripts/             # Backtest / data utility scripts
├── data/                # Runtime outputs (gitignored) + rbi/ideas.txt
├── config.py            # Global config (positions, risk limits, AI settings)
├── main.py              # Orchestrator for the live trading loop
├── nice_funcs.py        # Shared trading utilities
└── nice_funcs_hl.py     # Hyperliquid-specific utilities
```

## Agents

**Core trading**
- `trading_agent` — LLM analyzes token data to make buy/sell/hold decisions
- `risk_agent` — enforces position limits and PnL circuit breakers (runs first)
- `strategy_agent` — runs strategies defined in `src/strategies/`
- `copybot_agent` — monitors a copy-trade follow list

**Market analysis**
- `sentiment_agent`, `whale_agent`, `funding_agent`, `fundingarb_agent`,
  `liquidation_agent`, `chartanalysis_agent`
- `listingarb_agent`, `coingecko_agent`, `new_or_top_agent` — token discovery

**Execution / on-chain**
- `sniper_agent`, `solana_agent`, `tx_agent`

**RBI — Research → Backtest → Implement**
- `rbi_agent` (+ `rbi_agent_v2`, `rbi_agent_v2_simple`, `rbi_agent_v3`,
  `rbi_batch_backtester`) — turns a YouTube video / PDF / text idea into named,
  debugged `backtesting.py` code via a Research → Backtest → Package → Debug chain
- `research_agent` — fills `data/rbi/ideas.txt` so RBI can run continuously
- `backtest_runner`, `code_runner_agent`, `clean_ideas` — execution & cleanup

## Quick start

```bash
# Use the existing conda env (do not create new virtualenvs)
conda activate tflow
pip install -r requirements.txt

# Configure secrets
cp .env_example .env   # then fill in your keys

# Run the orchestrated live loop (toggle agents in main.py -> ACTIVE_AGENTS)
python src/main.py

# Or run any agent standalone
python src/agents/risk_agent.py
python src/agents/rbi_agent.py
```

## LLM access

Every agent uses the same factory regardless of provider:

```python
from src.models.model_factory import ModelFactory
model = ModelFactory.create_model('anthropic')   # or openai/deepseek/groq/gemini/ollama/xai
response = model.generate_response(system_prompt, user_content, temperature, max_tokens)
```

## RBI pipeline

`data/rbi/ideas.txt` → **Research AI** (extracts strategy + names it) →
**Backtest AI** (writes `backtesting.py` code) → **Package AI** (removes
`backtesting.lib`, forces talib/pandas-ta) → **Debug AI** (fixes technical
errors without changing logic). Outputs land in date-stamped folders under
`src/data/rbi/MM_DD_YYYY/`.

Model selection per stage lives at the top of `src/agents/rbi_agent.py`
(`RESEARCH_CONFIG`, `BACKTEST_CONFIG`, `PACKAGE_CONFIG`, `DEBUG_CONFIG`).

## Paths & overrides

All paths are repo-relative (resolved from each file's location), so the project
runs from any checkout location. A few can be overridden via environment variable:

| Variable | Used by | Default |
| --- | --- | --- |
| `RBI_DATA_PATH` | RBI agents — OHLCV CSV the generated backtests load | `src/data/rbi/BTC-USD-15m.csv` |
| `COPYBOT_PORTFOLIO_PATH` | `copybot_agent` — current portfolio CSV | `src/data/copybot/current_portfolio.csv` |

Drop your OHLCV sample CSV at `src/data/rbi/BTC-USD-15m.csv` (or point
`RBI_DATA_PATH` elsewhere) before running the RBI backtests. Optional sound
effects for `sniper_agent` / `tx_agent` go in `src/data/sounds/` and are skipped
silently if absent.
