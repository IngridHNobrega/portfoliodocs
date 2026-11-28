# Dados Consolidados e Aprovados (Passo 0 — Fonte Única da Verdade)

Todos os textos, URLs, decisões de assets e correções abaixo foram validados e aprovados pela proprietária (**Ingrid Hanna de Oliveira Nóbrega**) no Passo 0. **Regra de Zero Invenção:** nenhum componente de código pode alterar ou inventar conteúdo fora deste documento.

---

## 1. Identidade & Repositórios

- **Nome completo:** `INGRID HANNA DE OLIVEIRA NÓBREGA`
- **Monograma / Nome curto:** `HANNA NÓBREGA`
- **Função / Título profissional:** `DESENVOLVEDORA JÚNIOR / INTELIGÊNCIA ARTIFICIAL / MACHINE LEARNING`
- **GitHub username:** `IngridHNobrega`
- **Repositório de código:** `portifoliobaoba` (local: `portifoliobaoba/`)
- **Repositório de documentos (pasta independente dentro do repo de código):** `portfoliodocs` (local: `portifoliobaoba/portfoliodocs/`)

---

## 2. Assets Visuais Principais

- **Pasta de originais (intocada):** `portifoliobaoba/imgs/`
- **Conversão autorizada:** Cópias otimizadas em `.webp`/`.jpg` geradas para `public/images/` a partir dos originais (incluindo conversão dos `.HEIC` para compatibilidade cross-browser).
  - **Baobá:** `imgs/principais/baoba.jpg` → `public/images/principais/baoba.jpg` (renderizado com `mix-blend-mode: multiply` sobre `--bg-cream`)
  - **Foto séria:** `imgs/principais/fotoperfil1.jpg` → `public/images/principais/fotoperfil1.jpg`
  - **Foto divertida:** `imgs/principais/fotoperfil2.heic` → `public/images/principais/fotoperfil2.jpg`

- **Assets Visuais Principais — Frases interativas ao clicar nos Baobás:**
  - **Baobá de Abertura (Tela 01):** `"plantando tecnologia como quem planta baobás, pensando em séculos"`
  - **Baobá de Fechamento (Tela 08):** `"código como raiz. futuro como sombra"`
  - **Crédito abaixo de ambas (pulando uma linha):** `"Baobab à Mohéli" (1863), de Désiré Charnay`

---

## 3. Home

- **Idiomas exibidos abaixo da função:**
  - `PT — Nativo`
  - `FR — Fluente`
  - `EN — Avançado`
  - `NL (Nederlands) — Básico`
- **Tecnologias exibidas no rodapé da Home (`PortfolioStackColophon`):**
  - `Next.js, TypeScript, Tailwind CSS, GSAP, Framer Motion, Lenis`

---

## 4. Projetos de TI (5 Projetos)

### Projeto 01 — Susana
> **Regra ortográfica obrigatória:** Em todos os textos visíveis e legendas, escrever sempre **Susana** (com **S** e **um único N**). A URL técnica mantém o endereço real do GitHub Pages.

- **ID:** `projeto-01`
- **Nome:** `Susana`
- **Resumo curto (card):** `Interface conversacional inteligente integrada ao Meu SUS Digital`
- **Problema:** O acesso a informações sobre serviços, unidades, vacinas e fluxos do SUS no Distrito Federal (SES-DF) exigia navegação lenta em portais governamentais e interpretação de PDFs e tabelas técnicas, gerando barreiras de acesso e incerteza para o cidadão.
- **Onde atuei:** Atuei como Product Owner e responsável pela Validação Clínica (Residência em IA — Instituto Eldorado): curadoria das fontes oficiais da SES-DF e Ministério da Saúde, definição de requisitos e personas, condução de entrevistas de campo, organização documental do repositório e garantia de conformidade ética e LGPD.
- **Dificuldades:** Tratar linguagem popular e regionalismos das 33 Regiões Administrativas do DF, consolidar informações de 383 unidades de saúde e garantir segurança clínica estrita (impedindo diagnósticos ou prescrições médicas) em conformidade com a LGPD.
- **Como foi resolvido:** Desenvolvimento integrando motor RAG com NLU em português, foco em guardrails clínicos (fail-closed).
- **Pop-up 1 (imagem):** Tela inicial do SUS Digital com a assistente virtual Susana (`docs/images/image.png` do repositório oficial, copiada para `public/images/projetos/susana-home.png`)
- **Pop-up 2 (imagem):** Identidade visual da assistente Susana (`susana-ui/public/images/suzanna-hero.webp` do repositório oficial, copiada para `public/images/projetos/susana-hero.webp`)
- **Pop-up 3 (link):** Página do projeto — `https://andre-atlas.github.io/SUSANNA-HEALTHCHECK/`

