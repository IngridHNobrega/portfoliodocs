# Spec 02 — Motor de Scroll Horizontal Revista, Tela Dividida e Narrativa Circular Baobá (F09, F10, F02, base F18)

- **Feature ID:** `02-motor-scroll-e-baoba`
- **Branch de código:** `feat/02-motor-scroll-e-baoba`
- **Funcionalidades do Catálogo:** **F09** (`HorizontalMagazineEngine`), **F10** (`SplitViewContinuousScrub`), **F02** (`BaobaBookendSection`) e base de **F18** (`MobileVerticalFallback`)
- **Skills Aplicadas:** Skill 01 (`GSAP + Lenis`), Skill 04 (Baobá `mix-blend-mode: multiply` + Apple P&B), Skill 05 (`gsap.matchMedia()` `< 768px`)
- **Status:** Aguardando aprovação da proprietária

---

## 1. Objetivo

Construir a espinha dorsal de navegação editorial do portfólio:
1. O **Motor de Scroll Horizontal Revista (`HorizontalMagazineEngine` — F09)** com **GSAP ScrollTrigger + Lenis**, convertendo scroll vertical do mouse/trackpad em deslocamento horizontal fluido com efeito gradual sobreposto de páginas de revista;
2. O comportamento de **Tela Dividida Contínua (`SplitViewContinuousScrub` — F10)** sem *snap* agressivo, permitindo parar em qualquer ponto intermediário;
3. As duas telas que abrem e fecham a narrativa circular — **Tela 01 (Abertura Baobá — `0%`)** e **Tela 08 (Fechamento Baobá — `100%`)** (`BaobaBookendSection` — **F02**), incluindo o botão **"Voltar ao Início"** retornando suavemente à Tela 01;
4. A infraestrutura de **Contexto de Scroll (`ScrollEngineContext`)** já preparada para suportar o auto-hide da barra lateral (F03), salto direto por seção (F05), detecção de visibilidade dos projetos (F12) e recolhimento de pop-ups ao rolar (F13);
5. A base responsiva (**F18 — `MobileVerticalFallback`**) via `gsap.matchMedia()`, desativando o pinning/scroll horizontal em viewports `< 768px` em favor de um fluxo vertical fluido.

---

## 2. Requisitos Funcionais e Técnicos

### RF-02.1 — Motor de Scroll Horizontal Revista (`F09` + `F10`)
- Integrar `Lenis` ao ticker do `GSAP` (`ScrollTrigger.update` + `gsap.ticker.add` + `gsap.ticker.lagSmoothing(0)`).
- Registrar `ScrollTrigger` e `ScrollToPlugin` no lado cliente (`"use client"`).
- Em desktop/tablet (`(min-width: 768px)` via `gsap.matchMedia()`):
  - Fixar (`pin: true`) o container principal de `100vh` e traduzir o trilho horizontal (`x: -(track.scrollWidth - window.innerWidth)`) proporcionalmente ao scroll vertical.
  - Configurar **`scrub: 0.9`** contínuo, **sem `snap`**, garantindo parada livre em **tela dividida** entre quaisquer duas folhas adjacentes (**F10**).
  - Aplicar efeito visual de **folha de revista sobreposta** em cada painel horizontal (`z-index` progressivo, borda sutil `--border-subtle` e sombra suave de dobra à esquerda `shadow-[-18px_0_44px_rgba(20,20,19,0.06)]`).
  - Recalcular dimensões automaticamente em `resize` (`invalidateOnRefresh: true`).
- Encapsular toda inicialização GSAP em `gsap.context()` dentro de `useLayoutEffect` / `useEffect` e executar `ctx.revert()` + `lenis.destroy()` no cleanup (zero vazamento no React Strict Mode).

### RF-02.2 — Contexto Compartilhado do Motor (`ScrollEngineContext`)
- Definir os 8 identificadores oficiais de seção (`SectionId`):
  1. `01-abertura-baoba`
  2. `02-home`
  3. `03-projetos`
  4. `04-quem-sou-eu`
  5. `05-frase-estatica`
  6. `06-interesses`
  7. `07-contato`
  8. `08-fechamento-baoba`
