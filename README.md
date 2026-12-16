<div align="center">

# EWERTON GRIGORIO
### Software Builder · Full-Stack, Data & AI-Assisted Engineering

[![Location](https://img.shields.io/badge/Location-Salvador,%20BR-transparent?style=flat-square&logo=google-maps&logoColor=white)](#)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Ewerton%20Grigorio-transparent?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/ewerton-grigorio-941793289)
[![Mail](https://img.shields.io/badge/Contact-tcg76223@gmail.com-transparent?style=flat-square&logo=microsoft-outlook&logoColor=white)](mailto:tcg76223@gmail.com)

*Self-taught builder shipping multi-tenant SaaS, mobile apps and automation — spec-first, test-heavy, AI-orchestrated.*

</div>

<br/>

## ▍ Executive Summary

Autodidata, aprendo construindo. Hoje desenho e entrego sistemas completos: do modelo de dados com isolamento por empresa no próprio banco (Row Level Security) ao app Android, passando por API documentada, tempo real, livro-razão financeiro e CI. Trabalho com especificação antes do código (PRD, modelo de dados, contratos de API, matriz de permissões e registro de decisões em ADR) e com IA como parte da engenharia: o Claude Code coordena o trabalho e delega revisões e tarefas a outros modelos.

---

## ▍ Engineering Stack

| Domain | Technologies |
| :--- | :--- |
| **Languages** | ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white) ![SQL](https://img.shields.io/badge/SQL%20·%20PL%2FpgSQL-336791?style=flat-square&logo=postgresql&logoColor=white) |
| **Backend & APIs** | ![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-005571?style=flat-square&logo=fastapi&logoColor=white) ![OpenAPI](https://img.shields.io/badge/OpenAPI%203.1-6BA539?style=flat-square&logo=openapiinitiative&logoColor=white) ![SSE](https://img.shields.io/badge/Realtime-SSE-000000?style=flat-square) |
| **Data & Storage** | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL%2018-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![PostGIS](https://img.shields.io/badge/PostGIS-2C5D8F?style=flat-square) ![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white) ![Valkey](https://img.shields.io/badge/Valkey-DC382D?style=flat-square&logo=redis&logoColor=white) ![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=flat-square&logo=python&logoColor=white) |
| **Frontend & Mobile** | ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white) ![Expo](https://img.shields.io/badge/Expo%20·%20React%20Native-000020?style=flat-square&logo=expo&logoColor=white) ![Android](https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white) |
| **Security** | ![RLS](https://img.shields.io/badge/Postgres%20RLS-multi--tenant-4169E1?style=flat-square) ![MFA](https://img.shields.io/badge/MFA-TOTP-555555?style=flat-square) ![Crypto](https://img.shields.io/badge/AES--256--GCM%20·%20argon2id-555555?style=flat-square) ![LGPD](https://img.shields.io/badge/LGPD-by%20design-555555?style=flat-square) |
| **Testing & Quality** | ![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white) ![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white) ![Testcontainers](https://img.shields.io/badge/Testcontainers-291A3F?style=flat-square) ![Biome](https://img.shields.io/badge/Biome-60A5FA?style=flat-square&logo=biome&logoColor=white) ![oxlint](https://img.shields.io/badge/oxlint-555555?style=flat-square) |
| **DevOps & Tooling** | ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) ![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white) ![pnpm](https://img.shields.io/badge/pnpm%20·%20Turborepo-F69220?style=flat-square&logo=pnpm&logoColor=white) ![Gradle](https://img.shields.io/badge/Gradle%20KTS-02303A?style=flat-square&logo=gradle&logoColor=white) |
| **AI Engineering** | ![Claude Code](https://img.shields.io/badge/Claude%20Code-D97757?style=flat-square&logo=anthropic&logoColor=white) ![Codex](https://img.shields.io/badge/Codex-412991?style=flat-square&logo=openai&logoColor=white) ![Gemini](https://img.shields.io/badge/Gemini%20CLI-8E75B2?style=flat-square&logo=googlegemini&logoColor=white) ![MCP](https://img.shields.io/badge/MCP-servers-555555?style=flat-square) |

---

## ▍ Key Systems

> *"A teoria inspira, mas é a prática de tentar, errar e otimizar que constrói ecossistemas reais."*

### 01. FoodFlow · *Multi-tenant SaaS for last-mile delivery operations* · 🔒 private
Plataforma de operação e fechamento logístico para operadores de entrega que atendem restaurantes: central em tempo real, despacho com fila por loja, app do entregador, portal da loja e fechamento semanal automático de lojas e entregadores.
* **Arquitetura:** monólito modular em monorepo (pnpm + Turborepo); multiempresa com **Row Level Security forçado** no PostgreSQL, testado contra vazamento entre empresas; tempo real com **Server-Sent Events** + registro de mudanças com `LISTEN/NOTIFY` e reenvio por `Last-Event-ID`.
* **Financeiro:** **livro-razão em partidas dobradas**, dinheiro em centavos inteiros, motor de preços puro (faixas por distância, adicionais, diária e mínimo garantido), extratos imutáveis e ajustes com aprovação por segunda pessoa.
* **Segurança:** login com MFA TOTP obrigatório por papel, bloqueio progressivo, dados pessoais cifrados com **AES-256-GCM** e índice cego por HMAC, auditoria na mesma transação, `Idempotency-Key`, `If-Match` e paginação por cursor.
* **Mobile:** app Android em Expo com fila de ações offline sem duplicação, localização só durante o turno e ofertas com prazo.
* **Qualidade:** testes com PostgreSQL real (Testcontainers), teste de interface ponta a ponta (Playwright), carga de 600 entregas/hora, semana simulada batendo centavo a centavo, restauração de backup e 36 ADRs.
* **Em andamento:** reescrita do backend em **Go** (binário único, OpenAPI 3.1 gerado do código, argon2id, sessão opaca, migrations com checksum e trava).
* **Stack:** `TypeScript` `NestJS` `Better Auth` `PostgreSQL 18 + PostGIS` `Valkey` `React + Vite` `Expo` `Go` `Vitest` `Playwright` `GitHub Actions`

### 02. Agenda Escolar · *School-to-parents communication platform* · 🔒 private
Registro de aulas, atividades e tarefas com aviso aos responsáveis e cadastro por QR Code, pensado para crescer de uma turma para a escola inteira.
* **Stack:** `TypeScript` `React` `React Router` `Vite` `Supabase (PostgreSQL + PL/pgSQL)` `Vercel` `oxlint`

### 03. Central Fiesta · *Android launcher + pt-BR voice assistant for a car head unit* · 🔒 private
Transforma um celular Android na central multimídia do carro: substitui a tela inicial, liga com a ignição pela energia do carregador e traz o **Jarvis**, assistente de voz em português que navega pelo Waze, controla música, faz ligações e registra abastecimentos e trocas de óleo (média km/l e próxima troca).
* **Stack:** `Kotlin` `Android` `Gradle KTS` `Speech recognition` `Android Intents` `GPS` · APK distribuído por GitHub Releases

### 04. IPTV Player · *Local IPTV player* · 🔒 private
Player de IPTV que roda localmente com servidor Node próprio e interface web.
* **Stack:** `Node.js` `JavaScript` `Vitest (coverage v8)` `Playwright` `Biome` `GitHub Actions`

### 05. [Jogos de Matemática](https://github.com/Ewerton-cg/jogos-matematica) · *Educational games* · public
Três jogos educativos para 6º e 7º ano (Escape Room, Construa sua Cidade e Feira das Boas Escolhas), feitos para as aulas de matemática que dou como voluntário. Também: [Corrida de Decimais e Frações](https://github.com/Ewerton-cg/corrida-decimais-fracoes).
* **Stack:** `HTML5` `CSS3` `JavaScript`, sem dependências

### 06. Central Multi-IA · *AI orchestration workspace*
Ambiente no VS Code em que o Claude Code atua como coordenador e delega tarefas e revisões a outros modelos (Codex, Gemini), reutilizável entre projetos e sem APIs pagas.
* **Stack:** `Claude Code` `Codex CLI` `Gemini CLI` `MCP`

### Earlier builds
* **Sentinel Crawler:** motor assíncrono de extração de dados com foco em resiliência. `Python` `Playwright` `Asyncio`
* **Gestão-Bot v5:** monitoramento contínuo com alertas de anomalias no celular. `FastAPI` `Telegram SDK`
* **Keep-alive de banco:** rotina agendada no GitHub Actions que mantém um banco Supabase do plano gratuito ativo. `GitHub Actions` `cron` `Supabase RPC`

---

## ▍ How I Build

* **Spec first:** PRD, modelo de dados, contratos de API e matriz de permissões antes da primeira linha de código; cada decisão registrada em ADR.
* **Issue → branch → PR:** toda tarefa começa numa Issue, segue em branch `<tipo>/<numero>-<slug>` com Conventional Commits e entra pela `main` só via Pull Request com CI verde.
* **Testes contra o real:** banco de verdade em container nos testes, testes de interface ponta a ponta e testes de carga antes de declarar uma fase pronta.
* **IA com revisão cruzada:** um modelo implementa, outro revisa; achados entram no ADR da etapa.

---

## ▍ System Telemetry

<div align="center">

  [![GitHub Streak](https://streak-stats.demolab.com/?user=Ewerton-cg&theme=transparent&hide_border=true&ring=58a6ff&fire=58a6ff&currStreakLabel=ffffff&sideLabels=8b949e&dates=8b949e&currStreakNum=ffffff&sideNums=ffffff)](https://github.com/Ewerton-cg)

  <br/>

  [![GitHub Stats](https://github-readme-stats.vercel.app/api?username=Ewerton-cg&show_icons=true&count_private=true&theme=transparent&hide_border=true&title_color=ffffff&text_color=8b949e&icon_color=58a6ff)](https://github.com/Ewerton-cg)
  [![Top Langs](https://github-readme-stats.vercel.app/api/top-langs/?username=Ewerton-cg&layout=compact&theme=transparent&hide_border=true&title_color=ffffff&text_color=8b949e)](https://github.com/Ewerton-cg)

</div>
