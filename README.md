# Olá, eu sou o Tony Max 👋

**Logística, Estoque & Automação Operacional · Engenharia de Dados · Python · IA Aplicada · React/Next.js/TypeScript**  
📍 Grande Florianópolis, SC · 🎓 Ciência da Computação (UNISUL) · 🪖 Ex-Militar do Exército Brasileiro (4 anos — 19º GAC)

> Uno **vivência real de chão de estoque e centro de distribuição** com **engenharia de software, dados e agentes de IA** para destravar informações presas em telas/planilhas arcaicas, automatizar decisões complexas e entregar ferramentas rápidas, visuais e exportáveis para quem está na operação.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Tony%20Max-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/tony-max-da-silva-costa/)
[![Email](https://img.shields.io/badge/Email-tonymaxonline%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:tonymaxonline@gmail.com)

---

## 🏆 Carros-Chefe em Operações Reais, Dados & IA *(Arquitetura Privada / LGPD)*

Sistemas construídos e validados em rotina real de operação (mantidos privados por confidencialidade corporativa e LGPD):

- **🤖 Ecossistema de Estoque, Compras & Inventário Rápido com IA *(Vulp Air)***  
  Arquitetura local-first (**Hermes Agent + skills determinísticas em Python + Supabase sincronizado ao ERP Bimer + Composio**) operando direto no **WhatsApp, Google Chat e E-mail** dos técnicos (zero carga cognitiva, **< US$ 5 em 2 meses de API**). Integra **módulo mobile/Bluetooth de aceleração de inventário (EAN + QR patrimonial)** com validação cadastral instantânea, consulta de estoque entre filiais, tradução de pedidos informais para códigos do ERP, fechamento automático de compras do mês e briefing matinal.  
  ↳ *Vitrine pública completa (6 módulos + PostgreSQL/Supabase + Copiloto IA + MCP Python, com catálogo 100% sintético):* **[Sistema de Almoxarifado & IA](https://github.com/YnotMax/sistema-almoxarifado-ia)** ([Demo ao vivo](https://sistema-almoxarifado-ia.vercel.app))

- **⚙️ Central Operacional InHub — Motor de Escalas, Docas & Regras CLT/Heijunka**  
  Python + Upstash Redis + ReportLab + OpenPyXL. Ingere a **planilha de presença da empresa inteira**, filtra apenas o efetivo do turno/dia (matching fonético + LDAP/Lenel) + `Colar Triagem` incremental, e calcula automaticamente ondas de intervalo cruzando **horário real de chegada, limite legal CLT de 6h, blindagem de docas críticas, faltas do dia (Heijunka 25% sobre presentes) e nível de produtividade (Skill Tiers S/A/B/C)** — exportando **PDF A4 de 1 página, Excel `.xlsx` multi-abas, Painel TV Andon e Visão Gerencial de HC**.

- **📊 Painel de Produtividade & Feedback 1:1 *(Fim dos Prints Confusos no Grupo)***  
  Next.js 15 + React 19 + TypeScript 5 (`localStorage` zero-backend). Substitui prints manuais cheios de números difíceis de ler por um parser inteligente de `Ctrl+A / Ctrl+C` direto da tela do sistema: higieniza anomalias, isola fluxos fora da meta, descarta horas parciais para não distorcer a média, **cruza histórico de vários dias** e exporta **Card Coletivo PNG, Card Individual 1:1, Relatório PDF A4 vetorial pesquisável e CSV para Excel**.

- **🎬 Fábrica de Vídeos Didáticos Programáticos *(Onboarding & Reforço Operacional)***  
  Remotion 4 + Modelos 3D CC0 (`@remotion/three`) + Faster-Whisper + **Servidor MCP próprio em Python puro (`muse-bridge`)** + TTS offline (Kokoro). Centraliza o conhecimento de processos da empresa em um cérebro enxuto para economizar tokens e gera vídeos interativos em 1080p com **componentes LEGO 3D/React reutilizáveis** entre vídeos e 100% editáveis via código ou estúdio visual.  
  ↳ *Repositório público MIT + 8 vídeos Full HD 1080p renderizados:* **[YnotMax/fabrica-videos-didaticos](https://github.com/YnotMax/fabrica-videos-didaticos)** ([Ver Vídeos 1080p](https://github.com/YnotMax/fabrica-videos-didaticos/releases/tag/v1.0.0))

- **📈 People Analytics & Diagnóstico de Absenteísmo 100% Client-Side *(LGPD)***  
  React + TypeScript + SheetJS. Processa no navegador planilhas legadas de chamada diária (**52 abas · 1.290+ colaboradores**), detecta mudanças de colunas mês a mês, reconstrói setores históricos sobrescritos, calcula Absenteísmo geral/setorial, Early Turnover (`<=30/60/90d`), Fator Bradford e **exporta Workbook `.xlsx` de 4 abas com Modo Anonimizado LGPD**.

---

## 🌍 Projetos Públicos — Comunidade, Hackathons & Engenharia Competitiva

| Projeto | Contexto & Engenharia | Stack | Links |
|---|---|---|---|
| **[Match Tech](https://github.com/MatchDock/match-tech)** | **Voluntariado (Python Floripa / Hackathon Tech Floripa 2026)** · Autor principal (69+ commits). Plataforma aberta de matchmaking de equipes em **Clean Architecture** com Skills Radar, listas virtualizadas e Oráculo IA. | React 19, TypeScript, Tailwind v4, Firebase, Google Gemini, Express, Zod | [App ao vivo](https://match-tech-floripa.vercel.app/) |
| **[Fábrica de Vídeos Didáticos](https://github.com/YnotMax/fabrica-videos-didaticos)** | Geração programática de treinamentos operacionais em Full HD 1080p com **41 modelos 3D CC0**, componentes LEGO reutilizáveis e sincronia palavra a palavra via Whisper (**inclui 8 vídeos completos renderizados**). | Remotion 4, Three.js, React, TypeScript, Python, Faster-Whisper | [8 Vídeos 1080p](https://github.com/YnotMax/fabrica-videos-didaticos/releases/tag/v1.0.0) |
| **[Bolsa de Materiais](https://github.com/YnotMax/-Bolsa-de-materiais)** | **Hackathon Desafio 14 (Equipe Multicultural/Internacional)** · Almoxarifado compartilhado com **Reserva Virtual transacional**, alerta de ociosidade antes de compras (RDE) e cálculo ESG ($\text{CO}_2\text{e}$). | Node.js, Express, React 19, TypeScript, MongoDB, Prisma | [App ao vivo](https://bolsa-de-materiais.vercel.app) |
| **[Sistema de Almoxarifado & IA](https://github.com/YnotMax/sistema-almoxarifado-ia)** | Sistema Full-Stack completo (6 módulos operacionais + Copiloto IA interativo + PostgreSQL/Supabase + Servidor MCP Python + offline-first) com catálogo 100% sintético (297 materiais + 90 ativos). | React 18, Vite, Supabase PostgreSQL, Python (Starlette/MCP), SheetJS, Web Audio API | [Demo ao vivo](https://sistema-almoxarifado-ia.vercel.app) |
| **[Battle Board & AI Coaching](https://github.com/YnotMax/battle-bord)** | Diagnóstico estatístico de fragilidades coletivas e individuais em combates competitivos, com crawlers automatizados e AI Coaching de 10 níveis. | Next.js 16, React 19, Supabase PostgreSQL, Python | [App ao vivo](https://albionguilda.vercel.app) |
| **[EnergIA Landing Page 3D](https://github.com/YnotMax/EnergIA-Landingpage2)** + **[Design System](https://github.com/YnotMax/EnergIA-Design-System)** | **Contribuição Voluntária** · Design System vivo (11 seções) criado para guiar decisões de marca/UI + Landing Page 3D interativa em WebGL (**Three.js**) com Light/Dark Mode. | React 19, TypeScript, Three.js, Motion, Tailwind v4 | [Site 3D](https://energia-psi.vercel.app) · [Design System](https://energ-ia-design-system.vercel.app) |

---

## ⚔️ Engenharia Aplicada a Hobbies Competitivos & IA Multi-MCP

- **🛡️ S.I.G.L.A. — ERP Logístico, Visão Computacional & Tesouraria de Guilda Top Ranking *(Privado · 158 commits · 216 testes)***  
  Python 3.13 + Discord.py v2 + Gemini Vision / Local OCR + Pillow + Supabase PostgreSQL + React 18. Lê fotos de mortes postadas no Discord via OCR, valida na API oficial do Albion Online, agrupa pedidos por jogador, notifica pagamentos, **cruza Demanda × Estoque dos Baús (MRP)** gerando lista líquida de compras para o tesoureiro evitar itens repetidos e calcula o **custo exato por jogador e por fim de semana de guerra**.
- **🎮 Pipeline 3D Multi-MCP Automatizado**  
  Orquestração local onde o agente (**Antigravity**) conecta simultaneamente via **MCP** o **ComfyUI** (geração 3D GPU), **Blender** (malha, rig e pivô) e **Unreal Engine** para construir assets e cenas de jogo automaticamente no PC.

---

## 🛠️ Stack Principal

- **Operações & Logística:** Controle de Inventário, WMS, ERP Bimer, Estruturação de Estoque, Previsão de Demanda, Compras/NF-e, Gestão à Vista (Andon), Heijunka, Teoria das Restrições & Regras Operacionais/CLT.
- **Engenharia de Dados, Automação & IA:** Python, Agentes de IA (Hermes Agent, MCP Servers em Python, Google Gemini, Composio), Faster-Whisper, Remotion, OpenPyXL, ReportLab, SheetJS, Google Apps Script, SQL / Supabase (PostgreSQL), Upstash Redis.
- **Full-Stack Web:** TypeScript, React 19, Next.js 15/16, Node.js, Express, Tailwind CSS, MongoDB / Prisma, Firebase, Docker, Git, Vercel.
