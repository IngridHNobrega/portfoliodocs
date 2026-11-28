# Plan 01 — Arquitetura de Arquivos (`feat/01-fundacao-tokens-e-ci`)

## 1. Arquivos Criados / Alterados no Repo de Código (`portifoliobaoba/`)

```text
portifoliobaoba/
├── .github/
│   └── workflows/
│       └── ci.yml                       # Pipeline CI: lint, tsc --noEmit, build
├── next.config.ts                       # Configuração Next.js (images)
├── package.json                         # Next.js, React, TS, Tailwind, GSAP, Lenis, Framer Motion, Lucide
├── tsconfig.json                        # TypeScript strict + alias @/*
├── eslint.config.mjs                    # ESLint Next.js Core Web Vitals + TypeScript
├── postcss.config.mjs                   # PostCSS Tailwind CSS
├── public/
│   └── images/
│       ├── principais/                  # baoba.jpg, fotoperfil1.jpg, fotoperfil2.jpg (convertida)
│       ├── projetos/                    # susana-*, cultiva-*, terraform-logo.svg, docker-logo.svg, rag-notebook-*
│       ├── pinturas/                    # pintura.jpg
│       ├── leituras/                    # anotacoes1.jpg, anotacoes2.jpg, livros1.jpg, livros3.jpg
│       ├── paisagens/                   # paisagem1..7.jpg (1..6 convertidas de HEIC)
│       ├── teatro/                      # teatro.jpg
│       └── confeitaria/                 # doces1..3.jpg (convertidas de HEIC)
└── src/
    ├── app/
    │   ├── globals.css                  # Tokens CSS oficiais (§5) + base editorial
    │   ├── layout.tsx                   # Plus Jakarta Sans (next/font/google) + metadados + AmbientLightGlows
    │   └── page.tsx                     # Shell mínimo de validação da fundação + F01
    ├── components/
    │   └── ambient/
    │       └── AmbientLightGlows.tsx    # F01: Feixes de luz ambiente em z-0 (pointer-events-none)
    └── data/
        └── portfolio.ts                 # Fonte tipada de dados baseada em DADOS_CONSOLIDADOS.md
```

## 2. Estratégia de Conversão `.HEIC` e Geração dos Prints do Notebook RAG

1. **Conversão `.HEIC` → `.jpg`:** Utilizar pacote Node (`heic-convert` ou `sharp` via script temporário ou `pillow-heif` / Windows WIC via PowerShell/.NET) para converter cópias dos `.HEIC` de `imgs/` para `public/images/` sem alterar nenhum arquivo original em `imgs/`.
2. **Prints do Notebook RAG (`demonstracao_rag.ipynb`):** Ler o JSON real de `IngridHNobrega/meu-primeiro-rag/demonstracao_rag.ipynb` via API do GitHub e renderizar 2 capturas limpas em alta resolução (PNG) fiéis às células de código e saída executadas (1: execução com contexto RAG; 2: execução sem contexto LLM puro).
3. **Validação:** Verificar existência e integridade de cada arquivo em `public/images/`, validar que todo caminho em `src/data/portfolio.ts` resolve para um arquivo existente (exceto os 2 itens explicitamente marcados como `status: "backlog"` na Landing Page Vidraçaria), e rodar o Gate de Qualidade (`npm run lint`, `npx tsc --noEmit`, `npm run build`).

## 3. Commits Atômicos Planejados na Branch `feat/01-fundacao-tokens-e-ci`

1. `chore(init): configurar projeto Next.js, TypeScript, Tailwind e dependencias oficiais`
2. `style(tokens): configurar paleta editorial creme, Plus Jakarta Sans e AmbientLightGlows (F01)`
3. `feat(data): adicionar assets otimizados e dados consolidados tipados do portfolio`
4. `ci(actions): adicionar pipeline de lint, typecheck e build`
