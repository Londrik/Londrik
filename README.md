# Olá, me chamo Henry Ribeiro dos Santos Cardoso

### Software Engineer | Distributed Systems, GenAI, Data Lakehouse & AppSec

Engenheiro de Software com sólida vivência no ciclo completo de engenharia distribuída, integrando **Agentes de Inteligência Artificial Generativa (LLMs)**, **microsserviços transacionais ACID de alta concorrência** e pipelines analíticos de **Big Data & Data Lakehouse**. Especialista em Clean Architecture com Python (FastAPI, PySpark), TypeScript (React, Vite, Node, Bun) e Flutter/Dart (Isolates, Drift Offline-First). Domínio aprofundado em PostgreSQL Internals (MVCC, HOT, PgBouncer), bancos em memória (Redis Locks com Lua), Azure Databricks (Lakeflow Jobs/Pipelines) e orquestração de segurança defensiva (Purple Team SIEM e conformidade rigorosa com OWASP Top 10 LLM e LGPD).

---

### Tecnologias & Competências

<p align="center">
  <a href="https://skillicons.dev">
    <img src="https://skillicons.dev/icons?i=python,fastapi,django,flask,postgres,mysql,mongodb,cassandra,redis,supabase,elasticsearch,kafka,pytorch,tensorflow,sklearn,ts,react,nextjs,tailwind,nodejs,express,nestjs,bun,dart,flutter,kotlin,swift,java,spring,c,cpp,rust,rabbitmq,graphql,sentry,grafana,prometheus,docker,kubernetes,aws,azure,gcp,cloudflare,git,github,githubactions,gitlab,linux,kali,debian,ubuntu&perline=14" alt="Stack Tecnológica" />
  </a>
</p>

- **Linguagens:** Python 3.12, TypeScript, Dart, Java, C/C++, Rust, Delphi, PHP, Kotlin, Swift
- **Backend & Runtimes:** FastAPI, SQLModel, asyncpg, Node.js, Bun, Express, NestJS, Spring Boot, Django, Flask
- **IA Generativa & Agentes:** Gemini API, Function Calling determinístico, Sanitização de PII (ZDR), RAG Vetorizado, OWASP Top 10 LLM
- **Engenharia de Dados & BI:** Azure Databricks (Lakeflow, Unity Catalog), PySpark (Medallion Architecture), DuckDB (pushdown/httpfs), MinIO S3, Power BI (DAX)
- **Bancos de Dados & Cache:** PostgreSQL 16 (MVCC internals, HOT, PgBouncer), Redis 7.2 (Redlock, scripts Lua), OracleDB, MySQL, MongoDB, Cassandra, Supabase, Drift (SQLite)
- **Mobile & Frontend:** Flutter & Dart (Isolates, Drift Offline-First, BLoC), React, Vite, Next.js, Vue, Angular, Tailwind CSS, Bootstrap
- **Mensageria & Observabilidade:** RabbitMQ, GraphQL, WebSockets, OpenTelemetry, Prometheus, Grafana, Sentry
- **Segurança, Cloud & DevOps:** Fedora Linux (SELinux, iptables), SIEM (Elasticsearch, Microsoft Sentinel SC-200), SAST/DAST (Ruff, Bandit), Docker, AWS (EC2, S3, RDS), Azure, GCP, Cloudflare, CI/CD (GitHub Actions, GitLab CI/CD)

---

### Experiência Profissional

#### **Engenheiro de Software / Backend Developer** — Brassol *(Jul 2026 – Presente)*
*Brasília-DF (Remoto)*
- Arquitetura e desenvolvimento de microsserviços SaaS utilizando Python e FastAPI, garantindo baixa latência para frontend web e app mobile em Flutter.
- Engenharia de integração e sincronização de dados entre APIs modernas e sistemas corporativos em Delphi com OracleDB.
- Modelagem avançada, particionamento e otimização de consultas em PostgreSQL 16, além de camadas de cache e locks distribuídos via Redis.
- Implementação de observabilidade contínua com OpenTelemetry, Prometheus, Grafana e Sentry, com auditorias e conformidade às diretrizes OWASP.
- Sustentação de esteiras de CI/CD para deploy ágil, linting estrito e suítes completas de testes automatizados com Pytest.

#### **Desenvolvedor Full Stack** — T4B *(Mar 2025 – Jun 2026)*
*Brasília-DF*
- Desenvolvimento de frontend escalável de produto SaaS com React, Vite e TypeScript, reduzindo o tempo de carregamento e build em 20%.
- Implementação de APIs RESTful estruturadas com Node.js, Bun e Express, gerando ganho de performance em consultas de 30%.
- Migração e monitoramento de infraestrutura em nuvem na AWS (EC2, S3, RDS), com otimização de custos operacionais em 15%.
- Participação em times ágeis (Scrum), revisão técnica de código e garantia de entrega contínua.

#### **Software Engineer / Automação** — Conecta Tecnologias *(Jan 2021 – Fev 2022)*
*Brasília-DF*
- Desenvolvimento de scripts de automação em Python para rotinas críticas de backup e integridade de dados operacionais.
- Construção e suporte de sistema web interno para controle e abertura de chamados técnicos.
- Diagnóstico e manutenção de redes de computadores, servidores e estações de trabalho.

