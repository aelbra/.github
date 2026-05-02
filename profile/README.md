# Aelbra

Org da Aelbra — código que mantém o datacenter ULBRA Cloud no ar.

## Repositórios principais

| Repo | O que é |
|---|---|
| [`infra`](https://github.com/aelbra/infra) | Stacks Docker Swarm, Traefik, SigNoz, host-monitoring. Provisionamento de servidores. |
| [`template-app`](https://github.com/aelbra/template-app) | Template para novas aplicações — usar via "Use this template". |
| [`ulbra-sau`](https://github.com/aelbra/ulbra-sau) | Sistema de atendimento (SAU) — referência de app .NET seguindo o padrão. |
| [`ulbra-crm`](https://github.com/aelbra/ulbra-crm) | CRM — Node.js. |
| [`ulbra-student-dashboard`](https://github.com/aelbra/ulbra-student-dashboard) | Dashboard do aluno. |
| [`ulbra-cred`](https://github.com/aelbra/ulbra-cred) | Sistema de credenciais. |
| [`ultra-totem`](https://github.com/aelbra/ultra-totem) | Aplicação de totem. |

## Convenções (válidas em todos os repos)

### Idioma
Português em commits, PRs, docs e comentários (com acentos corretos).

### Branches
`<usuario>/<sigla>-<numero>-<descricao>` — ex: `felipe-allmeida/ael-123-fix-login`

### Commits e PRs
`tipo(SIGLA-NUMERO): descrição` — ex: `feat(AEL-123): adicionar autenticação Google`

Tipos: `feat | fix | chore | ci | refactor | docs | test`

### Trunk-based
Branch curta → PR → merge na main. Sem long-lived branches.

## Reusable workflows (deste repo)

Os repos da org importam workflows daqui pra centralizar regras:

```yaml
# Em qualquer repo:
jobs:
  validate-pr-title:
    uses: aelbra/.github/.github/workflows/pr-title.yml@main

  validate-branch-name:
    uses: aelbra/.github/.github/workflows/branch-name.yml@main

  validate-compose:
    uses: aelbra/.github/.github/workflows/validate-yaml.yml@main
```

## Observabilidade

| Painel | URL |
|---|---|
| SigNoz (APM) | https://signoz.ulbra.ai |
| Apps registradas | https://apps.ulbra.ai |
| Traefik dashboard | https://traefik.ulbra.ai |
