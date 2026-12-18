# Aelbra

Org da Aelbra — os sistemas da ULBRA e a infraestrutura que os mantém no ar (datacenter ULBRA Cloud e Google Cloud).

## Repositórios principais

### Infraestrutura

| Repo | O que é |
|---|---|
| [`infra`](https://github.com/aelbra/infra) | Stacks Docker Swarm, Traefik, SigNoz, host-monitoring. Provisionamento de servidores. |
| [`template-app`](https://github.com/aelbra/template-app) | Template para novas aplicações — usar via "Use this template". |

### Atendimento e relacionamento

| Repo | O que é |
|---|---|
| [`ulbra-crm`](https://github.com/aelbra/ulbra-crm) | CRM — Node.js. |
| [`ulbra-sau`](https://github.com/aelbra/ulbra-sau) | Sistema de atendimento (SAU) — .NET seguindo o padrão. |
| [`ulbra-sau-docs`](https://github.com/aelbra/ulbra-sau-docs) | Central de ajuda do SAU, em docs-as-code: o merge na main publica. |

### Gestão e dados

| Repo | O que é |
|---|---|
| [`ulbra-one`](https://github.com/aelbra/ulbra-one) | ERP interno, para substituir os sistemas legados. |
| [`orcamento`](https://github.com/aelbra/orcamento) | Gestão orçamentária e de pagamentos. |
| [`ulbra-cred`](https://github.com/aelbra/ulbra-cred) | Sistema de credores. |
| [`ulbra-bi`](https://github.com/aelbra/ulbra-bi) | BI da Aelbra/Ulbra no Google Cloud. |
| [`ulbra-admin`](https://github.com/aelbra/ulbra-admin) | Dashboards administrativos (o primeiro: captação de leads → matrículas). |
| [`ulbra-prime-api`](https://github.com/aelbra/ulbra-prime-api) | API de leitura do Prime (sistema acadêmico): captação, faturamento e contratos. |
| [`lake`](https://github.com/aelbra/lake) | Workspace do lake no Microsoft Fabric, sincronizado via Git. |
| [`lake_bi`](https://github.com/aelbra/lake_bi) | Workspace de BI (Microsoft Fabric / Power BI), sincronizado via Git. |

### Alunos e campus

| Repo | O que é |
|---|---|
| [`ulbra-enamed`](https://github.com/aelbra/ulbra-enamed) | Plataforma de estudo para o ENAMED (alunos de medicina). |
| [`ulbra-student-dashboard`](https://github.com/aelbra/ulbra-student-dashboard) | Dashboard do aluno. |
| [`ultra-totem`](https://github.com/aelbra/ultra-totem) | Aplicação de totem. |

### Ferramentas internas

| Repo | O que é |
|---|---|
| [`ulbra-portal-sti`](https://github.com/aelbra/ulbra-portal-sti) | Portal interno da STI: pessoas, organograma, projetos e produtos. |
| [`ulbra-flow`](https://github.com/aelbra/ulbra-flow) | Marketing ULBRA: pautas, triagem e quadros. |
| [`ulbra-taskboard`](https://github.com/aelbra/ulbra-taskboard) | Painel de tarefas (Google Tasks) com delegação de visualização. |
| [`prototipos`](https://github.com/aelbra/prototipos) | Protótipos interativos da TI. |

## Convenções (válidas em todos os repos)

### Idioma
Português em commits, PRs, docs e comentários (com acentos corretos).

### Branches
`<usuario>/<sigla>-<numero>-<descricao>` — ex: `felipe-allmeida/ael-123-fix-login`

Também vale `<SIGLA>-<NUMERO>/<descricao>` — ex: `AEL-123/fix-login`

### Commits e PRs
`tipo(SIGLA-NUMERO): descrição` — ex: `feat(AEL-123): adicionar autenticação Google`

O código de chamado do SAU também vale — ex: `fix(PD-2026-0032): corrigir cruzamento de mensagens`

Tipos: `feat | fix | chore | ci | refactor | docs | test`

### Trunk-based
Branch curta → PR → merge na main. Sem long-lived branches.

### Main protegida
Em todos os repos, a main só muda por PR com pelo menos 1 aprovação; não aceita force push nem pode ser apagada. Nos repos com CI, o check `CI` também precisa passar.

### Quem chega na equipe
Novos integrantes entram no time `juniors`.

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
