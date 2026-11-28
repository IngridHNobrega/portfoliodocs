# Plan 04 — Arquitetura de Arquivos (`feat/04-home-interativa`)

## 1. Arquivos Criados / Alterados no Repo de Código (`portifoliobaoba/`)

```text
portifoliobaoba/
└── src/
    ├── components/
    │   └── sections/
    │       └── HomeSection.tsx          # F07 (InteractiveColorTypography), Idiomas e F08 (PortfolioStackColophon)
    └── app/
        └── page.tsx                     # Substitui o slot estrutural 02-home por <HomeSection />
```

## 2. Decisões Técnicas Chave

1. **Interação `InteractiveColorTypography` (`F07`):**
   - Dois estados independentes `nameColorIndex` e `roleColorIndex` iniciados em `0` (`#141413`), avançando com `(prev + 1) % palette.length` no evento `onMouseEnter` (hover) e também no `onClick` (mobile/teclado).
   - Transição suave de cor (`transition-colors duration-300`) respeitando `useReducedMotion()`.
2. **Hierarquia Editorial:**
   - Cabeçalho minimalista (`HANNA NÓBREGA` / `02 / 08`), área central espaçosa para o `<h1>` interativo + função interativa + faixa de idiomas, e rodapé dedicado ao colofão técnico (`PortfolioStackColophon` — F08).

## 3. Commits Atômicos Planejados na Branch `feat/04-home-interativa`

1. `feat(home): implementar HomeSection com tipografia clicavel (F07), idiomas e colofao (F08)`
2. `feat(app): integrar HomeSection na tela 02-home`
