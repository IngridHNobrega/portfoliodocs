# Spec 04 — Home Interativa: Tipografia Colorida ao Clique, Idiomas e Colofão Técnico (F07, F08)

- **Feature ID:** `04-home-interativa`
- **Branch de código:** `feat/04-home-interativa`
- **Funcionalidades do Catálogo:** **F07** (`InteractiveColorTypography`), Idiomas da Home e **F08** (`PortfolioStackColophon`)
- **Skills Aplicadas:** Skill 02 (Morphismo/micro-interação Framer Motion + `useReducedMotion`), Skill 04 (Design System + ciclo oficial de cores clicáveis na Home + iconografia Apple P&B)
- **Status:** Aguardando aprovação da proprietária

---

## 1. Objetivo

Implementar a **Tela 02 — Home** completa do portfólio editorial, unindo inspiração em `glorialo.design` e tipografia limpa estilo Pinterest (`Plus Jakarta Sans`):
1. **F07 (`InteractiveColorTypography`):** Nome Completo e Função iniciam em preto forte (`#141413`) e mudam suavemente de cor **ao passar o mouse por cima (`hover`)**, ciclando pelas cores legíveis da paleta oficial (`#141413` → `#E07A48` → `#7C6AE6` → `#3B82F6` → `#2E9B73` → `#141413`), mantendo suporte a toque/clique para dispositivos móveis e teclado;
2. **Idiomas abaixo da função:** Exibição limpa e estruturada dos 4 idiomas definidos em `DADOS_CONSOLIDADOS.md`;
3. **F08 (`PortfolioStackColophon`):** Colofão discreto no rodapé da Home listando exatamente as tecnologias usadas para construir o portfólio.

---

## 2. Requisitos Funcionais e Técnicos

### RF-04.1 — Tipografia Colorida ao Passar o Mouse (`F07`)
- Renderizar na Tela 02 (`02-home`):
  - **Nome Completo:** `INGRID HANNA DE OLIVEIRA NÓBREGA` em `Plus Jakarta Sans` (`font-extrabold tracking-[-0.03em]`), elemento `<h1>` interativo.
  - **Função:** `DESENVOLVEDORA JÚNIOR / INTELIGÊNCIA ARTIFICIAL / MACHINE LEARNING`, elemento interativo logo abaixo do nome.
- **Ciclo estrito de cores (`portfolioData.home.clickPalette`):**
  - `#141413` (`--ink-primary`) → `#E07A48` (`--click-peach`) → `#7C6AE6` (`--click-lavender`) → `#3B82F6` (`--click-sky`) → `#2E9B73` (`--click-sage`) → `#141413`.
- **Gatilho principal — Hover (`onMouseEnter`):**
  - Passar o mouse sobre o Nome Completo ou sobre a Função já alterna imediatamente para a próxima cor da paleta (sem necessidade de clicar), mantendo a cor escolhida após o ponteiro sair e avançando para a próxima cor a cada nova passagem do mouse.
  - Também responde a clique/toque (`onClick`) para compatibilidade total em celulares (touch) e acionamento via teclado (`focus-visible` limpo), com estados independentes para Nome e Função.

### RF-04.2 — Bloco de Idiomas Abaixo da Função
- Exibir abaixo da função os 4 idiomas exatos de `portfolioData.home.languages`:
  - `PT — Nativo`
  - `FR — Fluente`
  - `EN — Avançado`
  - `NL (Nederlands) — Básico`
- Layout limpo com pílulas sutis (`bg-[var(--surface-card)]/80 border-[var(--border-subtle)]`) e ícone Apple P&B `Globe` (`lucide-react`, `strokeWidth={1.5}`, `#141413`).

### RF-04.3 — Colofão Técnico da Home (`F08`)
- Renderizar no rodapé da Tela 02 um bloco discreto em tipografia menor (`text-xs`) e cor `--ink-secondary`:
  - Ícone Apple P&B `Layers` (`strokeWidth={1.5}`, `#141413`) + texto exato de `portfolioData.home.stackColophon`:
    `Next.js, TypeScript, Tailwind CSS, GSAP, Framer Motion, Lenis`.

### RF-04.4 — Continuidade Editorial
- Manter cabeçalho editorial discreto (`HANNA NÓBREGA` e `02 / 08`) coerente com a Tela 01 e respiro amplo sobre `--bg-cream` para destacar os feixes de luz ambiente (`F01`).

---

## 3. Fora de Escopo desta Branch

- Telas de Projetos de TI e Pop-up Triplo (Feature 05)
- Biografia em colunas + dual-foto e Frase Estática fixada (Feature 06)
- Galeria de interesses e Hub de contato WORK (Feature 07)

---

## 4. Critérios de Aceite Verificáveis

- [ ] `npm run lint`, `npx tsc --noEmit` e `npm run build` passam com **0 erros**.
- [ ] Nome Completo e Função iniciam em `#141413` e ciclam exatamente na ordem `#141413` → `#E07A48` → `#7C6AE6` → `#3B82F6` → `#2E9B73` → `#141413` ao **passar o mouse por cima (`hover`)**, mantendo suporte a toque/clique em mobile e teclado.
- [ ] Todos os 4 idiomas aparecem abaixo da função exatamente conforme `DADOS_CONSOLIDADOS.md`.
- [ ] O rodapé da Home exibe o colofão técnico em tamanho menor com a lista exata `Next.js, TypeScript, Tailwind CSS, GSAP, Framer Motion, Lenis`.
- [ ] Iconografia usa exclusivamente `lucide-react` em `#141413` com `strokeWidth={1.5}`.
- [ ] Nenhum texto, cor ou seção extra foi inventado fora da spec.