### Projeto 02 — Estação Meteorológica
- **ID:** `projeto-02`
- **Nome:** `Estação Meteorológica`
- **Resumo curto (card):** `Pipeline DevOps e IaC na AWS para validação de dados climáticos`
- **Problema:** O provisionamento manual de infraestrutura em nuvem e a falta de validação automatizada para logs climáticos elevavam o risco de erros de configuração, divergências entre ambientes e perda de rastreabilidade.
- **Onde atuei:** Desenvolvimento completo do projeto: script de validação de dados em Python (`validar_dados.py`), provisionamento declarativo de Amazon S3 via Terraform (`us-east-1`), containerização em Docker e esteira de CI/CD no GitHub Actions.
- **Dificuldades:** Garantir validação automática de código Python e de infraestrutura (`terraform validate`) antes de qualquer integração na branch principal, além de assegurar portabilidade e imutabilidade do ambiente via containers.
- **Como foi resolvido:** Entrega em duas fases evolutivas: automação de infraestrutura (Terraform + AWS S3) com CI no GitHub Actions na Fase 1, seguida pela containerização multicamada em Docker (`python:3.9-slim`), versionamento de imagem e simulação de entrega contínua (CD) na Fase 2.
- **Pop-up 1 (ilustração):** Logo oficial do Terraform (apenas ilustração limpa, sem adições pessoais) — `public/images/projetos/terraform-logo.svg`
- **Pop-up 2 (ilustração):** Logo oficial do Docker (apenas ilustração limpa, sem adições pessoais) — `public/images/projetos/docker-logo.svg`
- **Pop-up 3 (link):** Repositório GitHub — `https://github.com/IngridHNobrega/estacao-meteorologica-v2`

### Projeto 03 — meu primeiro RAG
- **ID:** `projeto-03`
- **Nome:** `meu primeiro RAG`
- **Resumo curto (card):** `Compreendendo a Lógica por trás de um RAG`
- **Problema:** Modelos de linguagem não têm acesso a documentos locais ou informações inéditas e, sem contexto fornecido no prompt, não conseguem responder com precisão a perguntas sobre dados específicos fora do seu treinamento.
- **Onde atuei:** Implementação completa de um pipeline prático de In-Context RAG em Python integrado à API do Google Gemini (`google-generativeai`), gerenciamento seguro de chave via `python-dotenv` e criação do notebook comparativo (`demonstracao_rag.ipynb`).
- **Dificuldades:** Estruturar as etapas de Recuperação, Aumento e Geração de forma clara e didática, orientando o modelo a responder estritamente com base no documento local sem inventar informações.
- **Como foi resolvido (comparativo lado a lado no card):**
  - **Pergunta:** `"Qual é o nome da capivara do rei de Atlântida e o que ela come?"`
  - **Com contexto (RAG):** `"Jurema, e o prato favorito dela é lasanha de cogumelos."`
  - **Sem contexto (LLM puro):** `"Não existe uma capivara oficial na história do Rei de Atlântida..."`
- **Pop-up 1 (print gerado do notebook real):** Execução com contexto RAG em `demonstracao_rag.ipynb` — `public/images/projetos/rag-notebook-com-contexto.png`
- **Pop-up 2 (print gerado do notebook real):** Execução sem contexto (LLM puro) em `demonstracao_rag.ipynb` — `public/images/projetos/rag-notebook-sem-contexto.png`
- **Pop-up 3 (link):** Repositório GitHub — `https://github.com/IngridHNobrega/meu-primeiro-rag`

### Projeto 04 — LANDING PAGE VIDRAÇARIA
- **ID:** `projeto-04`
- **Nome:** `LANDING PAGE VIDRAÇARIA`
- **Resumo curto (card):** `Landing Page comercial`
- **Problema:** A RP Carvalho Vidraçaria (RP Atacadão) precisava de uma vitrine digital rápida, otimizada para SEO local no DF e orientada à conversão de visitantes em pedidos de orçamento diretamente no WhatsApp.
- **Onde atuei:** Desenvolvimento front-end completo com Next.js 14 (App Router), TypeScript, Tailwind CSS e Framer Motion, incluindo design em Glassmorphism, seções de conversão (Hero, métricas, tabela comparativa, catálogo filtrável, avaliações, FAQ) e geração dinâmica de mensagens para WhatsApp (`utils/whatsapp.ts`).
- **Dificuldades:** Equilibrar efeitos visuais de Glassmorphism (`backdrop-blur`) e animações com carregamento rápido (< 3s) e construir um catálogo filtrável de vidros e forros de PVC com envio contextualizado do modelo escolhido para o WhatsApp.
- **Como foi resolvido:** Entrega de uma landing page responsiva de alta conversão, com catálogo visual otimizado via `next/image`, botão flutuante pulsante (FAB) e fluxo de orçamento direto para o WhatsApp oficial da empresa.
- **Pop-up 1 (imagem):** Tela inicial em Glassmorphism — RP Atacadão (`imgs/projetos/landingpage2.jpg` → `public/images/projetos/vidracaria-hero.jpg`)
- **Pop-up 2 (imagem):** Catálogo filtrável de serviços com CTA para WhatsApp (`imgs/projetos/landingpage1.jpg` → `public/images/projetos/vidracaria-catalogo.jpg`)
- **Pop-up 3 (link):** Repositório GitHub — `https://github.com/IngridHNobrega/RP-CARVALHO-ATACADAO`

