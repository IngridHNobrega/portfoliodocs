# DOCUMENTO DE VISÃO DE PRODUTO — PORTFÓLIO EDITORIAL BAOBÁ

**Versão:** 1.0  
**Metodologia:** Spec-Driven Development (SDD) + CI/CD Incremental  
**Estética:** Minimalismo Editorial Orgânico (Pinterest Typography + Apple Monoline + Revista Interativa)

---

## 1. Visão Geral e Proposta de Valor

Este portfólio foi concebido para fugir de templates genéricos de desenvolvedores, unindo **precisão de engenharia de software** com **sensibilidade estética e humana**. A experiência visual é livre de poluição, ancorada por um fundo creme de papel editorial, iluminação ambiente suave e uma **narrativa circular**: a jornada começa e termina no **Baobá** — metáfora de raízes técnicas sólidas (TI) que sustentam uma copa ampla de repertório humano (Arte, Filosofia, Psicologia e Teatro).

---

## 2. Matriz de Referências e Tradução Criativa

Cada decisão visual e interativa tem uma referência clara adaptada à identidade do projeto:

| Elemento | Referência Original | Adaptação Aplicada no Portfólio |
| :--- | :--- | :--- |
| **Barra Lateral** | `rachelhow.com` | Estrutura limpa em 3 zonas com **horário de Brasília ao vivo** no topo, links de salto direto no meio e redes sociais na base; oculta-se automaticamente ao rolar. |
| **Morphismo de UI** | `designspells.com` (*One Year*) | Todos os elementos clicáveis e o recolhimento/expansão da barra lateral utilizam **Shared-Element Morphing** contínuo em vez de cortes secos. |
| **Interação da Home** | `glorialo.design` | Nome completo e função iniciam em preto forte e assumem cores alegres/calmas da paleta quando clicados. |
| **Fluxo Lateral** | `karinasirqueira.com` | Inspiração na fluidez do deslocamento lateral, evoluída aqui para **folhas de revista individuais** com transição gradual sobreposta e parada em tela dividida. |
| **Pop-ups dos Projetos** | `jackiehu.design` (*Recently Made*) | Caixas quadradas de bordas curvilíneas que revelam **exatamente 3 pop-ups padronizados** (fotos/links) ao clicar com o projeto 100% aberto, recolhendo ao rolar. |
| **Tipografia** | Pinterest | Geometria limpa, amigável e títulos pretos densos aplicados via `Plus Jakarta Sans`. |
| **Iconografia** | Apple (*SF Symbols*) | Símbolos curvilíneos minimalistas estritamente em preto e branco, sem excesso de informação. |

---

## 3. Fluxo Completo da Experiência (Mapa das 8 Telas)

```text
[Barra Lateral Inteligente: Auto-Hide + Salto Direto para qualquer tela 01..08]
                                      |
  +-----------------------------------+-----------------------------------+
  v                                                                       |
(01) ABERTURA BAOBÁ [0%]                                                  |
  │  (Rabisco de linhas + Feixes de luz + Início do Scroll Lateral)       |
  v                                                                       |
(02) HOME                                                                 |
  │  (Nome Completo + Função clicáveis [Preto -> Cor] + Stack menor)      |
  v                                                                       |
(03) PROJETOS DE TI [Loop N folhas de revista]                            |
  │  (Scroll contínuo -> Tela Dividida intermediária -> 100% Aberto)      |
  │  (Clique no Card Quadrado Curvilíneo -> 3 Pop-ups -> Scroll recolhe)  |
  v                                                                       |
(04) QUEM SOU EU (TÉCNICO)                                                |
  │  (Texto longo em colunas editoriais + Foto Séria / Foto Divertida)    |
  v                                                                       |
(05) FRASE ESTÁTICA [Ponto Médio — "Metro 2,5 de 5m"]                     |
  │  (Pausa contemplativa fixada no scroll entre o técnico e o humano)    |
  v                                                                       |
(06) INTERESSES PESSOAIS                                                  |
  │  (Retoma scroll lateral: Pintura/Arte, Filosofia, Psicologia, Teatro) |
  │  (Fotos reais + micro-ícones Apple P&B)                               |
  v                                                                       |
(07) VAMOS TRABALHAR JUNTOS                                               |
  │  (Contatos clicáveis com morphismo: E-mail, LinkedIn, GitHub)         |
  v                                                                       |
(08) FECHAMENTO BAOBÁ [100%] ---------------------------------------------+
     (Retorno visual da árvore + Botão "Voltar ao Início" -> Tela 01)
```

