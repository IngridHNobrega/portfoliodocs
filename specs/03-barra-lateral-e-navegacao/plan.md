# Plan 03 — Arquitetura de Arquivos (`feat/03-barra-lateral-e-navegacao`)

## 1. Arquivos Criados / Alterados no Repo de Código (`portifoliobaoba/`)

```text
portifoliobaoba/
└── src/
    ├── lib/
    │   └── motion.ts                            # F06: Física global de mola (stiffness 320, damping 30, mass 0.8) e fallback reduced-motion
    ├── components/
    │   └── navigation/
    │       ├── BrasiliaLiveClock.tsx            # F04: Relógio em tempo real America/Sao_Paulo (zero hydration mismatch)
    │       └── AutoHideSidebar.tsx              # F03 + F05 + F06: Sidebar 3 zonas, auto-hide no scroll, morphismo LayoutGroup/layoutId, salto direto
    └── app/
        └── page.tsx                             # Integra <AutoHideSidebar /> dentro de <HorizontalMagazineEngine>
```

## 2. Decisões Técnicas Chave

1. **Zero Hydration Mismatch no Relógio (`BrasiliaLiveClock.tsx`):**
   - Usa estado `timeText` iniciado em `null` e atualizado dentro de `useEffect` (via `requestAnimationFrame` + `setInterval(15_000)` para respeitar React 19 ESLint `react-hooks/set-state-in-effect` sem render síncrono no corpo do effect).
2. **Estado limpo de Auto-Hide sem conflito com abertura manual:**
   - Controla `manualOpen` (`boolean`) separado de `isScrolled` (vindo do `useScrollEngine()`):
     - Desktop expandido quando `(!isScrolled && isDesktopHorizontal) || manualOpen`.
     - Mobile expandido somente quando `manualOpen === true`.
   - Ao detectar novo deslocamento de scroll (`Math.abs(scrollY - openScrollY) > 36`) via `subscribeScroll`, redefine `manualOpen = false` automaticamente para que a barra nunca atrapalhe a leitura.
   - Borda esquerda discreta (`fixed left-0 top-0 z-40 hidden h-screen w-4 md:block`) permite reabrir a barra suavemente ao encostar o ponteiro na margem esquerda quando oculta.
3. **Morphismo Compartilhado (`F06`):**
   - `<LayoutGroup id="editorial-sidebar">` envolve o container fixo em `z-50`.
   - Quando `prefersReducedMotion` é falso, tanto a casca (`layoutId="sidebar-shell"`) quanto a pílula da seção ativa (`layoutId="sidebar-active-indicator"`) usam `MORPH_SPRING`. Quando verdadeiro, usam `REDUCED_TRANSITION` sem deformação geométrica.

## 3. Commits Atômicos Planejados na Branch `feat/03-barra-lateral-e-navegacao`

1. `feat(motion): adicionar tokens de fisica de mola para morphismo global (F06)`
2. `feat(sidebar): adicionar relogio em tempo real de Brasilia sem hydration mismatch (F04)`
3. `feat(sidebar): implementar barra lateral auto-ocultavel com morphismo e salto direto (F03/F05/F06)`
4. `feat(app): integrar AutoHideSidebar na pagina principal`