### Projeto 05 — CULTIVA
- **ID:** `projeto-05`
- **Nome:** `CULTIVA`
- **Resumo curto (card):** `Aplicativo com IA que ajuda jovens adultos e estudantes a transformar bons hábitos em decisões simples e sustentáveis em Nutrição, Saúde Física, Saúde Mental e Estudos (ODS 3 e 4)`
- **Problema:** Jovens adultos e estudantes têm dificuldade para conciliar alimentação, atividade física e estudos em rotinas concorrentes, agravada pelo alto esforço de registro em apps tradicionais e pela baixa confiabilidade técnica de informações sobre saúde nas redes sociais.
- **Onde atuei:** Atuei como Product Owner e em Engenharia de IA e Dados (tratativa de dados e documentos) no Grupo 12 (Residência em IA — Instituto Eldorado), conduzindo o alinhamento de produto, a curadoria, limpeza, normalização e estruturação do corpus documental científico para o pipeline RAG, além do acompanhamento dos contratos de dados e da avaliação de qualidade das respostas.
- **Dificuldades:** Tratar issues relacionadas à busca incorreta no RAG, conduzir decisões arquiteturais e de infraestrutura (como a avaliação entre pgvector e ChromaDB) para aprimorar a qualidade da busca e o tempo de resposta, e cumprir os prazos de entrega sem atrasos — superados por meio da melhoria do corpus e de busca externa em sites confiáveis predefinidos via web scraping.
- **Como foi resolvido:** Construção do Consultor Científico de Nutrição com RAG Híbrido (ChromaDB persistente + embeddings multilíngues 384d + BM25 via RRF), base curada de 21 fontes oficiais aprovadas (1.818 trechos rastreáveis), API FastAPI, benchmark automatizado e site de documentação em MkDocs Material.
- **Pop-up 1 (imagem):** Arquitetura e fluxo do sistema RAG do CULTIVA (`docs/assets/arquitetura/arquitetura-fluxo-v2.png` de `Documentacao-Cultiva` → `public/images/projetos/cultiva-arquitetura.png`)
- **Pop-up 2 (imagem):** Pipeline de ingestão do corpus científico e rastreabilidade (`docs/assets/arquitetura/ingestao-corpus.png` de `Documentacao-Cultiva` → `public/images/projetos/cultiva-ingestao.png`)
- **Pop-up 3 (link):** Documentação oficial do CULTIVA — `https://cultiva-challenge-2-residencia-ia.github.io/Documentacao-Cultiva/`

---

## 5. Quem Sou Eu (Técnico)

- **Título da seção:** `SOBRE MIM: A tecnologia como meio e não como fim`
- **Texto longo (mantido integralmente):**