- Expor via hook `useScrollEngine()`:
  - `progress` (`0` a `1`);
  - `isScrolled` (`boolean`, verdadeiro quando scroll > `24px`);
  - `activeSectionId` (`SectionId`);
  - `scrollToSection(id: SectionId)` — calcula a coordenada vertical exata equivalente ao `offsetLeft` da seção no trilho horizontal (no desktop) ou `offsetTop` (no mobile) e navega suavemente via `lenis.scrollTo()`;
  - `subscribeScroll(listener)` — permite a componentes futuros (F12/F13) ouvirem deslocamento contínuo de scroll em pixels sem acoplamento direto ao Lenis.

### RF-02.3 — Narrativa Circular Baobá (`F02`)
- **Tela 01 — Abertura Baobá (`0%`):**
  - Largura `100vw` (desktop) / altura `min-h-screen` (mobile).
  - Exibir a imagem `/images/principais/baoba.jpg` centralizada com `mix-blend-mode: multiply` para fusão orgânica sobre o fundo creme `#F4EFE6`.
  - Exibir o monograma `HANNA NÓBREGA` em tipografia minimalista e uma indicação discreta de início de leitura horizontal com ícone `ArrowRight` (`lucide-react`, `strokeWidth={1.5}`, cor `#141413`).
- **Tela 08 — Fechamento Baobá (`100%`):**
  - Retorno visual do mesmo Baobá (`/images/principais/baoba.jpg`, `mix-blend-mode: multiply`) fechando a narrativa circular.
  - Botão minimalista **"Voltar ao Início"** (com ícone `RotateCcw` ou `ArrowLeft` monoline `strokeWidth={1.5}` em `#141413`), que ao ser clicado chama `scrollToSection("01-abertura-baoba")` levando o usuário suavemente de `100%` até `0%`.

### RF-02.4 — Slots Estruturais das Telas Intermediárias (02 a 07)
- Renderizar as 6 seções intermediárias (`02-home` até `07-contato`) como painéis estruturais limpos (`100vw` no desktop, verticais no mobile) com seus `data-section-id` registrados no trilho para que o fluxo horizontal, a tela dividida e o retorno circular já possam ser validados ponta a ponta — sem antecipar nem inventar features das Specs 03 a 07.

### RF-02.5 — Base de Adaptação Mobile (`F18`)
- Via `gsap.matchMedia()`, abaixo de `768px`:
  - O `ScrollTrigger` horizontal não é criado;
  - O trilho assume `flex-col` com rolagem vertical nativa;
  - `scrollToSection("01-abertura-baoba")` rola suavemente até o topo da página.

---

## 3. Fora de Escopo desta Branch

- Barra lateral auto-ocultável, relógio de Brasília e morphismo de menu (Feature 03)
- Tipografia clicável da Home e idiomas/colofão completo (Feature 04)
- Cards curvilíneos de projetos e pop-up triplo (Feature 05)
- Biografia em colunas + dual-foto e pinning dedicado da Frase Estática (Feature 06)
- Galeria de interesses pessoais e hub de contatos completo (Feature 07)

---

## 4. Critérios de Aceite Verificáveis

- [ ] `npm run lint`, `npx tsc --noEmit` e `npm run build` passam com **0 erros**.
- [ ] Em desktop (`>= 768px`), rolar o mouse/trackpad verticalmente desloca o portfólio horizontalmente da Tela 01 (`0%`) até a Tela 08 (`100%`) sem travamentos.
- [ ] Ao parar o scroll entre duas folhas adjacentes, a visualização permanece estável em **tela dividida** (sem snap forçado).
- [ ] Cada folha de revista possui borda sutil e sombra de sobreposição lateral criando sensação de página passando gradualmente.
- [ ] O Baobá nas telas 01 e 08 usa `mix-blend-mode: multiply` sobre `#F4EFE6`, sem retângulo branco visível.
- [ ] Clicar em **"Voltar ao Início"** na Tela 08 retorna suavemente até a Tela 01 (`0%`).
- [ ] Em mobile (`< 768px`), `gsap.matchMedia()` desativa o scroll horizontal e apresenta fluxo vertical limpo.
- [ ] Cleanup do `gsap.context()` e `lenis.destroy()` ocorre sem erros ou duplicação de triggers no React Strict Mode.
