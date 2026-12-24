# Olá, eu sou o Tony Max 👋

**Logística, Estoque & Automação Operacional · Python · IA Aplicada · React/TypeScript · Dados**  
📍 Grande Florianópolis, SC · 🎓 Ciência da Computação (UNISUL) · 🪖 Ex-Militar do Exército Brasileiro (4 anos — 19º GAC)

> Uno **vivência real de chão de estoque e centro de distribuição** com **engenharia de software, dados e agentes de IA** para eliminar trabalho manual, reduzir falhas operacionais e construir ferramentas de baixíssima fricção para equipes reais.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Tony%20Max-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/tony-max-da-silva-costa/)
[![Email](https://img.shields.io/badge/Email-tonymaxonline%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:tonymaxonline@gmail.com)

---

## 🚀 Projetos Públicos em Destaque

| Projeto | Foco | Stack Principal | Acesso |
|---|---|---|---|
| **[Match Tech](https://github.com/MatchDock/match-tech)** *(Voluntariado · Hackathon Tech Floripa / Python Floripa 2026)* | Plataforma comunitária de matchmaking de equipes para hackathons (Skills Radar, Oráculo com IA e Squads) | React 19, TypeScript, Tailwind v4, Firebase, Google Gemini, Express, Zod | [App ao vivo](https://match-tech-floripa.vercel.app/) |
| **[Leitor de Inventário 2.0](https://github.com/YnotMax/inventario2.0)** | App mobile/web multi-inventário com scanner EAN/QR, validação cadastral e modo offline sincronizado com Google Sheets | React, Vite, Web Audio API, Google Apps Script | [App ao vivo](https://inventario2-0-gamma.vercel.app) |
| **[Módulo de Recebimento na Doca (WMS Core)](https://github.com/YnotMax/M-dulo-de-Recebimento-na-Doca)** | Conferência cega touch-friendly, captura DANFE/XML SEFAZ e auditoria de divergências | React 18, TypeScript, Vite, Tailwind CSS | [App ao vivo](https://recebemento-doca.vercel.app) |
| **[Bolsa de Materiais](https://github.com/YnotMax/-Bolsa-de-materiais)** *(Desafio 14 · Tech Floripa)* | Almoxarifado compartilhado para evitar compras redundantes (RDE) e calcular impacto ESG (CO₂ poupado) | Node.js, Express, React, TypeScript, MongoDB, Prisma | [App ao vivo](https://bolsa-de-materiais.vercel.app) |
| **[Pipeline ETL de Controle de Ponto](https://github.com/YnotMax/extrair-dados-planilha-back)** | Engenharia de dados em Python: transforma planilhas corporativas *wide* (`.xlsx`/`.csv`) em JSON *long* enriquecido | Python 3.10+, Pandas, OpenPyXL | [Código](https://github.com/YnotMax/extrair-dados-planilha-back) |
| **[Logistics Manager](https://github.com/YnotMax/Game-Logistica2)** | Simulador top-down de Centro de Distribuição modelando Curva ABC, Picking, Cadeia Fria e FEFO | React 18, TypeScript, PixiJS 8, Vite | [Código](https://github.com/YnotMax/Game-Logistica2) |
| **[Battle Board](https://github.com/YnotMax/battle-bord)** | Plataforma de analytics e motor de AI Coaching com 10 níveis de diagnóstico e crawlers automatizados | Next.js 16, React 19, Supabase PostgreSQL, Python | [App ao vivo](https://albionguilda.vercel.app) |
| **[Roadmap Interativo de Logística](https://github.com/YnotMax/logi-study-paths)** | Trilha gamificada com 24 cursos de Supply Chain (WMS, RDC 430, Power BI, PDCA) | React 18, TypeScript, React Flow, shadcn/ui | [App ao vivo](https://roadmapdelogistica.vercel.app) |

---

## 🔒 Cases Reais de Operação & Ops Tech *(Arquitetura Privada / LGPD)*

Projetos aplicados a operações reais cujo código e planilhas permanecem privados por confidencialidade corporativa e proteção de dados:

- **🤖 Assistente Operacional de Estoque e Compras com IA *(Implantação de Filial)***  
  Arquitetura local-first (**Hermes Agent + skills determinísticas em Python + Supabase sincronizado ao ERP Bimer + Composio**) operando diretamente nos canais que a equipe já usa (**WhatsApp, Google Chat, Gmail, Drive, Sheets e Telegram**). Consultas de estoque entre filiais, tradução de pedidos informais para códigos oficiais do ERP, consolidação mensal de compras e briefing matinal rodando **2 meses por menos de US$ 5 em API**.
- **📦 Suíte Ops Tech para Hub Logístico de Alto Volume *(~80 colaboradores/turno · ~722k pacotes/semana)***  
  1. **Central Operacional de Docas & Intervalos:** Python + Upstash Redis + Vercel — Mapa de 5 zonas, motor anti-erro **Heijunka 25%** (Teoria das Restrições + Skill Tiers S/A/B/C), Visão Gerencial de HC, Painel TV Andon e exportação A4/XLSX.  
  2. **People Analytics 100% Client-Side (LGPD):** React/TypeScript + SheetJS — Absenteísmo (toggle INSS/LIC), Early Turnover (`<=30/60/90d`), Scorecard de Agências, Simulador de ROI e Modo Anonimizado no navegador.  
  3. **Painel de Produtividade & 1:1:** Next.js/TypeScript zero-backend — KPIs por hora, histórico multi-dias e exportação pronta para WhatsApp (PNG, PDF A4 vetorial e CSV).
- **📱 App Mobile/Tablet de Inventário EAN + QR Code Bluetooth**  
  Leitura dupla (EAN + QR patrimonial) via câmera ou leitor Bluetooth, validação cadastral contra ERP, modo offline resiliente e sincronização em tempo real com Google Sheets via Google Apps Script.
- **🛡️ S.I.G.L.A. — ERP de Almoxarifado, Reposição & Tesouraria *(Projeto Pessoal · 158 commits · 216 testes)***  
  Python 3.13 + Discord.py v2 + Supabase PostgreSQL + React 18 + Google Sheets + OCR + Agente de IA para controle automatizado de estoque, auditoria e fluxo de caixa.

---

## 🛠️ Stack & Domínios

- **Operações & Logística:** Controle de Inventário, WMS, ERP Bimer, Estruturação de Estoque, Picking, Previsão de Demanda, Compras, Recebimento/NF-e, Gestão à Vista (Andon), Heijunka & Teoria das Restrições.
- **Automação, Dados & IA:** Python, Pandas, OpenPyXL, ReportLab, Agentes de IA (Hermes Agent, Tool Calling, MCP), Google Gemini, Composio, Google Apps Script, SQL / Supabase (PostgreSQL).
- **Desenvolvimento Web:** TypeScript, React, Next.js, Node.js, Express, Tailwind CSS, Prisma, MongoDB, Firebase, Vercel, Docker, Git.
