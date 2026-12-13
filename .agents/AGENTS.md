# Diretrizes de Trabalho do Picasso (Esteira de Agentes xDFactory)

Este repositório utiliza uma esteira de múltiplos agentes especializados integrada ao **Linear** (`Picasso` / `PIC`, projeto `picasso-id-v1`) e ao **GitHub** (GitFlow + `semantic-release`).
Leitura obrigatória antes de qualquer atuação: `docs/steering/memory.md` e `.agents/rules/git-flow.md`.

## 1. Visão Geral & Stack
* **Objetivo:** Aplicação desktop offline (**Electron**) para geração automatizada de carteirinhas estudantis a partir de dados raspados do portal **Conexão Educação** (SEEDUC-RJ).
* **Stack:** Electron + Vanilla JS (`public/`) + Express (`src/api/routes.js`) + JSON DB (`src/db/database.js`) + Scraper SEEDUC-RJ (`src/scraper/scraper.js` AdD e `src/scraper/photoFetcher.js` CdF) + PDF Generator (`src/generator/pdfGenerator.js` GdI com templates HTML/A4) + Expurgo LGPD (`PIC-3`).

## 2. Pilares de Engenharia
1. **Simplicidade Pragmática Desktop Offline (KISS & YAGNI):** Evitar *overengineering* SaaS/multi-tenant incompatível com uma aplicação local monoposto (1 máquina, 1 escola). Decisões diferidas para futura nuvem devem ser registradas em ADR e no `Backlog` do Linear.
2. **Segurança Local & LGPD:** Sanitização obrigatória contra HTML/XSS nos dados injetados em PDFs, validação estrita de inputs na API (`src/api/routes.js`), proteção de chaves locais e cumprimento rigoroso do ciclo de soft-delete (DB/PDFs) e hard-delete (fotos) com recuperação crash-safe.
3. **Resiliência de Scraping (SEEDUC/SSRS):** Aguardar DOM via polling reativo no Node.js tolerante a Full Postbacks do SSRS/ASP.NET, com timeouts estritos, liberação garantida de locks (`isScrapingRunning`, `isArchiving`) e proteção contra *Stale Data* em dropdowns.
4. **GitFlow Estrito & Conventional Commits:**
   * Branches de trabalho `feature/PIC-<N>-<slug>` ou `hotfix/PIC-<N>-<slug>` a partir de `develop` (nunca commitar direto em `develop`, `release` ou `master`).
   * Commits validados por `commitlint` + `husky`: `<tipo>(PIC-<N>): <mensagem em português>`.
   * PRs: dev (`feature/*`, `hotfix/*` → `--base develop`), UAT (`develop` → `--base release`), produção (`release` → `--base master`).
5. **ADRs Sem Colisão:** Novos ADRs seguem obrigatoriamente **`docs/ADR/ADR-PIC-<N>-<slug>.md`**. Os arquivos legados `docs/ADR/PIC-*.md` (era GitHub Projects) são congelados como somente leitura e nunca devem ser sobrescritos.

## 3. Esteira Linear (`PIC`) — Status + `Agent Queue`

```mermaid
flowchart LR
    Diogo(["Diogo (Linear / Slack / Chat)"]) --> BL["Backlog (Checkpoint — sem queue:*)"]
    BL --> RF["Refining: Celestial + PM/Arq (queue:discovery)"]
    RF --> TL["Refining: Tech Lead ADR/Plano (queue:tech-lead)"]
    TL -- "Checkpoint Humano #1 (DoR OK)" --> TD["Todo (queue:design → queue:dev)"]
    TD --> IP["In Progress: Dev (queue:dev)"]
    IP --> RV["In Progress: Reviewer (queue:reviewer)"]
    RV -- "Ajustes" --> IP
    RV -- "PR aberta" --> PRG["In Progress: PR Gate (queue:pr-review)"]
    PRG -- "CI/Copilot falhou" --> IP
    PRG -- "Merge → develop" --> QA["QA (queue:qa)"]
    QA -- "Bug" --> IP
    QA -- "PR develop→release" --> UAT["UAT (Checkpoint Humano #2 — sem queue:*)"]
    UAT -- "PR release→master" --> Done(["Done (Produção v0.x.y)"])
```

