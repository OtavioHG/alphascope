![AlphaScope](docs/assets/portfolio-banner.png)

# AlphaScope

Quantitative research and paper trading for crypto markets.

[Leia em português](README.pt-BR.md) · [Engineering guide](docs/PORTFOLIO_GUIDE.md)

## Problem and approach

Market feeds, features and strategy assumptions are difficult to compare when they are evaluated in separate workflows. AlphaScope puts data preparation, modelling and simulation in a single research workflow.

## Implemented capabilities

Market ingestion and feature engineering, backtesting, paper trading, and CLI and API entry points.

## Architecture

Python · pandas · NumPy · FastAPI · SQLAlchemy

```mermaid
flowchart LR
    A["Market sources"]
    B["Features and models"]
    C["Backtest and simulation"]
    D["CLI and API"]
    A --> B
    B --> C
    C --> D
```

## Status and limitations

Research software under development. The audit compiled 419 Python files. The full suite and live integrations were outside that validation.

## Local usage

Use Python 3.11+ in an isolated environment. Run `python -m pip install -e .`, then `alphascope --help`. Use offline fixtures and simulation for evaluation.

## Evidence

[Source package](src/alphascope/) · [Backtest tests](tests/test_backtest.py) · [Technical documentation](docs/README.md)

## Roadmap

Reproduce the complete suite and document the validated simulation scenarios before expanding the runtime evidence.

## License

[MIT](LICENSE)
