# Spec 05 — Projetos de TI em Folhas de Revista, Card Curvilíneo e Pop-up Triplo Condicional (F11, F12, F13)

- **Feature ID:** `05-projetos-revista-e-tri-popup`
- **Branch de código:** `feat/05-projetos-revista-e-tri-popup`
- **Funcionalidades do Catálogo:** **F11** (`ProjectSquircleCard`), **F12** (`ClickGatedTriPopup`), **F13** (`ScrollToDismissPopups`), integradas ao **F10** (`SplitViewContinuousScrub`)
- **Skills Aplicadas:** Skill 01 (folhas de revista individuais e tela dividida), Skill 02 (`Framer Motion` + `AnimatePresence` + `useReducedMotion`), Skill 03 (`ClickGatedTriPopup` com visibilidade `>= 95%`, 3 pop-ups padronizados com stagger 40–50ms e recolhimento ao rolar > `10px`), Skill 04 (Design System + Apple P&B `strokeWidth={1.5}`)
- **Status:** Aguardando aprovação da proprietária

---

## 1. Objetivo

Implementar a **Tela 03 — Projetos de TI** apresentando os 5 projetos aprovados (`Susana`, `Estação Meteorológica`, `meu primeiro RAG`, `LANDING PAGE VIDRAÇARIA` e `CULTIVA`) em **5 folhas individuais de revista**, com:
1. **F11 (`ProjectSquircleCard`):** Card quadrado de bordas curvilíneas (`aspect-square rounded-[24px]`) acompanhado pelos 4 blocos editoriais (*Problema*, *Onde atuei*, *Dificuldades*, *Como foi resolvido*) — incluindo o comparativo lado a lado da Opção B no Projeto 03 (`meu primeiro RAG`);
2. **F12 (`ClickGatedTriPopup`):** Máquina de estados com **gate de visibilidade 100%** (`visibilityRatio >= 0.95` no desktop): clicar no card só dispara os **exatamente 3 pop-ups simultâneos** quando o projeto estiver totalmente aberto (sem tela dividida);
3. **F13 (`ScrollToDismissPopups`):** Qualquer movimento de scroll superior a **`10px`** recolhe imediatamente os 3 pop-ups abertos via `<AnimatePresence>` sem travar o scroll do usuário.

---

## 2. Requisitos Funcionais e Técnicos

### RF-05.1 — 5 Folhas Individuais de Revista (Continuidade de F09/F10)
- A seção `03-projetos` utiliza `widthMode="auto"` no `MagazinePage` para acomodar as **5 folhas consecutivas** de `100vw` (desktop `>= 768px`) / blocos verticais (mobile `< 768px`).
- Cada folha de projeto aplica divisória e sombra sutil de dobra lateral à esquerda (`md:border-l md:shadow-[-18px_0_44px_rgba(20,20,19,0.055)]`), preservando a experiência de **tela dividida contínua** (`F10`) ao avançar ou recuar entre projetos.

### RF-05.2 — Card Curvilíneo & Detalhes Editoriais (`F11`)
- Renderizar para cada um dos 5 projetos de `portfolioData.projects`:
  - **Card Quadrado Curvilíneo (`ProjectSquircleCard`):** `aspect-square rounded-[24px]`, superfície `--surface-card`, borda `--border-subtle`, exibindo índice (`01 / 05` .. `05 / 05`), nome do projeto, resumo curto e indicação visual minimalista de interatividade (ícone Apple P&B `Plus` / `Maximize2`, `strokeWidth={1.5}`, `#141413`).
  - **Painel Editorial ao lado do card:** Exibe estritamente os 4 campos consolidados:
    1. **Problema**
    2. **Onde atuei**
    3. **Dificuldades**
    4. **Como foi resolvido**
  - **Projeto 03 (`meu primeiro RAG`):** Exibe o comparativo lado a lado (Opção B aprovada) dentro da área de solução:
    - Pergunta: `"Qual é o nome da capivara do rei de Atlântida e o que ela come?"`
    - Bloco 1 — **Com contexto (RAG):** `"Jurema, e o prato favorito dela é lasanha de cogumelos."`
    - Bloco 2 — **Sem contexto (LLM puro):** `"Não existe uma capivara oficial na história do Rei de Atlântida..."`

