# Olá, me chamo Henry Ribeiro dos Santos Cardoso

### Software Engineer | Backend, Distributed Systems, GenAI & AppSec

Engenheiro de Software focado em **sistemas distribuídos de alta concorrência**, **agentes de IA Generativa com guardrails (OWASP LLM / LGPD)**, **engenharia de dados (Data Lakehouse)** e **AppSec / Purple Team**. Trabalho com Clean Architecture em **Python (FastAPI, PySpark)**, **TypeScript (React, Next.js, Node/Bun)** e **Flutter/Dart (Offline-First)**, com forte base em **PostgreSQL Internals (MVCC, HOT)**, **Redis (locks distribuídos com Lua)** e observabilidade.

---

### Stack Principal

<p align="center">
  <a href="https://skillicons.dev">
    <img src="https://skillicons.dev/icons?i=python,fastapi,postgres,redis,ts,react,nextjs,nodejs,bun,flutter,dart,docker,aws,azure,elasticsearch,grafana,prometheus,sentry,linux,githubactions&perline=10" alt="Stack Principal" />
  </a>
</p>

- **Backend & Sistemas Distribuídos:** Python 3.12, FastAPI, SQLModel, asyncpg, Node.js, Bun, TypeScript, REST, WebSockets
- **Bancos de Dados & Cache:** PostgreSQL 16 (MVCC, HOT, PgBouncer, `SELECT FOR UPDATE`), Redis (locks atômicos com Lua), OracleDB, SQLite/Drift
- **IA Generativa & Guardrails:** Google Gemini API (`google-genai`), Function Calling determinístico, Structured Outputs (Pydantic v2), Sanitização de PII (LGPD / ZDR), OWASP Top 10 LLM
- **Engenharia de Dados:** PySpark, Arquitetura Medalhão (Bronze/Silver/Gold), DuckDB (`httpfs`), MinIO S3, Azure Databricks (Lakeflow), Streamlit
- **Frontend & Mobile:** Flutter & Dart (Isolates, Drift Offline-First), React, Vite, Next.js, Tailwind CSS
- **Segurança, Cloud & Observabilidade:** Elasticsearch/Kibana SIEM (ECS 8.x, MITRE ATT&CK), SOAR (`iptables`), OpenTelemetry, Prometheus, Grafana, Sentry, Docker, AWS, Azure, Fedora Linux, GitHub Actions

---

### Experiência Profissional

#### **Engenheiro de Software / Backend Developer** — Brassol *(Jul 2026 – Presente)*
*Brasília-DF (Remoto)*
- Arquitetura e desenvolvimento de APIs e microsserviços em Python/FastAPI para e-commerce web e aplicativo mobile.
- Integração e sincronização de dados entre APIs modernas e sistemas corporativos com OracleDB.
- Modelagem e otimização de consultas em PostgreSQL 16, além de camadas de cache e locks distribuídos via Redis.
- Observabilidade com OpenTelemetry, Prometheus, Grafana e Sentry, com esteiras de CI/CD, linting estrito e testes automatizados com Pytest.

#### **Desenvolvedor Full Stack** — T4B *(Abr 2025 – Presente)*
*Brasília-DF*
- Desenvolvimento de frontend escalável de produto SaaS com React, Vite e TypeScript, reduzindo o tempo de carregamento e build em 20%.
- Implementação de APIs RESTful com Node.js, Bun e Express, gerando ganho de performance em consultas de 30%.
- Migração e monitoramento de infraestrutura na AWS (EC2, S3, RDS), com otimização de custos operacionais em 15%.

#### **Desenvolvedor C/C++ & Sistemas Embarcados** — Evolve *(Fev 2019 – Dez 2024)*
*Brasília-DF*
- Programação em baixo nível e firmware para microcontroladores ESP32 em soluções de IoT e telemetria de sensores.
- Testes de integração, depuração de memória/concorrência e documentação técnica de arquitetura.

#### **Software Engineer / Automação** — Conecta Tecnologias *(Jan 2021 – Fev 2023)*
*Brasília-DF*
- Scripts de automação em Python para rotinas de backup e integridade de dados operacionais.
- Desenvolvimento e suporte de sistema web interno para controle e abertura de chamados técnicos.

---

### Projetos em Destaque

#### [Motor Transacional ACID de Alta Concorrência](https://github.com/Londrik/motor-transacional-acid)
Mecanismo de liquidação contábil e reserva de recursos sob alta contenção, com garantia ACID sem *dual-write* via **Transactional Outbox Pattern** e Ledger Append-Only com idempotência.
- **Destaques:** Otimização de MVCC em PostgreSQL (`fillfactor = 80` para HOT updates), locks distribuídos no Redis com script Lua e serialização pessimista (`SELECT FOR UPDATE`); benchmark k6 em *hot accounts* (240 req/s, 0% de falhas).
- **Stack:** FastAPI, PostgreSQL 16, Redis (Lua), asyncpg, k6, OpenTelemetry.

