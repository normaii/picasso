# Picasso — Steering Memory

> **Última atualização**: 2026-12-13
> **Propósito**: Documentação viva do projeto Picasso. Cada seção descreve **como** um módulo ou aspecto do sistema funciona atualmente e **por quê**, referenciando o ADR que justifica o comportamento.
>
> Este documento é a **porta de entrada** para qualquer agente de IA ou desenvolvedor que precise entender a lógica do projeto sem ler código.
> Se a informação que você procura não está aqui, trata-se de um **"lack of specification"** — crie a especificação no ADR vigente e atualize este documento.

---

## Índice

- [1. Visão Geral](#1-visão-geral)
- [2. Arquitetura de Alto Nível](#2-arquitetura-de-alto-nível)
- [3. Módulos do Sistema](#3-módulos-do-sistema)
- [4. Guardrails de Desenvolvimento](#4-guardrails-de-desenvolvimento)
- [5. Branching Model e Versionamento](#5-branching-model-e-versionamento)
- [6. Ciclo de Vida das Tarefas](#6-ciclo-de-vida-das-tarefas)
- [7. Fluxo de Desenvolvimento](#7-fluxo-de-desenvolvimento)
- [8. Registro de Decisões Ativas](#8-registro-de-decisões-ativas)

---

## 1. Visão Geral

**Picasso** é uma aplicação desktop (Electron) para geração automatizada de carteirinhas estudantis a partir de dados raspados do portal **Conexão Educação** (SEEDUC-RJ).

| Aspecto | Detalhe | Ref |
|---------|---------|-----|
| Tipo | Desktop offline (Electron) | [ADR-003](ADR/ADR-ALPHA-BASELINE.md#adr-003) |
| Idioma | pt-BR | [ADR-005](ADR/ADR-ALPHA-BASELINE.md#adr-005) |
| Stack | Electron + Vanilla JS + Express + JSON DB | [ADR-006](ADR/ADR-ALPHA-BASELINE.md#adr-006) |
| Distribuição | Instalador `.exe` via electron-builder | [ADR-011](ADR/ADR-ALPHA-BASELINE.md#adr-011) |
| Multi-escola | Sim, parametrizável | [ADR-012](ADR/ADR-ALPHA-BASELINE.md#adr-012) |

---

## 2. Arquitetura de Alto Nível

```mermaid
graph TD
    subgraph Electron App
        MAIN["main.js (Main Process)"]
        UI["public/ (Renderer)"]
        API["src/api/routes.js (Express)"]
        DB["src/db/database.js (JSON DB)"]
        
        subgraph Módulos de Scraping
            AdD["src/scraper/scraper.js (Aquisição de Dados)"]
            CdF["src/scraper/photoFetcher.js (Captura de Fotos)"]
        end
        
        subgraph Geração
            GdI["src/generator/pdfGenerator.js (Geração de Identificação)"]
            TPL["src/generator/templates/ (HTML Templates)"]
        end
    end
    
    SEEDUC["Portal Conexão Educação"]
    
    MAIN --> UI
    MAIN --> API
    API --> DB
    API --> AdD
    API --> CdF
    API --> GdI
    AdD --> SEEDUC
    CdF --> SEEDUC
    GdI --> TPL
```

---

## 3. Módulos do Sistema

### 3.1 Autenticação (Login)

O portal SEEDUC possui CAPTCHA, impossibilitando login automático. O diretor faz login manualmente em uma janela Electron embutida. Após autenticação, os cookies de sessão são capturados e reutilizados pelos módulos de scraping.

- **Comportamento atual (v0.2.0)**: Login é feito na Home Screen da aplicação. Sucesso exibe confirmação visual. Cookies ficam em memória durante o ciclo de vida da aplicação.
- **Evolução planejada**: Persistência criptografada de cookies via `safeStorage` do Electron (Pós-V1).
- **Ref**: [ADR-002](ADR/ADR-ALPHA-BASELINE.md#adr-002), [ADR-020](ADR/ADR-ALPHA-BASELINE.md#adr-020)

### 3.2 Módulo AdD (Aquisição de Dados)

Extrai nomes, matrículas e turmas do relatório `RelAlunosMatPTurma` do SEEDUC.

- **Comportamento atual**: Itera por **todos os semestres** disponíveis no dropdown, extrai turmas de cada semestre, e para cada turma extrai os alunos. Dados são persistidos no JSON DB.
- **Scraper Reativo (PIC-13 / PIC-107)**: A lógica de paginação e extração utiliza polling reativo via Node.js a cada 1 segundo (tolerante a Full Postbacks do SSRS), injeções de eventos no barramento `Sys.WebForms.PageRequestManager` do ASP.NET e mitigações de Stale Data nos filtros em cascata.
- **Visibilidade da Janela do Scraper (PIC-114)**: A janela BrowserWindow auxiliar opera como invisível (`show: false`) e sem DevTools em produção, tornando-se visível (`show: true`) e com DevTools aberto exclusivamente em ambiente de desenvolvimento (`process.env.NODE_ENV === 'development'`).
- **Ref**: [ADR-007](ADR/ADR-ALPHA-BASELINE.md#adr-007), [PIC-13](ADR/PIC-13.md), [PIC-107](ADR/PIC-107.md), [PIC-114](ADR/PIC-114.md)

### 3.3 Módulo CdF (Captura de Fotos)

Baixa as fotos dos alunos da página `Alunos.aspx` do SEEDUC.

- **Comportamento atual**: Usa workers paralelos (BrowserWindow ocultas). Cada worker busca aluno por matrícula, aguarda carregamento do componente DevExpress, e extrai a imagem via canvas ou fetch.
- **Particularidade SEEDUC**: O portal **hardcoda** `alt="sem foto"` em todas as imagens, independente de ter foto ou não. O scraper **ignora** o atributo `alt` e valida apenas pela URL (`DXCache`, `DXR.axd`, etc.).
- **Avatar padrão**: Quando o aluno realmente não tem foto (URL vazia, `#`, ou contendo `sem_foto`), um avatar padrão local é aplicado.
- **Reprocessamento**: Suporta flag "forçar reprocessamento" que re-baixa fotos independente do status atual.
- **Ref**: [ADR-008](ADR/ADR-ALPHA-BASELINE.md#adr-008)

### 3.4 Módulo GdI (Geração de Identificação / PDF)

Gera PDFs A4 com carteirinhas dos alunos.

- **Comportamento atual**: Monta HTML completo (template A4 + template de carteirinha), salva em arquivo temporário, carrega em BrowserWindow oculta via `loadFile()`, e usa `printToPDF()` para gerar o PDF. O arquivo temporário é deletado após a geração.
- **Nota técnica**: O carregamento via `loadFile()` (ao invés de `data:` URI) é obrigatório para evitar `ERR_INVALID_URL` quando as imagens base64 embutidas excedem o limite de URL do Chromium.
- **Ref**: [ADR-009](ADR/ADR-ALPHA-BASELINE.md#adr-009)

### 3.5 Armazenamento (JSON DB)

- **Comportamento atual**: Arquivo JSON simples lido inteiramente em memória ao iniciar. Salvamento síncrono a cada mutação. O banco gerencia as tabelas de `alunos`, `log_scraping` e `configuracoes` globais.
- **Localização**: `%APPDATA%/picasso/data/picasso_db.json`
- **Ref**: [ADR-004](ADR/ADR-ALPHA-BASELINE.md#adr-004), [PIC-2](ADR/PIC-2.md)

### 3.6 Módulo de Arquivamento e Expurgo (PIC-3 — LGPD)

Implementa o encerramento do ciclo letivo: soft-delete de banco e PDFs + hard-delete de fotos.

- **Comportamento atual**: Botão "Encerrar Ciclo Letivo" na aba Configurações abre modal de dupla confirmação (digitar "ENCERRAR"). Ao confirmar:
  1. Copia o JSON do banco para `archive_db/` com timestamp.
  2. Move os PDFs para `pdfs/archive_pdfs/` com timestamp.
  3. Renomeia `fotos/` para pasta temporária, grava marcador `.archive_committed`, e exclui fisicamente.
  4. Limpa o banco de dados em memória (alunos, logs, IDs) e persiste via gravação atômica.
- **Gravação Atômica (Windows-safe)**: `saveDb()` grava em `picasso_db.json.tmp` e tenta `renameSync`. Se falhar (EPERM/EBUSY por antivírus ou indexer do Windows), usa fallback `copyFileSync` + `unlinkSync`. Exceções propagam para abortar o expurgo.
- **Concorrência**: Flag global `isArchiving` (try/finally) bloqueia scraping, download de fotos e geração de PDFs (tanto `/api/gerar` quanto `/api/pdf/gerar`). Flag `isScrapingRunning` no `scraper.js` previne duplo scraping e estados zumbis.
- **Hard-Delete de Fotos**: Se `rmSync` falhar ao excluir fisicamente as fotos, a operação retorna `success: false` com mensagem de erro clara para a UI, exigindo remoção manual pelo operador.
- **Crash Recovery**: No boot (`initDatabase`), varredura **síncrona** de pastas `fotos_temp_delete_*`. Se a pasta tem marcador `.archive_committed` → lixo pós-commit (apagar). Se não tem marcador e `fotos/` sumiu → crash pré-commit (restaurar fotos).
- **Autenticação**: Header `x-admin-key` com valor de `process.env.ADMIN_SECRET` (fallback hardcoded para Beta local).
- **Acessibilidade**: Modal com `role="dialog"`, `aria-modal`, Focus Management e tecla ESC.
- **Decisões Diferidas**: Autenticação robusta (sem chave em plain-text no front-end), rollback metadata em moves de PDF e `copyFileSync` in-place fallback — documentados no ADR como backlog futuro/overengineering aceito.
- **Risco Residual Aceito**: Micro-janela de crash (~1ms) entre `saveDb()` e gravação do `.archive_committed` — probabilidade infinitesimal, mitigação manual.
- **Ref**: [PIC-3](ADR/PIC-3.md)

---

## 4. Guardrails de Desenvolvimento

> **Ref**: [PIC-1](ADR/PIC-1.md) — Decisões D3, D6

Estas regras são **obrigatórias** para todo desenvolvedor e agente de IA que trabalhe no projeto Picasso.

### 4.1 Conventional Commits (Obrigatório)

Todo commit deve seguir o formato: `<type>(<scope>): <description>`

| Tipo | Significado | Gera bump? |
|------|-------------|------------|
| `feat` | Nova funcionalidade | ✅ Minor |
| `fix` | Correção de bug | ✅ Patch |
| `docs` | Documentação | ❌ |
| `style` | Formatação | ❌ |
| `refactor` | Refatoração | ❌ |
| `perf` | Performance | ✅ Patch |
| `test` | Testes | ❌ |
| `chore` | Manutenção | ❌ |
| `ci` | CI/CD | ❌ |

- **Enforcement local**: `commitlint` + `husky` (pre-commit hook)
- **Enforcement remoto**: CI valida formato do commit

### 4.2 Documentação obrigatória por tarefa

1. **Antes de codar**: Criar ou atualizar o ADR em **`docs/ADR/ADR-PIC-<N>-<slug>.md`** (onde `<N>` é a chave numérica da issue no Linear) com contexto, decisão e especificações técnicas. *(Os arquivos legados `docs/ADR/PIC-*.md` da era GitHub Projects são congelados/somente leitura para evitar colisão de chaves — ex.: Linear `PIC-13` vs legado `docs/ADR/PIC-13.md`, Linear `PIC-28` vs legado `docs/ADR/PIC-28.md`.)*
2. **Após merge em develop**: Atualizar `docs/steering/memory.md` com as mudanças aplicadas
3. **Lack of specification**: Se um agente IA não encontra informação neste Steering Memory, trata-se de uma lacuna de especificação. O agente deve criar a especificação no ADR vigente e incluí-la aqui

### 4.3 Branches de trabalho

- Toda tarefa deve ser desenvolvida em uma branch `feature/PIC-####` criada a partir de `develop`
- Correções críticas de produção usam branches `hotfix/PIC-####`
- **Nunca commitar diretamente em `master`, `release` ou `develop`**

### 4.4 Movimentação de status

O desenvolvedor/agente é responsável por atualizar autonomamente o status da tarefa e a fila `Agent Queue` no **Linear** (time `Picasso` / `PIC`, projeto `picasso-id-v1`) via MCP `linear_linear` (`save_issue` / `save_comment`) conforme o card progride no ciclo de vida (ver seção 6).

### 4.5 Fluxo de Code Review Autônomo (`queue:reviewer` → `queue:pr-review`)

Quando uma Pull Request é submetida para `develop`, o **`reviewer-agent`** atua em duas etapas dentro de `In Progress`:

1. **Revisão Estática Local (`queue:reviewer`):** Valida `git diff`, aderência ao ADR (`docs/ADR/ADR-PIC-<N>-<slug>.md`), segurança/XSS/locks, Conventional Commits e GitFlow. Se reprovar, devolve para `queue:dev`; se aprovar, passa para `queue:pr-review`.
2. **Gate Assíncrono de PR (`queue:pr-review`):** Consulta na API do GitHub o estado da PR aberta para o **HEAD SHA atual** (`head.sha`). Se já mergeada em `develop`, move para `QA` + `queue:qa`. Se CI ou revisão do Copilot para o SHA atual estiverem ausentes/em execução (ou se já houver `✅ [PR Gate Approved (<short-sha>)]` aguardando merge humano), pula a issue sem bloquear as demais filas:
   - **Correção mandatória**: Se a CI falhar ou o Copilot apontar falhas reais (bugs lógicos, segurança, contradições), registra a triagem no Linear e devolve o card para `queue:dev` (mantendo `In Progress`).
   - **Overengineering / Escopo futuro**: Se a revisão sugerir arquiteturas complexas incompatíveis com o escopo atual (desktop/local) ou fora da tarefa, documenta no ADR vigente (Riscos Aceitos / Decisões Diferidas), abre uma issue em `Backlog` no **Linear** e responde na thread da PR.
3. **Resumo & Handoff:** Com CI verde e revisão concluída do Copilot para o SHA atual sem achados abertos, registra `✅ [PR Gate Approved (<short-sha>)]` no Linear aguardando merge em `develop`; após o merge efetivo, o card avança para `QA` + `queue:qa`.

---

## 5. Branching Model e Versionamento

> **Ref**: [PIC-1](ADR/PIC-1.md) — Decisões D1, D2, D5
> **Supercede**: [ADR-018 (Alpha Baseline)](ADR/ADR-ALPHA-BASELINE.md#adr-018)

### 5.1 Branches

```mermaid
gitGraph
    commit id: "v0.0.10 (alpha final)" tag: "v0.0.10"
    branch develop order: 1
    commit id: "sync"
    branch feature/PIC-1 order: 2
    commit id: "feat: versioning"
    checkout develop
    merge feature/PIC-1 id: "PR → develop" tag: "v0.1.0-dev.1"
    branch release order: 3
    commit id: "promote to UAT" tag: "v0.1.0-rc.1"
    checkout main
    merge release id: "promote to prod" tag: "v0.1.0"
    checkout develop
    merge main id: "merge-back"
```

| Branch | Propósito | Recebe PRs de | Publica? |
|--------|-----------|---------------|----------|
| `master` | Produção estável | `release`, `hotfix/*` | ✅ Release **latest** |
| `release` | UAT (testes de usuário) | `develop`, `hotfix/*` | ✅ Pre-release pública |
| `develop` | Integração dev | `feature/*`, `hotfix/*` | ✅ Draft release (invisível) |
| `feature/PIC-####` | Trabalho por tarefa | — | ❌ Apenas CI |
| `hotfix/PIC-####` | Correção crítica | — | ❌ Apenas CI |

### 5.2 Versionamento

Formato: `MAJOR.MINOR.PATCH[-sufixo.N]`

| Ambiente | Sufixo | Exemplo | Visibilidade |
|----------|--------|---------|--------------|
| Desenvolvimento | `-dev.N` | `0.2.0-dev.3` | Draft (somente devs) |
| UAT | `-rc.N` | `0.2.0-rc.1` | Pre-release (testers) |
| Produção | Nenhum | `0.2.0` | Latest (todos) |

### 5.3 CI/CD (GitHub Actions)

| Arquivo | Trigger | Função |
|---------|---------|--------|
| `ci.yml` | PRs para `develop`, `release`, `master` | Validação de build + check de branch de origem |
| `dev-release.yml` | Merge em `develop` | semantic-release → **Draft release** |
| `uat-release.yml` | Merge em `release` | semantic-release → **Pre-release** + merge-back → develop |
| `release.yml` | Merge em `master` | semantic-release → **Latest release** + merge-back → develop |
| `chatops.yml` | Comentário em PR | Auto-merge automático via comando `/aprovado` |

### 5.4 Changelog

O `CHANGELOG.md` na raiz do repositório é atualizado automaticamente pelo `semantic-release` a cada release. É a fonte única de verdade para "o que mudou em cada versão".

---

## 6. Ciclo de Vida das Tarefas

> **Ref**: [PIC-1](ADR/PIC-1.md) — Decisão D6 (atualizado em 2026-12-13 para governança **Linear: Status + `Agent Queue`**)

### 6.1 Fluxo de Status e Filas (Status + `Agent Queue`)

O Linear separa **Status (onde a entrega está no ciclo de produto)** do grupo exclusivo *single-select* **`Agent Queue` (qual agente está com o bastão)**. Checkpoints humanos (`Backlog` e `UAT`) não possuem label `queue:*`, impedindo atuação autônoma sem aval humano.

```mermaid
flowchart LR
    subgraph Upstream
        BL["Backlog (Checkpoint Humano — sem queue:*)"] --> RF["Refining (queue:discovery → queue:tech-lead → queue:design)"]
        RF --> TD["Todo (queue:dev / queue:design)"]
    end

    subgraph Downstream
        TD --> IP["In Progress (queue:dev ↔ queue:reviewer → queue:pr-review)"]
        IP --> QA["QA (queue:qa)"]
        QA --> UAT["UAT (Checkpoint Humano — sem queue:*)"]
        UAT --> DN["Done (Produção — queue:* limpa)"]
    end
```

### 6.2 Definição de Status e Filas

| Status (Board) | Categoria Linear | O que acontece aqui | Entrada | Saída |
|---|---|---|---|---|
| **Backlog** | *Backlog* | Demanda recém-criada ou aguardando priorização humana (**sem `queue:*`**) | Issue aberta no Linear | Humano move para `Refining` + `queue:discovery` |
| **Refining** | *Backlog* | Refinamento de produto (Celestial/PM/Arq), ADR `docs/ADR/ADR-PIC-<N>-<slug>.md`, plano de testes e spec UI | Priorizada pelo humano | Escopo, ADR e plano aprovados pelo humano (DoR OK) |
| **Todo** | *Unstarted* | Tarefa refinada e aprovada pelo humano, pronta para execução (DoR OK) | Aprovação humana do ADR e plano | Branch `feature/PIC-<N>-<slug>` criada |
| **In Progress** | *Started* | Implementação, PR para `develop`, revisão estática (`queue:dev` ↔ `queue:reviewer`) e gate assíncrono CI/Copilot (`queue:pr-review`) | Início do dev | PR aprovada e mergeada em `develop` |
| **QA** | *Started* | Validação em `develop` (draft release) conforme plano de testes (`queue:qa`) | Merge em `develop` | Aprovada no QA e promovida para `release` |
| **UAT** | *Started* | Homologação na branch `release` (`-rc.N`) pela diretora/usuário (**sem `queue:*`**) | PR `develop` → `release` merged | Aprovação humana da homologação |
| **Done** | *Completed* | Publicada em Produção (`master` / release `latest`, **sem `queue:*`**) | PR `release` → `master` merged | — (estado terminal) |

#### Filas da esteira (`Agent Queue` — *single-select* no Linear)

| Label | Papel Responsável | Regra de Operação / Handoff |
|---|---|---|
| `queue:discovery` | **Celestial + PM + Arquiteto** | Orquestra perguntas de produto/arquitetura. **Regra Anti-Loop:** comentários do Celestial começam com `🤖 [Celestial`; após postar, exige novo **comentário humano** posterior antes de reexecutar. |
| `queue:tech-lead` | **Tech Lead** | Cria/atualiza o ADR `docs/ADR/ADR-PIC-<N>-<slug>.md` e o plano de testes em `Refining` e submete ao **Checkpoint Humano #1** (**Regra Anti-Loop:** comentários começam com `🤖 [Tech Lead`, exigindo novo **comentário humano** posterior); **somente após aprovação humana do ADR e do plano (DoR OK)** encaminha para `Todo` + `queue:design` ou `queue:dev`. |
| `queue:design` | **Product Designer** | Especifica UX/UI, estados visuais e templates HTML/PDF antes da implementação front-end. |
| `queue:dev` | **Dev** | Implementa na branch `feature/PIC-X`, abre PR para `develop` e passa para `queue:reviewer`. |
| `queue:reviewer` | **Code Reviewer** | Executa inspeção estática local; devolve para `queue:dev` ou aprova passando para `queue:pr-review`. |
| `queue:pr-review` | **Code Reviewer (PR Gate)** | Verifica assincronamente na PR a CI e revisão do Copilot para o **HEAD SHA atual** (se pendentes ou já aprovado no SHA atual aguardando merge, pula sem bloquear outras filas); devolve falhas para `queue:dev`, arquiva *overengineering* no ADR/Backlog, registra `✅ [PR Gate Approved (<short-sha>)]` ou move para `QA` + `queue:qa` após o merge efetivo. |
| `queue:qa` | **QA Engineer** | Valida plano de testes em `develop`; devolve para `In Progress` + `queue:dev` (ou abre `Bug`) se falhar; se passar, remove `queue:qa` e promove para `UAT` somente após o merge efetivo da PR `develop` → `release`. |

> **Pull System (Worker Dispatcher / Automação):** Quando operado por automação periódica (local ou GCP), o Dispatcher prioriza da etapa mais próxima de `Done` para o início: `queue:qa` → `queue:pr-review` → `queue:reviewer` → `queue:dev` → `queue:design` → `queue:tech-lead` → `queue:discovery` (elegível). Ver `.agents/AGENTS.md`.

### 6.3 Views no Linear

| View | Status visíveis | Propósito |
|---|---|---|
| **Upstream** | `Backlog`, `Refining`, `Todo` | Planejamento e Refinamento |
| **Downstream** | `Todo`, `In Progress`, `QA`, `UAT`, `Done` | Execução, Homologação e Entrega |

### 6.4 Registro Histórico: `Done` vs `Completed` (GitHub Projects)

No fluxo legado do **GitHub Projects** (definido originalmente no [PIC-1](ADR/PIC-1.md)), o Downstream possuía dois estágios finais distintos: **`Done`** (aprovado em UAT, aguardando publicação em produção) e **`Completed`** (já lançado na release `latest` da `master`). Na migração para o **Linear** (Beta `v0.2.0` rumo à `v1.0.0`), simplificamos o board concentrando a pré-produção em **`UAT`** e usando **`Done`** diretamente após a publicação em `master`. Caso no futuro o projeto acumule lotes aprovados aguardando janela de deploy ou liberação gradual, essa separação pode ser reintroduzida.

---

## 7. Fluxo de Desenvolvimento

Visão unificada do ciclo completo de uma tarefa, do inception à produção:

```mermaid
flowchart TD
    A["Issue criada no Linear"] -->|Backlog| B["Triagem humana"]
    B -->|Refining + queue:discovery| C["Celestial + PM + Arquiteto refinam escopo"]
    C -->|Refining + queue:tech-lead| D["Tech Lead: ADR docs/ADR/ADR-PIC-N-slug.md + Plano de Testes"]
    D -->|Checkpoint Humano #1: ADR e plano aprovados — DoR OK| E["Todo + queue:dev / queue:design"]
    E --> F["Criar branch feature/PIC-N-slug a partir de develop"]
    F -->|In Progress + queue:dev| G["Desenvolver seguindo ADR"]
    G --> H["Abrir PR feature → develop + queue:reviewer"]
    H -->|"Revisão local + Gate assíncrono (queue:pr-review)"| I["CI + Triagem Copilot Code Review"]
    I -->|Aprovado → Merge develop| J["Draft release gerada + Atualizar Steering Memory"]
    J -->|QA + queue:qa| K["QA valida plano de testes"]
    K -->|UAT sem queue:*| L["PR develop → release (Pre-release -rc.N)"]
    L -->|Checkpoint Humano #2| M["Diretora/Usuário aprova homologação"]
    M -->|PR release → master| N["Done (Latest release publicada + merge-back → develop)"]
```

---

## 8. Registro de Decisões Ativas

> **Nota de nomenclatura:** Os arquivos `PIC-*.md` listados abaixo são **ADRs legados da era GitHub Projects (congelados)**. Novos ADRs vinculados a issues do Linear seguem obrigatoriamente o padrão `docs/ADR/ADR-PIC-<N>-<slug>.md`.

| Chave | Título | Status | ADR |
|-------|--------|--------|-----|
| PIC-1 | Versionamento, Branching e CI/CD | ✅ Aceito | [PIC-1.md](ADR/PIC-1.md) |
| PIC-13| Refatorar Motor de Espera Reativa (Eventos) | ✅ Aceito | [PIC-13.md](ADR/PIC-13.md) |
| PIC-2 | Configurações Multi-escola | ✅ Aceito | [PIC-2.md](ADR/PIC-2.md) |
| PIC-28| Mitigação de XSS e Validação | ✅ Aceito | [PIC-28.md](ADR/PIC-28.md) |
| PIC-3 | Arquivamento de Dados (LGPD) | ✅ Aceito | [PIC-3.md](ADR/PIC-3.md) |
| PIC-33 | Falha na automação ChatOps (`/aprovado`) | ✅ Aceito | [PIC-33.md](ADR/PIC-33.md) |
| PIC-107| Restauração da Espera Reativa (Anti-Hang SSRS) | ✅ Aceito | [PIC-107.md](ADR/PIC-107.md) |
| PIC-114| Visibilidade Condicional da Janela do Scraper | ✅ Aceito | [PIC-114.md](ADR/PIC-114.md) |

### Backlog de decisões futuras

> **Fonte da verdade:** O backlog vivo do projeto é gerenciado no **Linear** (time `Picasso` / `PIC`, projeto `picasso-id-v1`).

| Chave Linear | Título | Status | Ref. GitHub |
|---|---|---|---|
| PIC-11 | Redesign do Layout das Carteirinhas (Orientação Paisagem V2) | 🔮 Backlog | [#9](https://github.com/normaii/picasso/issues/9) |
| PIC-12 | Update Checker Passivo — Notificação de nova versão | 🔮 Backlog | [#10](https://github.com/normaii/picasso/issues/10) |
| PIC-13 | Interface Amigável de Importação — Barra de progresso | 🔮 Backlog | [#11](https://github.com/normaii/picasso/issues/11) |
| PIC-14 | Persistência Criptografada de Sessão e Renovação Transparente | 🔮 Backlog | [#12](https://github.com/normaii/picasso/issues/12) |
| PIC-15 | Painel de Versão e Canais de Atualização na Tela de Configurações | 🔮 Backlog | [#13](https://github.com/normaii/picasso/issues/13) |

### Histórico Alpha (Congelado)

Todas as decisões da fase Alpha (ADR-001 a ADR-020) estão documentadas no [ADR-ALPHA-BASELINE.md](ADR/ADR-ALPHA-BASELINE.md).

---

## Changelog do Steering Memory

| Data | Alteração |
|------|-----------|
| 2026-12-13 | PIC-29: Implantada esteira de agentes em `.agents/AGENTS.md` + 8 skills em `.agents/skills/` e adicionada a fila assíncrona `queue:pr-review` para verificação de CI + Copilot Code Review nas PRs (com anti-loop em `queue:discovery` e `queue:tech-lead`). |
| 2026-12-13 | PIC-28: Governança oficializada para **Linear** (`Picasso` / `PIC`, Views `Upstream`/`Downstream`) com modelo híbrido **Status + `Agent Queue`**, papéis de Celestial/Reviewer, checkpoints humanos em `Backlog`/`UAT`, padrão sem colisão para novos ADRs (`docs/ADR/ADR-PIC-<N>-<slug>.md`) e registro histórico de `Done` vs `Completed`. |
| 2026-10-06 | PIC-114: Visibilidade da BrowserWindow do Scraper e DevTools tornada condicional ao ambiente de desenvolvimento (`process.env.NODE_ENV === 'development'`). Em produção, a janela opera 100% invisível (`show: false`). |
| 2026-09-29 | PIC-107: Resolvido travamento silencioso (hang) causado por Full Postback do SSRS ao clicar em "View Report", que gerava Promessas órfãs. A injeção de \`Promise\` no Chromium foi totalmente substituída por um polling reativo puro rodando isolado no Node.js. |
| 2026-09-25 | PIC-13 Finalizado: ADR atualizado com a arquitetura completa de Reatividade e mitigação de Stale Data nos Dropdowns. Seção 3.2 atualizada. |
| 2026-09-25 | PIC-3 V10: saveDb() Windows-safe (fallback copy+unlink), guard isArchiving na rota real `/api/pdf/gerar`, rmSync falha retorna success:false, ADR e Memory atualizados. |
| 2026-09-25 | PIC-3: Adicionada seção 3.6 (Módulo de Arquivamento e Expurgo LGPD). ADR atualizado com decisões de confiabilidade (V6-V9) e backlog diferido. |
| 2026-09-22 | PIC-13: Adicionada decisão técnica de Scraper Reativo ao Backlog e criação do plano de QA para Throttling de rede. |
| 2026-09-22 | PIC-28: Mitigação de XSS, Sanitização e Defense in Depth no Gerador de PDF. |
| 2026-09-21 | PIC-2: Módulo de Armazenamento atualizado para incluir objeto `configuracoes`. Registro de decisões atualizado. |
| 2026-09-19 | PIC-1: Adicionadas seções 4 (Guardrails), reescrita seções 5 (Branching/Versioning), 6 (Ciclo de Vida), 7 (Fluxo de Dev) e 8 (Registro com backlog completo). |
| 2026-09-17 | Criação do documento. Consolidação de todos os módulos a partir do ADR Alpha Baseline (v0.0.10). |
