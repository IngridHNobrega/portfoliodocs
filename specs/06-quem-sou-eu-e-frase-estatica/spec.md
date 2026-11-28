# Spec 06 — Quem Sou Eu em Colunas + Dual-Foto e Frase Estática Fixada (F14, F15)

- **Feature ID:** `06-quem-sou-eu-e-frase-estatica`
- **Branch de código:** `feat/06-quem-sou-eu-e-frase-estatica`
- **Funcionalidades do Catálogo:** **F14** (`EditorialBioColumns` & `DualPersonaPortrait`) e **F15** (`PinnedTypographicInterlude`)
- **Skills Aplicadas:** Skill 01 (Pinned Interlude no ponto médio do fluxo horizontal), Skill 02 (Morphismo/transição suave + `useReducedMotion`), Skill 04 (Design System + Apple P&B), Skill 05 (Layout editorial de texto longo em colunas horizontais sem `overflow-y: auto`)
- **Status:** Aguardando aprovação da proprietária

---

## 1. Objetivo

Implementar a transição do universo técnico para o universo humano do portfólio:
1. **Tela 04 — Quem Sou Eu (`F14`):** Apresentar integralmente o texto biográfico de 8 parágrafos em **colunas editoriais horizontais sem qualquer caixa com `overflow-y: auto`**, acompanhado do retrato **Dual-Foto (`DualPersonaPortrait`)** alternando suavemente entre a foto séria e a foto divertida;
2. **Tela 05 — Frase Estática (`F15`):** Criar a pausa contemplativa fixada em `z-20` no ponto médio do portfólio, mantendo a citação de Steve Ballmer centralizada e estática durante uma janela calculada de scroll antes de retomar o deslocamento lateral rumo aos Interesses Pessoais.

---

## 2. Requisitos Funcionais e Técnicos

### RF-06.1 — Biografia em Colunas Editoriais Sem Conflito de Scroll (`F14`)
- A Tela 04 (`04-quem-sou-eu`) utiliza `widthMode="auto"` no `MagazinePage` para se estender horizontalmente no desktop (`>= 768px`) sem criar caixas com `overflow-y: auto` (Skill 05).
- Exibe o título oficial: `SOBRE MIM: A tecnologia como meio e não como fim` (`font-extrabold tracking-[-0.03em]`).
- Distribui todos os **8 parágrafos integrais** de `portfolioData.about.paragraphs` em **colunas editoriais lado a lado** no fluxo horizontal (desktop: 3 colunas tipográficas bem respiradas; mobile `< 768px`: fluxo vertical em coluna única), preservando 100% do texto sem cortes nem invenções.

### RF-06.2 — Retrato Dual-Foto (`DualPersonaPortrait` — `F14`)
- Renderiza um quadro editorial curvilíneo (`rounded-[24px]`, borda `--border-subtle`) exibindo:
  - Estado padrão: foto séria (`/images/principais/fotoperfil1.jpg`);
  - Estado alternado: foto divertida (`/images/principais/fotoperfil2.jpg`).
- Alternância suave com crossfade (Framer Motion, respeitando `useReducedMotion()`) ativada ao **passar o mouse (`hover` em desktop)** ou ao **clicar/tocar** no retrato/botão discreto (com ícone Apple P&B `Camera` / `Sparkles`, `strokeWidth={1.5}`, `#141413`).

### RF-06.3 — Interstício de Frase Estática Fixada (`PinnedTypographicInterlude` — `F15`)
- A Tela 05 (`05-frase-estatica`) ocupa `widthMode="auto"` com janela de pausa contemplativa calculada no desktop (`md:w-[210vw]`, sendo `100vw` de viewport + `110vw` de janela de pausa fixa).
- Enquanto o trilho horizontal percorre essa janela (`sectionLeft` até `sectionLeft + pauseSpan`), o painel tipográfico interno em `z-20` permanece **visualmente fixo e centralizado na viewport** (via contra-translação sincronizada ao progresso real do motor horizontal), exibindo:
  - A citação integral: `"O benefício número um da tecnologia da informação é o fato de permitir que as pessoas façam o que desejam fazer. Ela permite que as pessoas sejam criativas. Permite que as pessoas sejam produtivas. Permite que as pessoas aprendam coisas que antes pensavam não ser possível aprender e, por isso, em um certo sentido, tudo tem a ver com potencial."`
  - A autoria: `Steve Ballmer, antigo Diretor Executivo da Microsoft`
  - Uma linha fina e minimalista de progresso contemplativo indicando o avanço da pausa antes de o scroll lateral ser retomado rumo à Tela 06 (*Interesses Pessoais*).
- Em mobile (`< 768px`) ou com `prefers-reduced-motion`, exibe a citação centralizada com elegância sem travar a rolagem.

---

## 3. Fora de Escopo desta Branch

- Tela 06 — Galeria de Interesses Pessoais (Pintura, Escrita e Leitura, Viagem, Teatro, Confeitaria) — Feature 07
- Tela 07 — Hub de Contato (`WORK`) e polimento mobile final — Feature 07

---

## 4. Critérios de Aceite Verificáveis

- [ ] `npm run lint`, `npx tsc --noEmit` e `npm run build` passam com **0 erros**.
- [ ] Todos os 8 parágrafos de *Quem Sou Eu* são exibidos integralmente em colunas editoriais no fluxo horizontal, **sem nenhum elemento com `overflow-y: auto`**.
- [ ] O `DualPersonaPortrait` alterna suavemente entre `fotoperfil1.jpg` (séria) e `fotoperfil2.jpg` (divertida) via hover (desktop) e clique/toque (desktop/mobile/teclado).
- [ ] Na Tela 05 (`05-frase-estatica`), a citação de Steve Ballmer permanece fixada e centralizada em `z-20` durante a janela de pausa do scroll horizontal e retoma suavemente o deslocamento lateral para a Tela 06.
- [ ] O salto direto pela barra lateral (`DirectAnchorJump`) continua levando com precisão às seções 04, 05, 06, 07 e 08 após a expansão horizontal das Telas 04 e 05.
- [ ] Em mobile (`< 768px`), ambas as telas fluem verticalmente com ótima legibilidade.
