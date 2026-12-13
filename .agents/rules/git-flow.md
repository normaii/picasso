# Regras de Repositório (Git Flow & Conventional Commits)

**Estas regras DEVEM ser seguidas estritamente em todas as interações neste repositório.**

## 1. Branching Model (Obrigatório)
- **NUNCA** faça commits diretamente nas branches `master`, `release` ou `develop`.
- **SEMPRE** crie uma branch a partir da `develop` para trabalhar em uma issue.
- O formato do nome da branch deve ser: `feature/PIC-<numero>-<descricao-curta>` (ou `hotfix/PIC-<numero>-<descricao-curta>` para correções críticas), onde `PIC-<numero>` referencia a issue correspondente no **Linear** (time `Picasso` / `PIC`).
- Ao criar um Pull Request de desenvolvimento, a branch de destino (base) **DEVE SER OBRIGATORIAMENTE** a `develop`. PRs de promoção seguem os fluxos `develop` → `release` (homologação UAT) e `release` → `master` (produção), com exceção de `hotfix/*`, que pode ter como destino `release` ou `master` conforme o ambiente alvo, além do retorno para `develop`.

## 2. Conventional Commits (Obrigatório)
- Todos os commits devem seguir a especificação de Conventional Commits.
- Formato: `<tipo>(<escopo>): <mensagem em português>`.
- Tipos válidos: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `chore`, `ci`.
- O escopo deve conter a tag da issue (ex: `PIC-2`).
- Exemplo válido: `feat(PIC-2): parametrizacao do nome da escola`.

## 3. Pull Requests
- **PRs de desenvolvimento** (`feature/*` ou `hotfix/*` → `develop`) criadas via terminal (ex: `gh pr create`) devem incluir explicitamente `--base develop`, pois o GitHub assume `master` como padrão e a CI barrará a PR.
- **PRs de promoção** devem usar explicitamente a base do estágio de destino: `develop` → `--base release` (UAT), `release` → `--base master` (produção), e `hotfix/*` conforme o ambiente alvo (`--base release` ou `--base master`, além do retorno para `develop`).
- Enriqueça a descrição da PR detalhando as alterações e citando a Issue relacionada no Linear (`PIC-<numero>`).

## 4. Documentação Pública (README)
- SEMPRE revise o `README.md` após concluir uma implementação.
- Verifique se as alterações arquiteturais ou de interface criaram a necessidade de atualizar instruções, pré-requisitos ou comandos.
- O README é a porta de entrada do usuário final; nunca deixe a documentação ficar obsoleta em relação ao código.

## 5. Ciclo de Vida da Tarefa (Linear: Status + Agent Queue)
A gestão de demandas do projeto opera no **Linear** (Workspace `xDFac`, Time `Picasso` / `PIC`, projeto `picasso-id-v1`) via MCP `linear_linear`, combinando **Status (onde a entrega está no ciclo do produto)** com o grupo exclusivo de labels **`Agent Queue` (qual agente está com o bastão)**:

### 5.1 Status (Colunas do Board)
- **Backlog**: Tarefa recém-criada ou aguardando priorização humana (**checkpoint humano** — sem label `queue:*`).
- **Refining**: Refinamento de produto, arquitetura e criação do ADR (`docs/ADR/ADR-PIC-<N>-<slug>.md`) + plano de testes (`queue:discovery` [Celestial + PM/Arq com regra anti-loop `🤖 [Celestial`] → `queue:tech-lead` → `queue:design`). Os arquivos legados `docs/ADR/PIC-*.md` (era GitHub Projects) são congelados/somente leitura e nunca devem ser sobrescritos por novas chaves do Linear.
- **Todo**: Escopo, ADR e plano de testes aprovados pelo usuário humano (**Checkpoint Humano #1 — DoR OK**), pronta para puxar (`queue:dev` ou `queue:design`).
- **In Progress**: Execução ativa na branch `feature/PIC-<N>-...` e loop de revisão (`queue:dev` ↔ `queue:reviewer` → `queue:pr-review`, gate assíncrono de CI + triagem do Copilot Code Review na PR). **NOTA**: A tarefa permanece em `In Progress` durante PR aberta e rodadas de ajuste.
- **QA**: **SOMENTE** após a PR ser mergeada na branch `develop` (draft release), em validação do plano de testes (`queue:qa`).
- **UAT**: Promovida para a branch `release` (`-rc.N`), aguardando homologação humana da diretora/usuário (**checkpoint humano** — **sem** label `queue:*`).
- **Done**: Aprovada e publicada em produção (`master`, release `latest`) — limpar `Agent Queue`.

### 5.2 Autonomia via MCP (`linear_linear`)
Os agentes têm autonomia e responsabilidade para atualizar `state`, trocar a label de `Agent Queue` (`save_issue`) e registrar comentários de progresso, relatórios de review/QA e URLs de PR (`save_comment`) diretamente no Linear a cada passagem de bastão. Caso o acesso MCP esteja indisponível no ambiente, o agente deve informar explicitamente ao usuário o status e fila esperados.

## 6. Consulta Rápida
Se tiver dúvidas sobre o processo completo (como draft releases e rc), consulte `docs/ADR/PIC-1.md`, `docs/steering/memory.md` e `.agents/AGENTS.md`.


