# Spec 03 — Barra Lateral Auto-Ocultável, Relógio de Brasília, Salto Direto e Morphismo (F03, F04, F05, F06)

- **Feature ID:** `03-barra-lateral-e-navegacao`
- **Branch de código:** `feat/03-barra-lateral-e-navegacao`
- **Funcionalidades do Catálogo:** **F03** (`AutoHideSidebar`), **F04** (`BrasiliaLiveClock`), **F05** (`DirectAnchorJump`), **F06** (`SharedElementMorphism`)
- **Skills Aplicadas:** Skill 01 (Direct Anchor Jump), Skill 02 (`Framer Motion` `layout`/`layoutId`/`<LayoutGroup>` + `useReducedMotion`), Skill 04 (Relógio de Brasília sem hydration mismatch + ícones Apple P&B `strokeWidth={1.5}`)
- **Status:** Aguardando aprovação da proprietária

---

## 1. Objetivo

Implementar a camada de navegação inteligente em `z-50` inspirada em `rachelhow.com` e `designspells.com`:
1. **F03 (`AutoHideSidebar`):** Barra lateral editorial em 3 zonas que se recolhe automaticamente ao iniciar o scroll para liberar `100vw`, reaparecendo via botão compacto flutuante ou aproximação na borda esquerda (desktop);
2. **F04 (`BrasiliaLiveClock`):** Relógio ao vivo no fuso `America/Sao_Paulo` no topo da barra lateral, sem *hydration mismatch* no Next.js;
3. **F05 (`DirectAnchorJump`):** Links de salto direto na zona central permitindo teletransporte imediato para qualquer seção (`Baobá`, `Início`, `Projetos`, `Quem Sou Eu`, `Interesses`, `WORK`);
4. **F06 (`SharedElementMorphism`):** Sistema global de física de mola (`stiffness: 320, damping: 30, mass: 0.8`) e morphismo contínuo (`layout`, `layoutId`, `<LayoutGroup>`) na transformação barra lateral ↔ botão compacto, no indicador de seção ativa e nos links interativos, respeitando `prefers-reduced-motion`.

---

## 2. Requisitos Funcionais e Técnicos

### RF-03.1 — Física de Morphismo Global (`F06`)
- Criar módulo compartilhado `src/lib/motion.ts` definindo:
  - `MORPH_SPRING`: `{ type: "spring", stiffness: 320, damping: 30, mass: 0.8 }` (Skill 02 — elegante, sem efeito gelatina);
  - `REDUCED_TRANSITION`: `{ duration: 0.15, ease: "easeOut" }` para quando `useReducedMotion()` for verdadeiro.
- Envolver a barra lateral em `<LayoutGroup id="editorial-sidebar">` com `layoutId="sidebar-shell"` transformando fisicamente o painel expandido no botão compacto de menu (e vice-versa), além de `layoutId="sidebar-active-indicator"` deslizando continuamente entre a seção ativa e a próxima.

### RF-03.2 — Relógio Vivo de Brasília (`F04`)
- Criar componente `"use client"` `BrasiliaLiveClock.tsx`:
  - Formata a hora exclusivamente no cliente com `Intl.DateTimeFormat("pt-BR", { timeZone: "America/Sao_Paulo", hour: "2-digit", minute: "2-digit" })`.
  - Para evitar qualquer *hydration mismatch* no SSR do Next.js, inicializa o texto como `null` (exibindo `--:--` com `suppressHydrationWarning` / estado atualizado via `useEffect` após montagem) e atualiza a cada 15 segundos com `clearInterval` no cleanup.
  - Exibe etiqueta discreta: `Brasília · HH:MM` com ícone monolinear `Clock` (`strokeWidth={1.5}`, `#141413`).

### RF-03.3 — Barra Lateral em 3 Zonas + Auto-Hide (`F03`)
- Camada fixa em `z-50` (`VISAO_DE_PRODUTO.md` §6).
- **Zona 1 (Topo):** Monograma `HANNA NÓBREGA` + `<BrasiliaLiveClock />` + botão de recolher (`PanelLeftClose` ou `X`, `strokeWidth={1.5}`).
- **Zona 2 (Meio):** Lista de navegação com os itens com `showInSidebar: true` de `PORTFOLIO_SECTIONS` (`Baobá`, `Início`, `Projetos`, `Quem Sou Eu`, `Interesses`, `WORK`). O item correspondente a `activeSectionId` exibe pílula de destaque compartilhada (`layoutId="sidebar-active-indicator"`).
- **Zona 3 (Base):** Links externos das redes sociais reais (`GitHub`, `LinkedIn`, `Instagram`, `E-mail`) usando exclusivamente ícones `lucide-react` em `#141413`, `strokeWidth={1.5}`, sem cores extras.
- **Comportamento Auto-Hide:**
  - No topo da página (`isScrolled === false`, em desktop `>= 768px`), a barra lateral inicia visível e elegante à esquerda (sem obstruir o centro do Baobá).
  - Assim que o usuário inicia o scroll (`isScrolled === true`), a barra recolhe-se automaticamente com morphismo para um botão compacto flutuante no canto superior esquerdo (`Menu` icon + `HANNA` / `HH:MM` discreto).
  - Em desktop, passar o cursor sobre uma faixa sensível discreta na borda esquerda (`w-4`) ou clicar no botão compacto reabre a barra; voltar a rolar (> 30px de deslocamento após abertura manual) ou clicar fora / pressionar `Escape` a recolhe novamente.
  - Em mobile (`< 768px`), inicia recolhida como botão flutuante acessível ao toque no canto superior esquerdo, abrindo painel sobreposto com backdrop leve ao tocar.

### RF-03.4 — Teletransporte Direto (`F05`)
- Clicar em qualquer seção na Zona 2 chama `scrollToSection(section.id)` do `ScrollEngineContext` e fecha a gaveta se ela estava aberta em overlay/mobile.

---

## 3. Fora de Escopo desta Branch

- Home interativa com clique que cicla cores (Feature 04)
- Cards curvilíneos de projetos e pop-up triplo (Feature 05)
- Biografia em colunas, dual-foto e frase estática fixada (Feature 06)
- Galeria de interesses e seção WORK completa (Feature 07)

---

## 4. Critérios de Aceite Verificáveis

- [ ] `npm run lint`, `npx tsc --noEmit` e `npm run build` passam com **0 erros**.
- [ ] A barra lateral apresenta as 3 zonas (Topo com relógio de Brasília, Meio com links diretos, Base com redes sociais em Apple P&B `strokeWidth={1.5}`).
- [ ] O relógio de Brasília exibe a hora atual em `America/Sao_Paulo` sem nenhum erro ou warning de hidratação SSR no console.
- [ ] Ao iniciar o scroll (`> 24px`), a barra recolhe-se automaticamente para o botão compacto liberando `100vw`, utilizando morphismo contínuo (`layoutId` + mola `320 / 30 / 0.8`).
- [ ] O botão compacto e a borda esquerda (desktop) reabrem a barra; `Escape`, clique fora ou novo scroll recolhem novamente.
- [ ] Clicar em qualquer link da barra salta diretamente para a seção correspondente (`01..07`) e atualiza o indicador de seção ativa com morphismo.
- [ ] Com `prefers-reduced-motion: reduce`, o morphismo degrada para crossfade limpo (`useReducedMotion()`).