#### [Purple Team Defense Platform (SIEM & SOAR)](https://github.com/Londrik/purple_team_defense_platform)
Laboratório defensivo *closed-loop* em Fedora Linux combinando emulação de ataques, normalização de logs no Elastic Common Schema (ECS 8.x), regras MITRE ATT&CK no Kibana e contenção automatizada via kernel firewall.
- **Destaques:** Coleta com Filebeat em ambiente SELinux Enforcing, alertas via webhook autenticado e serviço SOAR em FastAPI aplicando bloqueio imediato via `iptables` (`PURPLE_JAIL`) com trilha de auditoria JSON.
- **Stack:** Python, FastAPI, Elasticsearch 8, Kibana SIEM, Filebeat ECS, Netfilter/`iptables`, Fedora Linux.

#### [Agentes de IA Corporativos com Guardrails & LGPD](https://github.com/Londrik/poc-relatorios-ia)
Pipeline corporativo de geração de relatórios com IA operando sob Clean Architecture, com proteção contra vazamento de PII e Prompt Injection.
- **Destaques:** Mascaramento determinístico via Regex para CPF/CNPJ (LGPD / OWASP LLM02), bloqueio de Prompt Injection (OWASP LLM01) com fallback local, geração de relatórios PDF (`fpdf2`) e interface interativa em Streamlit.
- **Stack:** Python, FastAPI, Google GenAI SDK (Gemini), Pydantic v2, Streamlit, Pytest.

#### [Azure / S3 Data Lakehouse (Medallion Architecture)](https://github.com/Londrik/azure-lakehouse-reviews)
Data Lakehouse analítico ponta a ponta implementando a arquitetura Medalhão (Bronze, Silver e Gold) para ingestão escalável e consultas analíticas vetorizadas.
- **Destaques:** ETL batch com PySpark 3.5 sobre MinIO S3 (Parquet/Snappy com particionamento Hive), camada analítica com DuckDB via `httpfs` (*pushdown queries* direto do S3) e dashboard em Streamlit + Plotly.
- **Stack:** PySpark 3.5, DuckDB, MinIO S3, Databricks Lakeflow, Streamlit, Plotly.

#### [Offline-First Enterprise Asset Management Engine](https://github.com/Londrik/offline_first_asset_app)
Aplicação mobile corporativa em Flutter/Dart projetada para operação em campo sem conectividade (*air-gapped*), com persistência local transacional e sincronização eventual determinística.
- **Destaques:** Banco local SQLite via Drift ORM, fila de mutações (Outbox FIFO) com resolução de conflitos HTTP 409, processamento pesado em Dart Isolates (zero UI jank) e documentação C4 Model.
- **Stack:** Flutter, Dart, Drift (SQLite), Isolates, Clean Architecture, GitHub Actions.

---

### Formação & Certificações

- **Bacharelado em Engenharia de Software** — Universidade Católica de Brasília (UCB) | *6º Período · CRA: 9,2*
- **Técnico em Desenvolvimento de Sistemas** — SENAI Gama | *Em andamento (Abr 2026 – Nov 2027)*
- **Certificações & Trilhas:** Microsoft Certified Azure AI Fundamentals (AI-900), AWS Certified Cloud Practitioner, Microsoft Learn (SC-200, AI-102, DP-203/DP-700, PL-300), PortSwigger Web Security Academy, DeepLearning.AI

---

### Estatísticas do GitHub

<p align="center">
  <img src="https://streak-stats.demolab.com/?user=Londrik&theme=tokyonight&hide_border=true" alt="Streak do GitHub" height="170" />
  <img src="https://github-readme-stats-fast.vercel.app/api/top-langs/?username=Londrik&layout=compact&theme=tokyonight&hide_border=true&langs_count=6&hide=javascript,html,css,jupyter%20notebook,tex&cache_seconds=1800" alt="Linguagens mais usadas" height="170" />
</p>

<p align="center">
  <img src="https://github-readme-stats-fast.vercel.app/api?username=Londrik&show_icons=true&theme=tokyonight&hide_border=true&include_all_commits=true&cache_seconds=1800" alt="Estatísticas Gerais do GitHub" height="170" />
</p>

---

### Vamos nos conectar?

<p align="center">
  <a href="https://www.linkedin.com/in/henryribeiro">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="https://londrik.github.io/Curriculo_Henry/">
    <img src="https://img.shields.io/badge/Currículo-0F172A?style=for-the-badge&logo=read-the-docs&logoColor=white" alt="Currículo Online" />
  </a>
  <a href="mailto:henry.ribeiro2005@gmail.com">
    <img src="https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail" />
  </a>
  <a href="https://wa.me/556196852499">
    <img src="https://img.shields.io/badge/WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp" />
  </a>
</p>
