# Plan 02 — Arquitetura de Arquivos (`feat/02-motor-scroll-e-baoba`)

## 1. Arquivos Criados / Alterados no Repo de Código (`portifoliobaoba/`)

```text
portifoliobaoba/
└── src/
    ├── app/
    │   └── page.tsx                              # Monta HorizontalMagazineEngine com as 8 seções (01 e 08 completas; 02..07 slots estruturais)
    ├── components/
    │   ├── engine/
    │   │   ├── ScrollEngineContext.tsx           # Contexto + hook useScrollEngine (progress, activeSectionId, scrollToSection, subscribeScroll)
    │   │   ├── HorizontalMagazineEngine.tsx      # F09 + F10 + base F18: Lenis + GSAP ScrollTrigger (scrub: 0.9, gsap.matchMedia >= 768px)
    │   │   └── MagazinePage.tsx                  # Wrapper reutilizável de folha de revista (100vw desktop, z-index, sombra de dobra)
    │   └── sections/
    │       └── BaobaBookendSection.tsx           # F02: Abertura (variant="opening") e Fechamento (variant="closing" + botão "Voltar ao Início")
    └── types/
        └── sections.ts                           # Definição oficial dos 8 SectionId e metadados de navegação
```

## 2. Decisões Técnicas Chave

1. **Sincronização GSAP + Lenis:**
   - Instanciar `Lenis` no cliente dentro de `HorizontalMagazineEngine.tsx`.
   - Conectar `lenis.on("scroll", ScrollTrigger.update)` e registrar o `raf` no `gsap.ticker`, removendo o listener exato no cleanup para evitar vazamentos.
   - Respeitar `prefers-reduced-motion`: quando ativo, reduzir duração do `lenis.scrollTo()` para `0.01` e suavizar `scrub`.
2. **Cálculo exato de `scrollToSection(id)` (preparando F05 e F02):**
   - No modo horizontal (`>= 768px`), dada a distância total rolável `totalScroll = st.end - st.start` e o deslocamento horizontal total `maxX = track.scrollWidth - window.innerWidth`, a posição vertical alvo da seção `el` é:
     `targetY = st.start + (el.offsetLeft / maxX) * totalScroll` (com clamp `0..maxX`).
   - No modo mobile (`< 768px`), navega diretamente para `el.offsetTop`.
3. **Efeito Baobá (`mix-blend-mode: multiply`):**
   - A imagem `public/images/principais/baoba.jpg` tem fundo branco puro; aplicando `mix-blend-multiply`, o branco desaparece completamente sobre `--bg-cream` (`#F4EFE6`), integrando o desenho orgânico ao papel editorial e aos feixes de luz de `F01`.

## 3. Commits Atômicos Planejados na Branch `feat/02-motor-scroll-e-baoba`

1. `feat(engine): criar tipos de secao e contexto ScrollEngineContext`
2. `feat(engine): implementar HorizontalMagazineEngine (F09), SplitView (F10) e matchMedia mobile (F18)`
3. `feat(baoba): implementar telas de abertura e fechamento BaobaBookendSection (F02)`
4. `feat(app): integrar trilho editorial das 8 telas na pagina principal`