### RF-05.3 — Máquina de Estados de Visibilidade 100% & Pop-up Triplo (`F12`)
- **Cálculo contínuo de `activeFullProjectId`:**
  - Ouvir `subscribeScroll` do `ScrollEngineContext` (e `resize`) para medir o `getBoundingClientRect()` de cada folha de projeto em relação à viewport horizontal (`[0, window.innerWidth]`).
  - Calcular `visibilityRatio = visibleHorizontalWidth / rect.width`.
  - Somente um projeto com **`visibilityRatio >= 0.95`** define `activeFullProjectId = project.id`. Se nenhum projeto atingir `>= 0.95` (tela dividida), `activeFullProjectId = null`.
  - Em mobile (`< 768px`), o clique/toque no card permanece liberado naturalmente ao tocar no projeto visível.
- **Gate de Clique:**
  - Em desktop (`>= 768px`), clicar no card quadrado só abre os pop-ups se `project.id === activeFullProjectId`. Quando bloqueado (`visibilityRatio < 0.95`), o clique não dispara pop-ups e o estado visual permanece discretamente inativo (`aria-disabled="true"`).
- **Exatamente 3 Pop-ups Simultâneos (`z-30`):**
  - Renderizados em camada fixa `z-30` (`pointer-events-none` no container para **nunca bloquear o scroll**; `pointer-events-auto` apenas nos 3 cards de pop-up).
  - Emergem simultaneamente com **stagger de `45ms`** (`delay: index * 0.045`) e física `MORPH_SPRING` (degradando para crossfade limpo quando `useReducedMotion()` for verdadeiro).
  - Suportam os 3 tipos oficiais de `PopupItem`:
    1. `kind: "image"` — exibe foto/print real com legenda (`Susana` sempre com `S` e um `N`; para `Estação Meteorológica` com `isIllustration: true`, exibe os logos oficiais de Terraform e Docker limpos sem adições pessoais; para `meu primeiro RAG`, exibe os 2 prints do notebook; para `CULTIVA`, exibe os 2 diagramas oficiais);
    2. `kind: "backlog"` — card editorial minimalista de backlog para os prints 1 e 2 da `LANDING PAGE VIDRAÇARIA`;
    3. `kind: "link"` — card de ação externa com `ArrowUpRight` (`strokeWidth={1.5}`, `#141413`) abrindo em nova aba com `rel="noopener noreferrer"`.
  - Botão discreto de fechar (`X`, `strokeWidth={1.5}`) e suporte à tecla `Escape`.

### RF-05.4 — Recolhimento Automático no Scroll (`F13`)
- Ao abrir os 3 pop-ups (`setOpenProjectId(project.id)`), registrar o `scrollY` inicial (`openedAtScrollY`).
- Via `subscribeScroll`, qualquer deslocamento `Math.abs(currentScrollY - openedAtScrollY) > 10` chama imediatamente `setOpenProjectId(null)`, animando a saída via `<AnimatePresence>` sem impedir nem atrasar o scroll da página.

---

## 3. Fora de Escopo desta Branch

- Tela 04 (Quem Sou Eu em colunas + Dual-Foto) e Tela 05 (Frase Estática com pinning dedicado) — Feature 06
- Tela 06 (Interesses Pessoais) e Tela 07 (WORK / Contatos) — Feature 07

---

## 4. Critérios de Aceite Verificáveis

- [ ] `npm run lint`, `npx tsc --noEmit` e `npm run build` passam com **0 erros**.
- [ ] Todos os 5 projetos renderizam em folhas individuais de revista permitindo parada estável em **tela dividida** entre dois projetos.
- [ ] Cada projeto exibe o `ProjectSquircleCard` (`aspect-square rounded-[24px]`) e os 4 blocos oficiais (*Problema*, *Onde atuei*, *Dificuldades*, *Como foi resolvido*), com o comparativo lado a lado presente no Projeto 03 (`meu primeiro RAG`).
- [ ] Em desktop, o clique no card fica bloqueado enquanto o projeto estiver em tela dividida (`visibilityRatio < 0.95`) e funciona somente quando `visibilityRatio >= 0.95`.
- [ ] Todo projeto aberto exibe **exatamente 3 pop-ups simultâneos** em `z-30` com stagger de `45ms` e mola calibrada, respeitando `useReducedMotion()`.
- [ ] Rolar mais de `10px` com os pop-ups abertos recolhe-os imediatamente via `<AnimatePresence>` sem travar o scroll.
- [ ] A grafia **Susana** (S e um N), os logos limpos de Terraform/Docker, os 2 prints do notebook RAG, o backlog da Vidraçaria e a Documentação do CULTIVA correspondem 100% a `DADOS_CONSOLIDADOS.md`.
