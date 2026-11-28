# Spec 08 — Refinamentos Visuais (Revisão da Proprietária)

- **Feature ID:** `08-refinamentos-visuais`
- **Branch de código:** `fix/08-refinamentos-visuais`
- **Funcionalidades Afetadas:** **F02** (`BaobaBookendSection`), **F07** (`InteractiveColorTypography`), **F15** (`PinnedTypographicInterlude`)
- **Status:** Aprovada (solicitação direta da proprietária após revisão visual)

---

## Correções Solicitadas

1. **Home — Nome Completo (`F07`):**
   - Cada palavra de `INGRID HANNA DE OLIVEIRA NÓBREGA` permanece em preto forte (`#141413`) por padrão.
   - Somente a palavra sobre a qual o mouse passa (`hover`) muda para sua cor exclusiva da paleta oficial (`INGRID` → pêssego `#E07A48`, `HANNA` → lavanda `#7C6AE6`, `DE` → céu `#3B82F6`, `OLIVEIRA` → sálvia `#2E9B73`, `NÓBREGA` → pêssego `#E07A48`).
   - Enquanto o mouse não estiver sobre uma palavra, ela permanece preta (`#141413`); ao sair o mouse, retorna suavemente ao preto.
2. **Baobá — Sem Fundo Branco, Preto Puro, Folha Cheia e Crescimento no Scroll (`F02`):**
   - Extrair o desenho original do Baobá (`imgs/principais/baoba.jpg`) para PNG com fundo 100% transparente (`alpha = 0`) e traço estritamente preto (`#141413`), eliminando qualquer diferença de cor em relação ao bege `#F4EFE6`.
   - Expandir o Baobá para preencher toda a folha editorial (`100vw × 100vh`) e animar seu crescimento suave (`scale` ancorado nas raízes) à medida que o usuário faz scroll lateral, fazendo os galhos aumentarem de tamanho na transição.
3. **Frase Estática — Folha 100vw Exata, Zero Gap Bege, Simetria Esquerda=Direita e Mini Baobá (`F15`):**
   - Substituir o rótulo `"PAUSA CONTEMPLATIVA"` no cabeçalho da Tela 05 pelo **mini Baobá** (traço preto transparente).
   - Tornar a Tela 05 fisicamente `100vw` exato (eliminando 100% do espaço bege vazio extra), executando a pausa contemplativa na timeline de 3 trechos do `HorizontalMagazineEngine` com distância simétrica exata em pixels entre a escrita e as páginas 4 e 6, centralizada horizontal e verticalmente.
4. **Projetos — Títulos em Caixa Alta (`F11`):**
   - Padronizar todos os 5 títulos dos projetos em **CAIXA ALTA** (`SUSANA`, `ESTAÇÃO METEOROLÓGICA`, `MEU PRIMEIRO RAG`, `LANDING PAGE VIDRAÇARIA`, `CULTIVA`).
5. **Sobre Mim — Centralização Vertical, Capitular Cursiva, Recuo de Parágrafo e Foto Porta Giratória (`F14`):**
   - Centralizar verticalmente o conjunto título + retrato + 3 colunas editoriais no enquadramento da Tela 04.
   - Aplicar recuo editorial padrão na primeira linha (`indent-8`) dos parágrafos e primeira letra do primeiro parágrafo em fonte cursiva grande (`Great Vibes`, capitular de revista).
   - Animar o `DualPersonaPortrait` em 3D (`rotateY: 0deg → 180deg`, `preserve-3d`, `backface-visibility: hidden`) sincronizado ao scroll via `gsap.ticker`, alternando entre a foto séria e a foto divertida como uma **porta giratória**.