---

## 4. Catálogo Oficial de Funcionalidades (Nomenclatura Técnica)

Esta tabela define o nome oficial de cada funcionalidade para rastreabilidade entre este documento, as Specs SDD, as branches do Git e o código.

| Código | Nome da Funcionalidade | Termo Técnico (Engenharia) | Comportamento Esperado |
| :--- | :--- | :--- | :--- |
| **F01** | **Fundo Editorial & Luz Ambiente** | `AmbientLightGlows` | Fundo creme `#F4EFE6` com feixes de luz orgânicos desfocados (`blur`) em cores alegres/calmas na camada `z-0`, sem interferir em cliques. |
| **F02** | **Narrativa Circular Baobá** | `BaobaBookendSection` | Abertura (`0%`) e fechamento (`100%`) usando a imagem do Baobá tratada em rabisco/linhas puras, com ação de retorno suave ao início no final. |
| **F03** | **Barra Lateral Auto-Ocultável** | `AutoHideSidebar` | Sidebar em 3 zonas que some automaticamente ao iniciar o scroll para liberar `100vw`, reaparecendo via botão discreto ou borda esquerda. |
| **F04** | **Relógio Vivo de Brasília** | `BrasiliaLiveClock` | Indicador de hora em tempo real no fuso `America/Sao_Paulo` exibido na parte superior da barra lateral. |
| **F05** | **Teletransporte por Seção** | `DirectAnchorJump` | Clique em qualquer item da barra lateral salta diretamente para a coordenada horizontal daquela seção sem percorrer manualmente as demais. |
| **F06** | **Sistema Global de Morphismo** | `SharedElementMorphism` | Transições físicas contínuas de forma, escala e raio de borda na barra lateral, abas ativas e todos os componentes clicáveis. |
| **F07** | **Tipografia Colorida ao Clique** | `InteractiveColorTypography` | Na Home, clicar no nome completo ou na função alterna a cor do preto forte para tons luminosos da paleta de luz. |
| **F08** | **Colofão Técnico da Home** | `PortfolioStackColophon` | Lista discreta, em tamanho menor abaixo da função na Home, indicando as tecnologias usadas para construir o portfólio. |
| **F09** | **Motor de Scroll Horizontal Revista** | `HorizontalMagazineEngine` | Converte scroll vertical do mouse em deslocamento horizontal fluido com efeito gradual/sobreposto de passagem de página. |
| **F10** | **Visualização em Tela Dividida** | `SplitViewContinuousScrub` | Controle bidirecional contínuo onde avançar ou recuar parcialmente pausa a visualização dividida entre o projeto atual e o próximo. |
| **F11** | **Card Curvilíneo de Projeto** | `ProjectSquircleCard` | Caixa quadrada com bordas arredondadas (`24px-28px`) exibindo nome, descrição e detalhes (Problema, Atuação, Dificuldades, Solução). |
| **F12** | **Pop-up Triplo Condicional** | `ClickGatedTriPopup` | Clique ativo **somente quando o projeto está 100% aberto** (`>= 95%` visível), disparando exatamente 3 pop-ups padronizados (fotos e/ou link). |
| **F13** | **Recolhimento Automático no Scroll** | `ScrollToDismissPopups` | Ao retomar qualquer movimento de scroll, os 3 pop-ups abertos se recolhem automaticamente antes de avançar para a próxima tela. |
| **F14** | **Biografia em Colunas + Dual-Foto** | `EditorialBioColumns` & `DualPersonaPortrait` | Texto longo de "Quem Sou Eu" distribuído em colunas editoriais sem conflito de scroll + alternância suave entre foto séria e foto divertida. |
| **F15** | **Interstício de Frase Estática** | `PinnedTypographicInterlude` | Pausa contemplativa fixada no meio do percurso exibindo a frase estática antes de liberar o scroll para os interesses pessoais. |
| **F16** | **Galeria de Interesses Pessoais** | `PersonalInterestsGallery` | Retomada do scroll lateral apresentando Pintura/Arte, Filosofia, Psicologia e Teatro com fotos reais e ícones Apple P&B. |
| **F17** | **Hub de Contato Clicável** | `WorkTogetherSection` | Seção "Vamos trabalhar juntos" com links clicáveis (E-mail, LinkedIn, GitHub) estilizados com morphismo e ícones monolineares. |
| **F18** | **Adaptação Responsiva Mobile** | `MobileVerticalFallback` | Conversão automática do fluxo horizontal para navegação vertical otimizada em telas menores que `768px`. |

