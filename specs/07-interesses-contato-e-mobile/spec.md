# Spec 07 — Galeria de Interesses Pessoais, Hub de Contato WORK e Polimento Mobile (F16, F17, F18)

- **Feature ID:** `07-interesses-contato-e-mobile`
- **Branch de código:** `feat/07-interesses-contato-e-mobile`
- **Funcionalidades do Catálogo:** **F16** (`PersonalInterestsGallery`), **F17** (`WorkTogetherSection`) e fechamento completo de **F18** (`MobileVerticalFallback`)
- **Skills Aplicadas:** Skill 02 (Morphismo Framer Motion nos links de contato + `useReducedMotion`), Skill 04 (Design System + Apple P&B `strokeWidth={1.5}`), Skill 05 (Responsividade `< 768px` sem conflito de scroll)
- **Status:** Aguardando aprovação da proprietária

---

## 1. Objetivo

Completar as duas últimas telas de conteúdo do portfólio editorial e finalizar o polimento responsivo mobile:
1. **Tela 06 — Interesses Pessoais (`F16`):** Retomar o scroll horizontal apresentando as **5 categorias aprovadas** (*Arte & Pintura*, *Escrita e Leitura*, *Viagem*, *Teatro* e *Confeitaria*) com suas descrições exatas, fotos reais convertidas e micro-ícones Apple P&B;
2. **Tela 07 — Contato (`F17`):** Implementar a seção **`WORK`** com cartões/links clicáveis estilizados com morphismo (*E-mail* com botão discreto de cópia, *Telefone*, *LinkedIn*, *GitHub* e *Instagram*);
3. **Polimento Final de F18 (`MobileVerticalFallback`):** Garantir espaçamento seguro sob o botão compacto de menu (`top-5 left-5 z-50`) em todas as seções abaixo de `768px`, sem sobreposição de cabeçalhos nem overflow lateral.

---

## 2. Requisitos Funcionais e Técnicos

### RF-07.1 — Galeria de Interesses Pessoais (`F16`)
- A Tela 06 (`06-interesses`) utiliza `widthMode="auto"` no `MagazinePage` para exibir as 5 categorias em spreads editoriais horizontais contínuos no desktop (`>= 768px`) — **sem `overflow-y: auto` interno** — e em blocos verticais responsivos no mobile (`< 768px`).
- Cada categoria de `portfolioData.interests` exibe:
  - Ícone Apple P&B (`lucide-react`, `#141413`, `strokeWidth={1.5}`):
    - `arte-pintura` → `Palette`
    - `escrita-leitura` → `BookOpen`
    - `viagem` → `Compass`
    - `teatro` → `Drama`
    - `confeitaria` → `CakeSlice`
  - Título e descrição exatamente conforme `DADOS_CONSOLIDADOS.md` (incluindo Confeitaria: `"Amo confeitar para família e amigos e às vezes faço brigadeiros para vender."`);
  - Todas as fotos reais da categoria em molduras curvilíneas (`rounded-[20px]`, borda `--border-subtle`, fundo `--surface-card`), usando `next/image` com `sizes` otimizados e micro-elevação sutil ao passar o mouse (`useReducedMotion()` respeitado).

### RF-07.2 — Hub de Contato Clicável (`WorkTogetherSection` — `F17`)
- A Tela 07 (`07-contato`) exibe o título oficial **`WORK`** em `Plus Jakarta Sans` (`font-extrabold tracking-[-0.03em]`).
- Lista interativa de contatos estilizada com morphismo Framer Motion (`MORPH_SPRING`, `whileHover`/`whileTap` respeitando `useReducedMotion()`) e ícones Apple P&B (`strokeWidth={1.5}`, `#141413`):
  1. **E-mail:** `ingridhnobrega@gmail.com` (`mailto:`) + botão auxiliar discreto para copiar o e-mail para a área de transferência (`Copy` → `Check` por 2s);
  2. **Telefone:** `+55 61993430701` (`tel:+5561993430701`);
  3. **LinkedIn:** `https://www.linkedin.com/in/ingrid-nóbrega` (nova aba, `noopener noreferrer`);
  4. **GitHub:** `https://github.com/IngridHNobrega` (nova aba, `noopener noreferrer`);
  5. **Instagram:** `https://www.instagram.com/hannanobregga?...` (nova aba, `noopener noreferrer`).

### RF-07.3 — Polimento Responsivo Mobile (`F18`)
- Garantir `pt-20 md:pt-10` (ou `md:pt-12`) nos cabeçalhos das seções em mobile (`< 768px`) para que o botão flutuante `Menu` da `AutoHideSidebar` nunca colida visualmente com o fólio editorial (`01 / 08`..`08 / 08`).
- Verificar que todas as 8 telas fluem verticalmente sem overflow horizontal em viewports estreitos (`375px`) e mantêm todas as interações acessíveis ao toque (hover fallback, dual-foto, pop-ups de projeto, cópia de e-mail e retorno ao início).

---

## 3. Critérios de Aceite Verificáveis

- [ ] `npm run lint`, `npx tsc --noEmit` e `npm run build` passam com **0 erros**.
- [ ] As 5 categorias de interesses (*Arte & Pintura*, *Escrita e Leitura*, *Viagem*, *Teatro* e *Confeitaria*) exibem todas as 16 fotos reais e descrições exatas de `DADOS_CONSOLIDADOS.md` com ícones Apple P&B (`strokeWidth={1.5}`).
- [ ] A Tela 07 exibe a chamada **`WORK`** e todos os links de contato clicáveis com morphismo Framer Motion, ícones Apple P&B e ação funcional de copiar e-mail.
- [ ] Nenhum elemento de `06-interesses` ou `07-contato` utiliza `overflow-y: auto` dentro do trilho horizontal.
- [ ] Em mobile (`< 768px`), nenhuma seção tem cabeçalho sobreposto pelo botão compacto de menu e todas as 8 telas são navegáveis ao toque.
- [ ] Todas as 18 funcionalidades (`F01` a `F18`) de `VISAO_DE_PRODUTO.md` estão 100% implementadas na `main`.
