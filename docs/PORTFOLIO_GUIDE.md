# alphascope · Engineering overview

Quantitative research and market simulation platform for crypto assets.

## Architecture

Market data enters an ingestion and feature layer. Models and strategy modules feed backtesting and simulation. FastAPI and command-line entry points expose project workflows.

## Setup and verification

Use Python 3.11+, create a virtual environment and run `python -m pip install -e .`. Verify the CLI with `alphascope --help`. Run `python -m pytest` with the project dependencies installed. Use only offline fixtures and simulation while validating the portfolio.

## Development status

The repository contains simulation and research code. Production performance, external integrations and real orders are outside this audit. The existing MIT license applies.

# alphascope · Visão de engenharia

Plataforma de pesquisa quantitativa e simulação de mercado para criptoativos.

## Arquitetura

A ingestão e a geração de atributos processam dados de mercado. Modelos e estratégias alimentam backtests e simulação. FastAPI e interfaces de linha de comando dão acesso aos fluxos.

## Configuração e verificação

Use Python 3.11+, crie um ambiente virtual e execute `python -m pip install -e .`. Confira a CLI com `alphascope --help` e rode `python -m pytest` com as dependências instaladas. Use fixtures locais e simulação para validar o portfólio.

## Estado de desenvolvimento

O repositório contém código de simulação e pesquisa. Desempenho em produção, integrações externas e ordens reais ficaram fora desta auditoria. A licença MIT existente continua aplicável.
