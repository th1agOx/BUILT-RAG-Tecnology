# BUILT-RAG V1

![CI](https://github.com/th1agOx/BUILT-RAG-Tecnology/actions/workflows/ci.yml/badge.svg)

## Sobre
Serviço de entrega sob demanda com precificação personalizada, usando assistentes de IA para automatizar o atendimento. Os assistentes respondem a partir de uma base de conhecimento (vault no Obsidian) usando RAG.

## Instalação

```bash
uv sync
uv run pre-commit install
```

## Checks de qualidade

```bash
uv run ruff check .
uv run ruff format --check .
uv run mypy src
uv run pytest
uv run lint-imports
```

O CI roda os mesmos checks em pull requests e pushes para `main` e `dev`. Detalhes em [docs/conhecimentos/ci.md](docs/conhecimentos/ci.md).

## Documentação
- [docs/glossary.md](docs/glossary.md)
- [docs/adr/0001-ddd.md](docs/adr/0001-ddd.md)
- [docs/adr/0002-v1-scope.md](docs/adr/0002-v1-scope.md)
- [docs/adr/0003-v1-architecture.md](docs/adr/0003-v1-architecture.md)
- [docs/sprints/US-00.md](docs/sprints/US-00.md)

## Etapas da Sprint
- Etapa 1: Projeto base
- Etapa 2: Esqueleto
- Etapa 3: Qualidade local
- Etapa 4: Testes de arquitetura
- Etapa 5: CI (aprovada)
- Etapa 6: Governança (aprovada)
- Etapa 7: Documentação e fechamento
