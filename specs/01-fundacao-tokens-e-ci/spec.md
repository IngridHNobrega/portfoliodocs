# Spec 01 — Fundação do Projeto, Design System, Assets, CI e Luz Ambiente (F01)

- **Feature ID:** `01-fundacao-tokens-e-ci`
- **Branch de código:** `feat/01-fundacao-tokens-e-ci`
- **Funcionalidade do Catálogo:** **F01** (`AmbientLightGlows`) + Fundação Arquitetural (§5, §6 e §7 de `VISAO_DE_PRODUTO.md`)
- **Status:** Aguardando aprovação da proprietária

---

## 1. Objetivo

Estabelecer a fundação limpa, tipada e verificada por CI do portfólio editorial em **Next.js (App Router) + TypeScript Strict + Tailwind CSS**, configurando:
1. Os tokens oficiais de cores e tipografia (`Plus Jakarta Sans`) definidos na Seção 5 de `VISAO_DE_PRODUTO.md`;
2. O componente **F01 (`AmbientLightGlows`)** com fundo creme `#F4EFE6` e feixes de luz ambiente orgânicos em `z-0` (`pointer-events: none`);
3. A camada de dados tipada (`src/data/portfolio.ts`) contendo exclusivamente os dados aprovados em `DADOS_CONSOLIDADOS.md` (Zero Invenção);
4. A preparação de todos os assets otimizados em `public/images/` (cópias das imagens locais com conversão de `.HEIC` para `.jpg`, download dos assets oficiais de Susana e CULTIVA, logos oficiais SVG de Terraform e Docker, e geração dos 2 prints reais do notebook `demonstracao_rag.ipynb`);
5. O pipeline de CI em `.github/workflows/ci.yml` executando Lint, Typecheck (`tsc --noEmit`) e Build de produção.

---

## 2. Requisitos Funcionais e Técnicos

### RF-01.1 — Stack e Dependências Oficiais
- Inicializar o projeto Next.js (App Router) com TypeScript em modo `strict`, Tailwind CSS e ESLint.
- Instalar apenas as bibliotecas definidas em `VISAO_DE_PRODUTO.md` §6:
  - `gsap`
  - `lenis`
  - `framer-motion`
  - `lucide-react`

### RF-01.2 — Design System Tokens (`VISAO_DE_PRODUTO.md` §5)
- Definir em `src/app/globals.css` todas as CSS Custom Properties oficiais:
  - `--bg-cream: #F4EFE6`
  - `--surface-card: #FBF9F4`
  - `--border-subtle: #E4DDD0`
  - `--ink-primary: #141413`
  - `--ink-secondary: #57534E`
  - `--glow-peach: #FDBA74`
  - `--glow-lavender: #C4B5FD`
  - `--glow-sky: #93C5FD`
  - `--glow-sage: #A7F3D0`
  - `--click-peach: #E07A48`
  - `--click-lavender: #7C6AE6`
  - `--click-sky: #3B82F6`
  - `--click-sage: #2E9B73`
- Carregar `Plus Jakarta Sans` via `next/font/google` nos pesos `400`, `500`, `700` e `800`, com `tracking-[-0.03em]` disponível para títulos.

### RF-01.3 — F01: Fundo Editorial & Luz Ambiente (`AmbientLightGlows`)
- Renderizar o fundo editorial `#F4EFE6` na raiz da aplicação.
- Renderizar o componente `AmbientLightGlows` fixo em `z-0`, com `pointer-events: none` e `aria-hidden="true"`, exibindo feixes orgânicos desfocados (`blur`) exclusivamente nas 4 cores de luz (`--glow-peach`, `--glow-lavender`, `--glow-sky`, `--glow-sage`) em opacidade entre `20%` e `35%`.
- Garantir que os feixes nunca interceptem cliques nem causem overflow horizontal indesejado na janela.

### RF-01.4 — Pipeline de Assets (Preservando Originais)
- Copiar os arquivos de `imgs/` para `public/images/` preservando a pasta `imgs/` intacta.
- Converter cópias dos arquivos `.HEIC` (`fotoperfil2.heic`, `paisagem1–6.HEIC`, `doces1–3.HEIC`) para `.jpg` em `public/images/` com orientação EXIF preservada.
- Baixar os assets reais dos repositórios públicos aprovados para `public/images/projetos/`:
  - Susana: `susana-home.png` (`docs/images/image.png`) e `susana-hero.webp` (`susana-ui/public/images/suzanna-hero.webp`);
  - CULTIVA: `cultiva-arquitetura.png` (`arquitetura-fluxo-v2.png`) e `cultiva-ingestao.png` (`ingestao-corpus.png`);
  - Estação Meteorológica: logos oficiais limpos em SVG de Terraform (`terraform-logo.svg`) e Docker (`docker-logo.svg`), sem adições pessoais.
- Gerar 2 prints limpos em PNG diretamente a partir das células reais executadas de `demonstracao_rag.ipynb` (`IngridHNobrega/meu-primeiro-rag`):
  - `rag-notebook-com-contexto.png`
  - `rag-notebook-sem-contexto.png`

### RF-01.5 — Camada de Dados Tipada (`src/data/portfolio.ts`)
- Criar interfaces TypeScript estritas (`PortfolioData`, `ProjectItem`, `PopupItem`, `InterestCategory`, `ContactInfo`) e popular `src/data/portfolio.ts` 100% aderente a `DADOS_CONSOLIDADOS.md`.
- Garantir a regra ortográfica de **Susana** (com S e um N) em todos os textos visíveis e legendas, e o estado explícito de backlog nos pop-ups 1 e 2 da Landing Page Vidraçaria.

### RF-01.6 — Pipeline de CI (GitHub Actions)
- Criar `.github/workflows/ci.yml` disparado em `push` e `pull_request` para `main`, executando:
  1. `npm ci`
  2. `npm run lint`
  3. `npx tsc --noEmit`
  4. `npm run build`

---

## 3. Fora de Escopo desta Branch

- Motor de scroll horizontal GSAP + Lenis (Feature 02)
- Telas Baobá, Barra Lateral, Home interativa, Projetos, Quem Sou Eu, Frase Estática, Interesses e Contato (Features 02 a 07)

---

## 4. Critérios de Aceite Verificáveis

- [ ] `npm run lint` passa com **0 erros e 0 warnings críticos**.
- [ ] `npx tsc --noEmit` passa com **0 erros** sob `strict: true`.
- [ ] `npm run build` gera o build de produção do Next.js com **0 erros**.
- [ ] Todas as 13 variáveis CSS de `VISAO_DE_PRODUTO.md` §5 estão definidas exatamente com os códigos HEX oficiais.
- [ ] A fonte `Plus Jakarta Sans` (400, 500, 700, 800) está carregada via `next/font/google`.
- [ ] `AmbientLightGlows` renderiza em `z-0` com `pointer-events: none` e opacidade entre 20% e 35%.
- [ ] Todos os assets locais convertidos (`.jpg`), assets de Susana/CULTIVA, logos Terraform/Docker e os 2 prints do notebook RAG existem em `public/images/` e são referenciados sem caminhos quebrados em `src/data/portfolio.ts`.
- [ ] A pasta original `imgs/` permanece 100% intacta.
- [ ] `.github/workflows/ci.yml` existe e valida lint, typecheck e build.
