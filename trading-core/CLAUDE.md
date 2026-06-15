# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project Overview

A trading-only extraction of the Moon Dev AI agents project: market-facing
trading agents plus the RBI (Research → Backtest → Implement) strategy pipeline,
on a shared LLM + trading-utility spine. Content/social/productivity agents have
been intentionally removed.

## Key Commands

```bash
conda activate tflow                 # use existing env, do NOT create new venvs
pip install -r requirements.txt
pip freeze > requirements.txt        # after adding any package

python src/main.py                   # orchestrated loop (toggle ACTIVE_AGENTS)
python src/agents/<name>_agent.py    # run any agent standalone
```

## Architecture

```
src/
├── agents/          # trading + RBI agents (each <800 lines)
├── models/          # ModelFactory LLM abstraction
├── strategies/      # user strategies
├── scripts/         # backtest/data utilities
├── data/            # runtime outputs (gitignored)
├── config.py        # positions, risk limits, AI settings
├── main.py          # orchestrator
├── nice_funcs.py    # shared trading utils
└── nice_funcs_hl.py # hyperliquid utils
```

### LLM Integration
All agents use `ModelFactory.create_model(provider)` → `generate_response(...)`.
Providers: anthropic (default), openai, deepseek, groq, gemini, ollama, xai.

### Config
- `src/config.py`: `MONITORED_TOKENS`, `EXCLUDED_TOKENS`, sizing, risk limits
  (`MAX_LOSS_USD`, `MINIMUM_BALANCE_USD`, `CASH_PERCENTAGE`), `AI_MODEL`,
  `AI_MAX_TOKENS`, `AI_TEMPERATURE`.
- `.env`: API keys (see `.env_example`). Never expose keys in output.

## Development Rules
- Keep files under 800 lines; split and document if longer.
- Do NOT move files without asking; new files are fine.
- Never create new virtualenvs — use `conda activate tflow`.
- No fake/synthetic data — use real data or fail.
- Minimal error handling — surface errors rather than over-engineering try/except.

## Backtesting
- Use the `backtesting.py` library, but NOT its built-in indicators.
- Use `pandas_ta` or `talib` for indicators.

## RBI Pipeline (src/agents/rbi_agent.py)
Idea (YouTube/PDF/text) → Research → Backtest → Package → Debug. Per-stage model
config (`RESEARCH_CONFIG` etc.) sits at the top of the file. Outputs go to
date-stamped folders under `src/data/rbi/`.

## Risk-First Philosophy
Risk Agent runs first in the main loop before any trading decision; circuit
breakers via `MAX_LOSS_USD` / `MINIMUM_BALANCE_USD`.