> Comecei na TI por curiosidade. Não gostava da ideia de que o mundo estava sendo moldado e construído por ferramentas que eu não entendia absolutamente nada e que as pessoas que as dominavam teriam o poder de ditar o futuro da humanidade. Eu queria fazer parte disso, queria usar a minha capacidade, que até aquele momento não era nada técnica, para construir um mundo mais justo e mais sustentável de se viver.
>
> Eu não dominava nenhuma stack, nem tinha grandes conhecimentos em matemática ou física, mas tinha vontade de resolver problemas reais de pessoas reais, sabendo que a tecnologia seria a minha mais forte aliada. E isso bastou para eu começar, me aperfeiçoar e chegar até aqui.
>
> Me formei em Análise e Desenvolvimento de Sistemas pela PUCRS e decidi dar continuidade à minha formação em Ciência da Computação pela Universidade do Distrito Federal. Queria entender a computação para além das suas aplicações, conhecer os fundamentos que sustentam aquilo que desenvolvemos e ter cada vez mais autonomia sobre as minhas escolhas técnicas.
>
> Hoje, sou residente em Software e Inteligência Artificial pelo Instituto Eldorado, onde tenho a oportunidade de trabalhar com problemas reais, desenvolver soluções em equipe e aprender com pessoas que possuem conhecimentos e formas de pensar muito diferentes das minhas. Tenho me aprofundado na engenharia de IA, no desenvolvimento de agentes inteligentes, em sistemas RAG, automações, engenharia de contexto, análise de dados e arquitetura de software, sem deixar de lado os estudos em infraestrutura, DevOps, testes e qualidade de código.
>
> Acredito que desenvolver uma boa solução começa muito antes de escrever a primeira linha de código. Gosto de entender o contexto de um problema, questionar as suas origens, conhecer as necessidades de quem o vivencia e investigar diferentes possibilidades de resolvê-lo. Não quero desenvolver uma solução com inteligência artificial simplesmente porque posso, mas porque consigo compreender onde, como e por que ela faz sentido.
>
> Parte da minha forma de trabalhar também vem das experiências que tive fora da tecnologia. Morar em outros países, aprender novos idiomas, conviver com diferentes culturas e trabalhar diretamente com pessoas me ensinaram muito sobre comunicação, autonomia, adaptação e a importância de saber ouvir. São conhecimentos que carrego comigo para dentro da engenharia de software.
>
> Tenho um interesse especial pela interseção entre tecnologia, sustentabilidade e desenvolvimento social. Quero explorar como a inteligência artificial e a computação podem contribuir para uma utilização mais consciente dos recursos, para a democratização do conhecimento e para a melhoria da qualidade de vida das pessoas.
>
> Ainda tenho muito a aprender, e essa é uma das coisas que mais me entusiasma na área que escolhi. Quanto mais conhecimento técnico adquiro, mais possibilidades enxergo de transformar aquilo que antes eram apenas inquietações em soluções concretas. A curiosidade que me trouxe até a tecnologia continua sendo a mesma que me faz querer ir cada vez mais longe.

---

## 6. Frase Estática do Meio (`PinnedTypographicInterlude`)

- **Texto:** `"O benefício número um da tecnologia da informação é o fato de permitir que as pessoas façam o que desejam fazer. Ela permite que as pessoas sejam criativas. Permite que as pessoas sejam produtivas. Permite que as pessoas aprendam coisas que antes pensavam não ser possível aprender e, por isso, em um certo sentido, tudo tem a ver com potencial."`
- **Autor:** `Steve Ballmer, antigo Diretor Executivo da Microsoft`

---

## 7. Interesses Pessoais (5 Categorias)

1. **Arte / Pintura**
   - **Descrição:** `"A pintura é uma das minhas formas de expressão e de exercitar a criatividade."`
   - **Fotos:** `imgs/pinturas/pintura.jpg`
2. **Escrita e Leitura**
   - **Descrição:** `"Sempre tive curiosidade em entender o mundo e o comportamento humano. Encontro na leitura, principalmente na filosofia, novas formas de pensar e questionar aquilo que acredito saber. Uso a escrita para organizar ou desorganizar pensamentos, ainda sou 100% adepta ao papel e caneta."`
   - **Fotos:** `imgs/leituras/anotacoes1.JPG`, `anotacoes2.JPG`, `livros1.JPG`, `livros3.JPG`
3. **Viagem**
   - **Descrição:** `"Morar em outros países e conhecer diferentes culturas me fez perceber que existem inúmeras formas de viver e enxergar o mundo. Gosto de conhecer lugares, aprender idiomas, entender os costumes locais e descobrir o que existe para além da realidade em que cresci."`
   - **Fotos:** `imgs/paisagens/paisagem1–6.HEIC` (convertidas para `.jpg`), `paisagem7.JPG`
4. **Teatro**
   - **Descrição:** `"A forma de arte que me torna mais sensível, criativa e verdadeira."`
   - **Fotos:** `imgs/teatro/teatro.jpg`
5. **Confeitaria**
   - **Descrição:** `"Amo confeitar para família e amigos e às vezes faço brigadeiros para vender."`
   - **Fotos:** `imgs/confeitaria/doces1–3.HEIC` (convertidas para `.jpg`)

---

## 8. Vamos Trabalhar Juntos (`WorkTogetherSection`) & Redes

- **Chamada (aba/seção de contatos):** `WORK`
- **E-mail:** `ingridhnobrega@gmail.com`
- **Telefone:** `+55 61993430701`
- **LinkedIn:** `https://www.linkedin.com/in/ingrid-nóbrega`
- **GitHub:** `https://github.com/IngridHNobrega`
- **Outras redes (barra lateral):** Instagram — `https://www.instagram.com/hannanobregga?jplx=dXg1d293bzI3c2U5&utm_source=qr`
