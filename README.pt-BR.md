![AlphaScope](docs/assets/portfolio-banner.png)

# AlphaScope

Pesquisa quantitativa e paper trading para mercados de criptoativos.

[Read in English](README.md) · [Engineering guide](docs/PORTFOLIO_GUIDE.md)

## Problema e abordagem

Fontes de mercado, atributos e hipóteses de estratégia são difíceis de comparar em fluxos separados. O AlphaScope reúne preparação de dados, modelagem e simulação em um fluxo de pesquisa.

## Recursos implementados

Ingestão e engenharia de atributos, backtesting, simulação de operações e pontos de entrada por CLI e API.

## Arquitetura

Python · pandas · NumPy · FastAPI · SQLAlchemy

```mermaid
flowchart LR
    A["Fontes de mercado"]
    B["Atributos e modelos"]
    C["Backtest e simulação"]
    D["CLI e API"]
    A --> B
    B --> C
    C --> D
```

## Estado e limitações

Software de pesquisa em desenvolvimento. A auditoria compilou 419 arquivos Python. A suíte completa e as integrações externas ficaram fora dessa validação.

## Uso local

Use Python 3.11+ em ambiente isolado. Execute `python -m pip install -e .` e `alphascope --help`. Use fixtures locais e simulação para avaliação.

## Evidências

[Source package](src/alphascope/) · [Backtest tests](tests/test_backtest.py) · [Technical documentation](docs/README.md)

## Roadmap

Reproduzir a suíte completa e documentar cenários de simulação validados antes de ampliar as evidências de execução.

## Licença

[MIT](LICENSE)
