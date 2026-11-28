# Relatório de Inspeção Responsiva Mobile (`393×852px`) e Backlog de Melhorias

- **Projeto:** Portfólio Editorial Baobá (`portifoliobaoba`)
- **Viewport de referência:** iPhone 15 Pro (`393×852px`, `< 768px`)
- **Data:** 2026-11-28
- **Escopo analisado:** Tela 01 (`BaobaBookendSection`), Tela 02 (`HomeSection`), Navegação (`AutoHideSidebar` / `BrasiliaLiveClock`) e Motor de Scroll (`HorizontalMagazineEngine` / `MagazinePage`).
- **Método:** Auditoria estrutural e geométrica dos componentes React/Tailwind/GSAP/Framer Motion (com validação de cálculos para `393×852px`). *Nota: a captura visual ao vivo via Chrome DevTools não pôde ser executada porque o remote debugging do Chrome (`DevToolsActivePort`) não estava habilitado no ambiente local.*

---

## 1. Resumo do Backlog Priorizado

| ID | Prioridade | Categoria | Resumo do Item | Arquivo(s) Afetado(s) |
| :--- | :---: | :--- | :--- | :--- |
| **MOB-01** | **P1 — Alta** | Bug de Layout | Toque no Baobá (`showWhisper`) empurra o cabeçalho `HANNA NÓBREGA` / `01 / 08` para o meio da tela | `src/components/sections/BaobaBookendSection.tsx` |
| **MOB-02** | **P1 — Alta** | Bug Visual / Proporção | Conflito entre `h-[74vh]`, `aspect-[1270/1600]` e `max-w-[94vw]` desalinha as máscaras do Baobá em `393×852px` | `src/components/sections/BaobaBookendSection.tsx` |
| **MOB-03** | **P2 — Média** | UX / Layout Shift | Flash inicial da sidebar `HANNA NÓBREGA` expandida (`240px`, ~61% da tela) no primeiro frame mobile | `src/components/engine/HorizontalMagazineEngine.tsx`, `src/components/navigation/AutoHideSidebar.tsx` |
| **MOB-04** | **P2 — Média** | Responsividade iOS | Uso de `100vh` (`min-h-screen` / `h-[calc(100vh-2.5rem)]`) em vez de `100dvh` pode cortar CTA e ícones sociais no Safari/Chrome mobile | `AutoHideSidebar.tsx`, `BaobaBookendSection.tsx`, `HomeSection.tsx`, `MagazinePage.tsx` |
| **MOB-05** | **P3 — Baixa** | Decisão de UX | Relógio de Brasília oculto no botão compacto `MENU` em `< 640px` (`hidden sm:inline-block`) | `src/components/navigation/AutoHideSidebar.tsx` |

---

## 2. Detalhamento Técnico e Propostas de Melhoria

### MOB-01 — Posicionamento do `showWhisper` (frase do Baobá) no mobile
- **Localização:** `src/components/sections/BaobaBookendSection.tsx` (linhas 149–185)
- **Causa-raiz:** No desktop (`md:`), o bloco da frase revelada ao clicar no Baobá sai do fluxo flex (`md:absolute md:top-1/2 md:right-14`). No mobile (`< 768px`), o elemento é renderizado como `relative mt-auto mb-4` **antes** do `<header>` no DOM dentro de um container `flex-col justify-between`.
- **Impacto em `393×852px`:** Ao tocar no Baobá, o texto e o crédito da obra entram acima do cabeçalho e deslocam `HANNA NÓBREGA` / `01 / 08` para o centro da tela, podendo sobrepor a árvore.
- **Melhoria proposta:** Posicionar o bloco `showWhisper` **após** o espaçador central (logo acima do `<footer>`, dentro do fluxo inferior) ou como overlay discreto posicionado na parte inferior acima do CTA, preservando o `<header>` sempre ancorado no topo.
- **Critério de aceite:** Em `393×852px`, tocar no Baobá revela a frase e o crédito com leitura limpa sem alterar a posição vertical do `<header>` (`HANNA NÓBREGA` / `01 / 08`).

### MOB-02 — Proporção da caixa e alinhamento das máscaras do Baobá
- **Localização:** `src/components/sections/BaobaBookendSection.tsx` (linhas 111–145)
- **Causa-raiz:** O container da imagem define simultaneamente `aspect-[1270/1600]`, `h-[74vh]` (`~630px` em `852px`) e `max-w-[94vw]` (`~369px` em `393px`). Como `630 × (1270/1600) = 500px > 369px`, a div assume **`369×630px`** (proporção distorcida), enquanto `<Image className="object-contain" />` renderiza a árvore em **`369×465px`**, deixando ~`82px` vazios acima e abaixo dentro da div mascarada.
- **Impacto em `393×852px`:**
  - `TRUNK_FADE_MASK` (`66%`–`98%`) deixa de coincidir com a base real do tronco.
  - `BRANCHES_SIDE_FADE_MASK` esmaece uma parcela proporcionalmente maior das pontas dos galhos.
  - A área clicável do `<button>` excede a altura real da ilustração.