---

## 5. Design System (Tokens Oficiais)

### 5.1 Paleta de Cores
| Token | Código HEX | Aplicação |
| :--- | :--- | :--- |
| `--bg-cream` | `#F4EFE6` | Fundo principal editorial |
| `--surface-card` | `#FBF9F4` | Fundo dos cards quadrados e elementos elevados |
| `--border-subtle` | `#E4DDD0` | Contornos leves e divisórias |
| `--ink-primary` | `#141413` | Tipografia principal, ícones Apple P&B e linhas do Baobá |
| `--ink-secondary` | `#57534E` | Metadados, relógio de Brasília e stack menor na Home |
| `--glow-peach` | `#FDBA74` | Feixe de luz ambiente (blur alto, opacidade 20–35%) |
| `--glow-lavender` | `#C4B5FD` | Feixe de luz ambiente |
| `--glow-sky` | `#93C5FD` | Feixe de luz ambiente |
| `--glow-sage` | `#A7F3D0` | Feixe de luz ambiente |
| `--click-peach` | `#E07A48` | Cor clicável legível do título na Home |
| `--click-lavender` | `#7C6AE6` | Cor clicável legível do título na Home |
| `--click-sky` | `#3B82F6` | Cor clicável legível do título na Home |
| `--click-sage` | `#2E9B73` | Cor clicável legível do título na Home |

### 5.2 Tipografia e Iconografia
- **Família Única (Estilo Pinterest):** `Plus Jakarta Sans` (Google Fonts) — pesos `400`, `500`, `700`, `800`.
- **Ícones e Micro-ilustrações (Estilo Apple):** `Lucide Icons` ou `Phosphor Icons`, traço `1.5px`, `linecap: round`, monocromático `#141413`.
- **Baobá:** Tratamento em traço puro/rabisco (SVG com fundo transparente ou PNG com `mix-blend-mode: multiply`).

---

## 6. Arquitetura Técnica e Stack

| Camada | Tecnologia | Justificativa |
| :--- | :--- | :--- |
| **Core Web** | Next.js (App Router) + React + TypeScript | Performance, SEO, tipagem estrita e ecossistema maduro para CI/CD. |
| **Estilização** | Tailwind CSS + CSS Custom Properties | Padronização rápida dos tokens de design e responsividade limpa. |
| **Scroll & Revista** | GSAP (`ScrollTrigger`, `ScrollToPlugin`) + Lenis | Única combinação capaz de entregar *continuous scrub*, tela dividida estável, *pinning* da frase estática e salto direto sem travamentos a 60fps. |
| **Morphismo & Pop-ups** | Framer Motion (`layout`, `layoutId`) | Referência de mercado para *shared-element morphing* e física de mola nos 3 pop-ups padronizados. |
| **Qualidade & CI/CD** | ESLint + TypeScript Strict + GitHub Actions | Garantia de integridade em cada commit e Pull Request. |

### Hierarquia de Camadas (`z-index`)
- `z-0`: Fundo creme + Feixes de luz (`pointer-events: none`).
- `z-10`: Trilho horizontal e conteúdo das 8 telas.
- `z-20`: Frase estática fixada (*Pinned Interlude*) durante sua janela de exibição.
- `z-30`: Os 3 pop-ups flutuantes do projeto ativo (`ClickGatedTriPopup`).
- `z-50`: Botão flutuante de menu e Barra Lateral expandida (`AutoHideSidebar`).

---

## 7. Governança de Engenharia (SDD + Dual-Repo + DevOps)

1. **Dois Repositórios Separados:**
   - **Repo Docs (`portfolio-docs`):** `VISAO_DE_PRODUTO.md`, `AGENTS.md`, ADRs e `/specs/<id>-<feature>/spec.md`.
   - **Repo Código (`portfolio-web`):** Código-fonte, `AGENTS.md`, `.github/workflows/ci.yml` e deploy automatizado.
2. **Ciclo SDD:** Toda funcionalidade nasce como uma `spec.md` aprovada antes de abrir a branch de código.
3. **Estratégia de Branches e Commits:**
   - Branch `main` sempre estável e deployável.
   - 1 branch por funcionalidade básica (`feat/01-...`, `feat/02-...`).
   - Commits pequenos e frequentes em formato **Conventional Commits** (`feat:`, `docs:`, `style:`, `refactor:`, `ci:`).
   - Pipeline de CI valida Lint, Tipagem e Build antes de qualquer merge na `main`.