# Plan 06 — Arquitetura de Arquivos (`feat/06-quem-sou-eu-e-frase-estatica`)

## 1. Arquivos Criados / Alterados no Repo de Código (`portifoliobaoba/`)

```text
portifoliobaoba/
└── src/
    ├── components/
    │   ├── engine/
    │   │   ├── ScrollEngineContext.tsx             # Expõe trackOffsetX (ou método getTrackOffsetX) para sincronia fina de pinning interno
    │   │   └── HorizontalMagazineEngine.tsx        # Atualiza offset horizontal atual e notifica ouvintes sem re-render excessivo
    │   └── sections/
    │       ├── DualPersonaPortrait.tsx             # F14: Retrato curvilíneo alternando foto séria <-> foto divertida (hover + clique/toque)
    │       ├── AboutSection.tsx                    # F14: EditorialBioColumns (3 colunas horizontais sem overflow-y: auto) + DualPersonaPortrait
    │       └── PinnedInterludeSection.tsx          # F15: Pausa contemplativa fixada em z-20 durante 110vw de scroll com barra fina de progresso
    └── app/
        └── page.tsx                                # Integra <AboutSection /> (04-quem-sou-eu, widthMode="auto") e <PinnedInterludeSection /> (05-frase-estatica, widthMode="auto")
```

## 2. Decisões Técnicas Chave

1. **Sincronia 60fps do Pinned Interlude (`F15`):**
   - `HorizontalMagazineEngine` passa o `currentOffsetX` exato do trilho (em pixels) no listener ou via `getBoundingClientRect().left` da própria seção `05-frase-estatica` dentro do callback `subscribeScroll`!
   - Melhor ainda: medindo `sectionRect.left` diretamente via `ref` dentro de `PinnedInterludeSection.tsx` (sem nem precisar mudar a assinatura do `ScrollEngineContext`!):
     - Se `sectionRect.left <= 0` e `sectionRect.right >= window.innerWidth`, a distância percorrida dentro da pausa é `pinOffset = Math.min(Math.max(-sectionRect.left, 0), maxPausePx)`.
     - Aplicamos `innerRef.current.style.transform = \`translate3d(\${pinOffset}px, 0, 0)\`` diretamente no DOM em 60fps (zero React re-render por frame!), atualizando também a escala X (`scaleX`) da linha fina de progresso contemplativo!
   - Isso mantém o `ScrollEngineContext` super limpo, garante 60fps sem jitter e preserva 100% a precisão do `scrollToSection()`!
2. **Colunas Editoriais Sem `overflow-y: auto` (`F14`):**
   - Distribuição determinística dos 8 parágrafos em 3 colunas editoriais (`[0..2]`, `[3..4]`, `[5..7]`) em um grid horizontal largo (`md:w-[1120px]`–`md:w-[1260px]` ao lado do `DualPersonaPortrait`), garantindo leitura confortável dentro de `100vh` sem barra de rolagem interna e com `ResizeObserver` atualizando o `ScrollTrigger` automaticamente.

## 3. Commits Atômicos Planejados na Branch `feat/06-quem-sou-eu-e-frase-estatica`

1. `feat(about): implementar DualPersonaPortrait com alternancia suave foto seria e divertida (F14)`
2. `feat(about): implementar AboutSection com colunas editoriais sem overflow-y interno (F14)`
3. `feat(interlude): implementar PinnedInterludeSection com pausa contemplativa fixada (F15)`
4. `feat(app): integrar AboutSection e PinnedInterludeSection na pagina principal`