- **Melhoria proposta:** No mobile (`< 768px`), dimensionar o wrapper pela largura respeitando o aspect ratio real (ex.: `w-[92vw] max-h-[68dvh] aspect-[1270/1600] md:w-auto md:h-[82vh] md:max-h-none`), garantindo que o container mascarado acompanhe fielmente os limites da ilustração.
- **Critério de aceite:** Em `393×852px`, a caixa do Baobá mantém razão exata `1270/1600`, o fade vertical dissolve suavemente apenas a base do tronco e os galhos não sofrem corte abrupto.

### MOB-03 — Eliminação do flash inicial (FOUC) da sidebar expandida no mobile
- **Localização:** `src/components/engine/HorizontalMagazineEngine.tsx` (linha 58) e `src/components/navigation/AutoHideSidebar.tsx` (linhas 44–46)
- **Causa-raiz:** `isDesktopHorizontal` inicia com `useState(true)` até `gsap.matchMedia()` rodar no `useEffect` e disparar `requestAnimationFrame(() => setIsDesktopHorizontal(false))`.
- **Impacto em `393×852px`:** No primeiro frame após o carregamento, a sidebar expandida de `240px` (~61% da largura) aparece sobre o Baobá e recolhe abruptamente para o botão compacto `MENU`.
- **Melhoria proposta:** Iniciar `isDesktopHorizontal` como `false` (mobile-first) ou controlar a visibilidade expandida inicial por media query CSS / estado hidratado somente após `matchMedia`, evitando o layout shift inicial em telas `< 768px`.
- **Critério de aceite:** Ao recarregar `http://localhost:3000` em `393×852px`, apenas o botão compacto `MENU` é exibido desde o primeiro frame, sem flash da sidebar aberta.

### MOB-04 — Adoção de `100dvh` e rolagem interna segura na sidebar mobile
- **Localização:**
  - `src/components/navigation/AutoHideSidebar.tsx` (linha 163: `h-[calc(100vh-2.5rem)]`)
  - `src/components/sections/BaobaBookendSection.tsx` (linha 107: `min-h-screen`)
  - `src/components/sections/HomeSection.tsx` (linha 62: `min-h-screen`)
  - `src/components/engine/MagazinePage.tsx` (linha 52: `min-h-screen`)
- **Causa-raiz:** Em navegadores móveis (iOS Safari / Chrome mobile), `100vh` desconsidera a barra dinâmica de endereço/gestos, podendo empurrar o rodapé (`Explorar portfólio`) e a Zona 3 da sidebar (ícones sociais) para fora da área visível inicial. Além disso, a `<nav>` da sidebar não possui `overflow-y-auto` para viewports curtas (ex.: orientação paisagem).
- **Melhoria proposta:** Migrar para `min-h-dvh` nas seções mobile e `max-h-[calc(100dvh-2.5rem)]` com `overflow-y-auto` na `<nav>` da sidebar expandida.
- **Critério de aceite:** Em `393×852px` e em modo paisagem, o CTA inferior e todos os links/ícones sociais da sidebar permanecem totalmente acessíveis sem corte.

### MOB-05 — Visibilidade do Relógio de Brasília no botão compacto (`< 640px`)
- **Localização:** `src/components/navigation/AutoHideSidebar.tsx` (linhas 281–287)
- **Observação:** `<BrasiliaLiveClock compact />` usa `hidden sm:inline-block`, ficando oculto em `393px` enquanto o menu está recolhido.
- **Ação sugerida:** Validar com a proprietária do produto se prefere manter o botão minimalista (`MENU`) no mobile ou exibir também o horário compacto (`MENU · HH:MM`) na pílula.

---

## 3. Pontos Validados e Conformes em `393×852px`

- **Botão `MENU` recolhido × Cabeçalho:** O botão fixo ocupa `y: 20px..60px` (`top-5 left-5`), enquanto o `<header>` inicia em `y: 80px` (`pt-20`), garantindo `20px` de respiro sem colisão.
- **Fallback vertical (`< 768px`):** `HorizontalMagazineEngine` desativa corretamente o pinning horizontal via `gsap.matchMedia()` e limpa `transform`, mantendo rolagem vertical fluida.
- **Tela 02 (`HomeSection`):** Nome completo (`text-4xl`), função (`text-sm`), pílulas de idiomas e colofão quebram linha naturalmente via `flex-wrap` sem overflow horizontal; interação de toque (`onClick`) é corretamente isolada do hover (`pointerType === "mouse"`).

---

## 4. Fluxo SDD Recomendado para Execução Futura

Conforme `AGENTS.md`:
1. Priorizar os itens do backlog (`MOB-01` a `MOB-05`) na Issue do GitHub em `IngridHNobrega/portifoliobaoba`.
2. Criar e aprovar a spec `specs/10-melhorias-mobile/spec.md` + `plan.md` em `portfoliodocs`.
3. Implementar em branch dedicada `feat/10-melhorias-mobile` no repositório `portifoliobaoba`, validando visualmente em `393×852px` e executando `npm run lint`, `npx tsc --noEmit` e `npm run build`.