* **`queue:discovery` (`Refining`):** Celestial recebe a demanda e consulta PM, Arquiteto e Designer. Regra anti-loop: comentários do Celestial iniciam com `🤖 [Celestial` e aguardam novo comentário humano.
* **`queue:tech-lead` (`Refining`):** Tech Lead cria/atualiza `docs/ADR/ADR-PIC-<N>-<slug>.md` e o plano de testes (`docs/QA/`), submetendo ao **Checkpoint Humano #1**. Somente após aprovação humana move para `Todo` (`queue:design` ou `queue:dev`).
* **`queue:design` (`Todo`):** Product Designer especifica layout, UX para diretores, acessibilidade/foco e templates HTML/CSS antes do dev.
* **`queue:dev` (`Todo` → `In Progress`):** Dev implementa em branch `feature/PIC-<N>-<slug>`, revisa `README.md`, abre PR para `develop` e passa para `queue:reviewer`.
* **`queue:reviewer` (`In Progress`):** Code Reviewer executa inspeção estática local; reprova (`queue:dev`) ou aprova e passa para `queue:pr-review`.
* **`queue:pr-review` (`In Progress`):** Gate assíncrono na PR aberta: checa o `head.sha` atual da PR na API do GitHub. Se já mergeada em `develop` → move para `QA` + `queue:qa`; se CI ou revisão do Copilot para o **SHA atual** estiverem ausentes/em execução, ou se já existir aprovação registrada para o SHA atual aguardando merge → pula esta issue sem bloquear as demais filas; se houver falha/achado válido → `queue:dev`; se *overengineering* → ADR + issue em `Backlog` + resolve/responde thread; se CI verde + revisão do Copilot concluída no SHA atual sem pendências → registra `✅ [PR Gate Approved (<short-sha>)]` aguardando merge em `develop`.
* **`queue:qa` (`QA`):** Executado após merge em `develop`; valida plano de testes e DoD; se falhar → `In Progress` + `queue:dev` (ou abre `Bug`); se passar → registra `🟢 [QA Passed]` removendo `queue:qa`, e move para **`UAT`** (limpando `queue:*` no **Checkpoint Humano #2**) **somente após confirmar o merge efetivo da PR `develop` → `release`**.

### 3.3 Protocolo do Worker Dispatcher (`Picasso Pipeline Dispatcher`)
1. **Fast-Check no Linear (Economia de Tokens):** Chamar `linear_linear` → `list_issues` (`team: "PIC"`) filtrando issues com `queue:qa`, `queue:pr-review`, `queue:reviewer`, `queue:dev`, `queue:design`, `queue:tech-lead` ou `queue:discovery`.
2. **Regras Anti-Loop & Não-Bloqueio:**
   * `queue:discovery` e `queue:tech-lead`: elegível apenas na **primeira execução** (sem comentário anterior com prefixo `🤖 [Celestial` / `🤖 [Tech Lead`) **ou** quando houver um **comentário humano** (sem prefixos automáticos `🤖`, `✅`, `❌`, `🟢`, `🔴`, `🎨`, `🚀`) **posterior** ao último comentário do agente. Comentários de bots/integrações sem resposta humana posterior não reabrem o loop.
   * `queue:pr-review`: consultar apenas o estado da PR anexada na API do GitHub para o **HEAD SHA atual** (`head.sha`):
     * Se a PR já foi **mergeada em `develop`** → mover imediatamente para `QA` + `queue:qa`.
     * Se CI ou revisão do Copilot (`copilot-pull-request-reviewer[bot]`) para o **SHA atual** ainda estiverem ausentes/em execução, **ou** se já existir comentário `✅ [PR Gate Approved (<short-sha>)]` para o SHA atual aguardando merge humano → tratar a issue como **temporariamente inelegível** neste pulso (sem repetir comentário) e **continuar avaliando a próxima issue elegível** das demais filas.
3. **Saída Rápida:** Se **nenhuma** issue de nenhuma fila for elegível neste pulso, encerrar imediatamente em 1 linha sem ler arquivos do repositório.
4. **Pull System (1 issue por ciclo, do fim para o começo):**
   * `1º queue:qa` → `.agents/skills/qa-agent/SKILL.md`
   * `2º queue:pr-review` → `.agents/skills/reviewer-agent/SKILL.md`
   * `3º queue:reviewer` → `.agents/skills/reviewer-agent/SKILL.md`
   * `4º queue:dev` → `.agents/skills/dev-agent/SKILL.md`
   * `5º queue:design` → `.agents/skills/design-agent/SKILL.md`
   * `6º queue:tech-lead` → `.agents/skills/tech-lead-agent/SKILL.md`
   * `7º queue:discovery` *(elegível)* → `.agents/skills/celestial-agent/SKILL.md`
5. **Regra Crítica Unattended (Windows / GCP):**
   * **PROIBIDO usar `BypassSandbox: true` em `run_command`.**
   * **PROIBIDO subir servidores ou Electron ouvindo em portas TCP reais** em testes automatizados (evita bloqueios de AppContainer/Firewall); usar testes/validações em memória ou checks estáticos (`node --check`).
   * Caso `git commit` ou `git push` falhem por restrição do sandbox, nunca usar `BypassSandbox: true`: manter alterações no working tree, documentar na issue e sinalizar no comentário do Linear.

## 4. Documentação Viva
Toda alteração funcional ou arquitetural exige revisão do `README.md`, atualização de `docs/steering/memory.md` após merge em `develop` e registro de ADR em `docs/ADR/ADR-PIC-<N>-<slug>.md`.

## 5. Time de Agentes (`.agents/skills/`)
1. `celestial-agent` — Orquestrador & Guardião do `docs/steering/memory.md` (`queue:discovery`).
2. `pm-agent` — Discovery, UX para diretores, MVP e DoD BDD.
3. `architect-agent` — Arquitetura desktop Electron, Express/IPC, SEEDUC/SSRS e segurança LGPD/XSS.
4. `tech-lead-agent` — ADR `ADR-PIC-<N>-<slug>.md` e Plano de Testes (`queue:tech-lead`).
5. `design-agent` — UI/UX, acessibilidade e templates HTML/CSS A4 (`queue:design`).
6. `dev-agent` — Implementação, GitFlow e abertura de PR (`queue:dev`).
7. `reviewer-agent` — Revisão estática local (`queue:reviewer`) e gate assíncrono de PR (`queue:pr-review`).
8. `qa-agent` — Validação pós-merge em `develop` e passagem para `UAT` (`queue:qa`).

## 6. Política de Modelos & FinOps de Tokens (Multi-Bucket)
* **Balde Estratégico (Semanal — Protegido):** `gemini-4-argon-high` / `gemini-4-argon-medium` (**proibido em crons autônomos**; reservado para sessões interativas com o Diogo).
* **Balde Operacional A (~6h):** `gemini-3.8-flash-high` / `medium` (motor padrão do `Picasso Pipeline Dispatcher`, Dev e QA).
* **Balde Operacional B (~8h):** `claude-sonnet-5-5-high` / `medium`, `claude-opus-5-5-medium`, `gpt-oss-120b-medium` (Tech Lead, Reviewer e failover quando Balde A < 15%).
