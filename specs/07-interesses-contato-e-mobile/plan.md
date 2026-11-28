# Plan 07 — Arquitetura de Arquivos (`feat/07-interesses-contato-e-mobile`)

## 1. Arquivos Criados / Alterados no Repo de Código (`portifoliobaoba/`)

```text
portifoliobaoba/
└── src/
    ├── components/
    │   └── sections/
    │       ├── PersonalInterestsGallery.tsx     # F16: 5 categorias de interesses (incl. Confeitaria), 16 fotos reais e ícones Apple P&B
    │       ├── WorkTogetherSection.tsx          # F17: Seção WORK com cartões/links clicáveis, morphismo e botão copiar e-mail
    │       ├── BaobaBookendSection.tsx          # F18 polish: pt-20 em mobile sob botão Menu
    │       ├── HomeSection.tsx                  # F18 polish: pt-20 em mobile sob botão Menu
    │       ├── AboutSection.tsx                 # F18 polish: pt-20 em mobile sob botão Menu
    │       ├── PinnedInterludeSection.tsx       # F18 polish: pt-20 em mobile sob botão Menu
    │       └── projects/
    │           └── ProjectsMagazineSection.tsx  # F18 polish: pt-20 em mobile sob botão Menu
    └── app/
        └── page.tsx                             # Integra <PersonalInterestsGallery /> (06-interesses, widthMode="auto") e <WorkTogetherSection /> (07-contato)
```

## 2. Decisões Técnicas Chave

1. **Galeria de Interesses no Fluxo Horizontal (`F16`):**
   - Cada categoria ocupa um bloco editorial horizontal dedicado com:
     - Coluna de introdução (`w-full md:w-[300px]`): ícone monolinear Apple P&B + título + descrição fiel;
     - Faixa visual das fotos reais: no desktop, grade/fileira horizontal compacta dentro da altura útil (`h-[62vh]`) sem barra de rolagem interna (ex.: 1 foto em destaque vertical/quadrado para Pintura e Teatro; grade 2×2 para 4 fotos de Escrita e Leitura; mosaico de 2 fileiras horizontais para 7 fotos de Viagem; trio horizontal elegante para 3 fotos de Confeitaria).
   - Em mobile (`< 768px`), cada categoria empilha em grade limpa de 1 ou 2 colunas.
2. **Ação de Cópia de E-mail (`F17`):**
   - Usa `navigator.clipboard.writeText(email)` com tratamento seguro `try/catch` e timer limpo em `useEffect`/`useRef` retornando o ícone `Check` → `Copy` após 2 segundos.

## 3. Commits Atômicos Planejados na Branch `feat/07-interesses-contato-e-mobile`

1. `feat(interests): implementar PersonalInterestsGallery com 5 categorias e fotos reais (F16)`
2. `feat(contact): implementar WorkTogetherSection (WORK) com morphismo e copia de email (F17)`
3. `style(mobile): ajustar espacamento seguro sob botao de menu em todas as secoes (F18)`
4. `feat(app): integrar galeria de interesses e secao WORK na pagina principal`
