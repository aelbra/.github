# .github

Repositório especial da org `aelbra` — contém:

- **Reusable workflows** (`.github/workflows/`) — regras de CI compartilhadas entre todos os repos da org
- **Org profile** (`profile/README.md`) — página inicial da org no GitHub

Não é um app, não tem deploy. PRs aqui mudam regras pra **todos os repos** que importarem os workflows — review com cuidado.

## Reusable workflows disponíveis

| Workflow | O que faz |
|---|---|
| `pr-title.yml` | Valida `tipo(SIGLA-NUMERO): descrição` — ex.: `feat(AEL-188): ...` ou, com código do SAU, `fix(PD-2026-0032): ...` |
| `branch-name.yml` | Valida `<usuario>/<sigla>-<numero>-<descricao>` ou `<SIGLA>-<NUMERO>/<descricao>`; branches `dependabot/*` e `renovate/*` passam direto |
| `validate-yaml.yml` | Roda `docker compose config` em todos os compose |

## Como importar em outro repo

```yaml
# .github/workflows/pr-title.yml
name: PR title

on:
  pull_request:
    types: [opened, edited, reopened, synchronize]

jobs:
  validate:
    uses: aelbra/.github/.github/workflows/pr-title.yml@main
```

> Importa `@main` por simplicidade — se tiver atualização breaking, atualizar todos os repos juntos. Se quiser pinar versão, criar um tag `v1` e usar `@v1`.