#### **Desenvolvedor C/C++ & Sistemas Embarcados** — Evolve *(Fev 2019 – Dez 2024)*
*Brasília-DF*
- Programação em baixo nível e firmware para microcontroladores ESP32 em soluções de IoT e telemetria de sensores.
- Execução de testes de integração e depurações de memória e concorrência em sistemas embarcados.
- Criação de documentação técnica detalhada para arquitetura e treinamento técnico interno.

---

### Projetos em Destaque

#### [Motor Transacional ACID de Alta Concorrência](https://github.com/Londrik/motor-transacional-acid)
Mecanismo de liquidação contábil e reserva de recursos sob colisão extrema. Implementa garantia ACID sem dual-write via Transactional Outbox Pattern (com índices parciais) e Ledger Append-Only com chaves UUID de idempotência.
- **Destaques:** Otimização de MVCC em PostgreSQL com `fillfactor = 80` para updates in-place via HOT (Heap-Only Tuples); Locks distribuídos no Redis com aquisição atômica e serialização pessimista segura (`SELECT FOR UPDATE`); Benchmark k6 com 7.255 ops/30s sob 50 VUs em hot accounts (240 req/s, 0,00% de falhas).
- **Tech Stack:** FastAPI, PostgreSQL 16, Redis Lock (Lua), asyncpg, k6, PgBouncer.

#### [Agentes de IA Corporativos com Guardrails & LGPD](https://github.com/Londrik/agentes-ia-guardrails-lgpd)
Ecossistema multiagente corporativo operando sob Clean Architecture, estruturado em pipeline sequencial de 3 Gems com 100% de cobertura de testes no Pytest.
- **Destaques:** Mascaramento determinístico via Regex para CPF/CNPJ e bloqueio de Prompt Injection (OWASP LLM01/LLM02) com Zero Data Retention (ZDR); Mapeamento determinístico de intenções com fallback local por Regex contra Excessive Agency (LLM06); Emissão de relatórios em PDF com marca d'água LGPD e interface interativa via Streamlit.
- **Tech Stack:** Google Gemini API, Clean Architecture, Pydantic v2, Streamlit, OWASP LLM.

#### [Azure / S3 Lakehouse (Medallion Architecture)](https://github.com/Londrik/azure-lakehouse-reviews)
Data Lakehouse analítico ponta a ponta implementando a arquitetura Medalhão (Bronze, Silver e Gold) para ingestão escalável, saneamento de schemas e cálculo distribuído de métricas analíticas.
- **Destaques:** ETL batch com PySpark 3.5 sobre MinIO S3 com compactação Snappy e particionamento Hive temporal; Camada analítica desacoplada com DuckDB via extensão httpfs executando pushdown queries vetorizadas in-memory direto do S3; Dashboard operacional em Streamlit + Plotly Express com restrição de memória contida (<= 1 GB).
- **Tech Stack:** PySpark 3.5, Databricks Lakeflow, DuckDB, MinIO S3, Streamlit, Plotly.

#### [Purple Team Homelab & Automação SOAR](https://github.com/Londrik/purple-team-homelab)
Ambiente integrado de emulação de adversários (Red Team) e detecção defensiva automatizada com resposta em tempo real (SOAR) em Linux Fedora nativo.
- **Destaques:** Ingest Pipeline no Elasticsearch normalizando logs brutos para o Elastic Common Schema (ECS 8.x); Detection Engine no Kibana mapeado para a matriz MITRE ATT&CK (SQLi T1190, Path Traversal T1083, BOLA T1068); Resposta automatizada via Webhooks acionando regras no kernel Linux (iptables) para isolamento imediato de IPs atacantes.
- **Tech Stack:** Elasticsearch 8, Kibana SIEM, Filebeat ECS, Netfilter/iptables, Fedora SELinux.

---

### Formação & Especializações

- **Bacharelado em Engenharia de Software** — Universidade Católica de Brasília (UCB) | *6º Período · CRA: 9,2*
- **Técnico em Desenvolvimento de Sistemas** — SENAI
- **Cibersegurança (Red/Blue Team & SOC):** PortSwigger Academy (Server-side & Client-side Paths, ~50h), TryHackMe & HTB (Pre-Security Path & Starting Point), Microsoft Learn SC-200 (Mitigar Ameaças com Microsoft Sentinel), Cisco & LetsDefend (SOC Tier 1)
- **IA Generativa, Prompt & Agentes:** DeepLearning.AI (Prompting Essentials, Multimodal RAG), Google Cloud & Anthropic (GenAI & Interactive Prompt Engineering), Microsoft Learn AI-102 (Azure AI Engineer & OpenAI Service RAG)
- **Engenharia de Dados (Azure & Databricks):** Microsoft Learn DP-203 / DP-700 (Databricks Lakeflow, Unity Catalog, PySpark), Power BI PL-300 (DAX Advanced, Modelagem Semântica)
- **DevOps, Containers & Cloud:** Docker, Kubernetes & CI/CD Pipelines | Certificações: Microsoft Certified Azure AI Fundamentals (AI-900) e AWS Certified Cloud Practitioner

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
  <a href="https://wa.me/556196852499">
    <img src="https://img.shields.io/badge/WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp" />
  </a>
  <a href="mailto:henry.ribeiro2005@gmail.com">
    <img src="https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail" />
  </a>
  <a href="https://github.com/Londrik">
    <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" />
  </a>
</p>
