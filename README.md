# portfoliodocs — Documentação SDD do Portfólio Editorial Baobá

Repositório independente de documentação, governança e especificações **SDD (Spec-Driven Development)** do portfólio de **Ingrid Hanna de Oliveira Nóbrega**.

## Documentos Principais

- [`VISAO_DE_PRODUTO.md`](./VISAO_DE_PRODUTO.md) — Visão oficial do produto, matriz de referências, mapa das 8 telas, catálogo F01–F18 e tokens do Design System.
- [`AGENTS.md`](./AGENTS.md) — Regras operacionais, workflow SDD + Git/DevOps e skills técnicas obrigatórias.
- [`DADOS_CONSOLIDADOS.md`](./DADOS_CONSOLIDADOS.md) — Fonte única da verdade com todos os dados pessoais, projetos, interesses e assets aprovados pela proprietária no Passo 0.

## Roadmap SDD (Branches & Especificações)

Cada funcionalidade nasce como uma spec aprovada em `specs/<id>-<feature>/` antes da abertura da branch correspondente no repositório de código (`portifoliobaoba`).

| ID | Branch de Código | Funcionalidades (F01–F18) | Status |
| :--- | :--- | :--- | :--- |
| **01** | `feat/01-fundacao-tokens-e-ci` | Fundação Next.js/TS/Tailwind, Tokens Design System, Assets, Dados Tipados, CI GitHub Actions e **F01** (`AmbientLightGlows`) | Concluída (PR #1) |
| **02** | `feat/02-motor-scroll-e-baoba` | **F09** (`HorizontalMagazineEngine`), **F10** (`SplitViewContinuousScrub`), **F02** (`BaobaBookendSection`) e base de **F18** (`MobileVerticalFallback`) | Concluída (PR #2) |
| **03** | `feat/03-barra-lateral-e-navegacao` | **F03** (`AutoHideSidebar`), **F04** (`BrasiliaLiveClock`), **F05** (`DirectAnchorJump`), **F06** (`SharedElementMorphism`) | Concluída (PR #3) |
| **04** | `feat/04-home-interativa` | **F07** (`InteractiveColorTypography`), Idiomas e **F08** (`PortfolioStackColophon`) | Concluída (PR #4) |
| **05** | `feat/05-projetos-revista-e-tri-popup` | **F11** (`ProjectSquircleCard`), **F12** (`ClickGatedTriPopup`), **F13** (`ScrollToDismissPopups`) | Concluída (PR #5) |
| **06** | `feat/06-quem-sou-eu-e-frase-estatica` | **F14** (`EditorialBioColumns` & `DualPersonaPortrait`), **F15** (`PinnedTypographicInterlude`) | Concluída (PR #6) |
| **07** | `feat/07-interesses-contato-e-mobile` | **F16** (`PersonalInterestsGallery` incl. Confeitaria), **F17** (`WorkTogetherSection`), polimento final de **F18** (`MobileVerticalFallback`) | Aprovada — em implementação |
