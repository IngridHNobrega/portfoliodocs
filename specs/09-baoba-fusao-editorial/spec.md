# Spec 09 — Refatoração Editorial do Baobá (Fusão, Fade-out na Base e Respiro)

- **Feature ID:** `09-baoba-fusao-editorial`
- **Branch de código:** `style/09-baoba-fusao-editorial`
- **Funcionalidade Afetada:** **F02** (`BaobaBookendSection` — Telas 01 e 08)
- **Status:** Aprovada (solicitação direta da proprietária)

---

## Requisitos

1. **Fusão com o Fundo (`mix-blend-mode: multiply`):**
   - Aplicar `mix-blend-mode: multiply` com ajuste suave de opacidade (`0.9`) e contraste (`1.06`) para que o Baobá pareça impresso na textura creme `#F4EFE6`.
2. **Transição Suave na Base (Fade-out):**
   - Aplicar máscara CSS (`mask-image` e `-webkit-mask-image` com `linear-gradient` multi-stop) dissolvendo suavemente a base do tronco em transparência total na altura do botão `EXPLORAR PORTFÓLIO` / `VOLTAR AO INÍCIO`, eliminando completamente o corte reto inferior.
3. **Profundidade, Respiro e Responsividade:**
   - Reposicionar e escalar o container da árvore (`aspect-[1270/1600]`, `h-[74vh]` mobile / `md:h-[82vh]` desktop com respiro superior `pt-14 md:pt-16`) e aplicar máscara horizontal complementar dissolvendo os cortes retos dos galhos laterais.
4. **Frases Interativas ao Clicar nos Baobás:**
   - **Tela 01 (Baobá de abertura):** clicar na árvore revela suavemente na lateral direita, em tipografia pequena, fina (`font-light`) e sem marcações/caixas: `"plantando tecnologia como quem planta baobás, pensando em séculos"`.
   - **Tela 08 (Baobá de fechamento):** clicar na árvore revela na lateral direita no mesmo estilo delicado: `"código como raiz. futuro como sombra"`.
