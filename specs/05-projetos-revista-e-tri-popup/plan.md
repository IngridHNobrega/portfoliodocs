# Plan 05 — Arquitetura de Arquivos (`feat/05-projetos-revista-e-tri-popup`)

## 1. Arquivos Criados / Alterados no Repo de Código (`portifoliobaoba/`)

```text
portifoliobaoba/
└── src/
    ├── components/
    │   └── sections/
    │       ├── projects/
    │       │   ├── ProjectSquircleCard.tsx      # F11: Card quadrado curvilíneo (aspect-square rounded-[24px]) com estado click-gated
    │       │   ├── ProjectTriPopupLayer.tsx     # F12 + F13: Camada z-30 (pointer-events-none no container) com exatamente 3 pop-ups stagger 45ms + AnimatePresence
    │       │   └── ProjectsMagazineSection.tsx  # Orquestrador das 5 folhas, cálculo visibilityRatio >= 0.95 (activeFullProjectId) e scroll-to-dismiss (> 10px)
    └── app/
        └── page.tsx                             # Integra <ProjectsMagazineSection /> na 03-projetos (widthMode="auto") e camada de pop-ups fora do container pinado via Portal ou overlay
```

## 2. Decisões Técnicas Chave

1. **Camada `z-30` fora do `pinContainerRef` via `createPortal`:**
   - Como o `HorizontalMagazineEngine` usa `GSAP ScrollTrigger` com `pin: true` no container das folhas, renderizar `ProjectTriPopupLayer` via `createPortal(..., document.body)` (apenas no cliente quando aberto) garante que `fixed inset-0 z-30` fique sempre ancorado à viewport real, nunca deslocado pelo transform do trilho horizontal e sempre abaixo da sidebar (`z-50`).
2. **Cálculo Exato de `visibilityRatio >= 0.95`:**
   - Para cada slide `el`, `rect = el.getBoundingClientRect()`.
   - `visibleLeft = Math.max(0, rect.left)`, `visibleRight = Math.min(window.innerWidth, rect.right)`.
   - `visibleWidth = Math.max(0, visibleRight - visibleLeft)`.
   - `ratio = rect.width > 0 ? visibleWidth / rect.width : 0`.
   - Atualiza `activeFullProjectId` somente quando o valor muda (evitando re-renders desnecessários por frame).
3. **Scroll-to-Dismiss (`> 10px`) sem Travar o Scroll:**
   - O container de `ProjectTriPopupLayer` usa `pointer-events-none` (apenas os 3 cards e o botão fechar usam `pointer-events-auto`), permitindo que a roda do mouse / trackpad continue rolando livremente e disparando `setOpenProjectId(null)` assim que `Math.abs(currentY - openedAtScrollY) > 10`.

## 3. Commits Atômicos Planejados na Branch `feat/05-projetos-revista-e-tri-popup`

1. `feat(projects): criar ProjectSquircleCard com bordas curvilineas e estado click-gated (F11)`
2. `feat(projects): implementar camada ClickGatedTriPopup com 3 pop-ups stagger 45ms (F12)`
3. `feat(projects): implementar ProjectsMagazineSection com visibilidade 95% e scroll-to-dismiss 10px (F11/F12/F13)`
4. `feat(app): integrar secao de projetos em folhas de revista na pagina principal`
