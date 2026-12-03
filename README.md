<div align="center">

# Hi, I'm Daniel Castañeda 👋

### Full Stack Developer · Founder of an AI-powered BI platform · Bogotá, Colombia 🇨🇴

I build end-to-end products: **clean backends** (Java/Spring Boot, NestJS, FastAPI, Django), **modern frontends** (Angular, Next.js) and **mobile apps** (Flutter, Kotlin).
Today I'm building my own **AI Business Intelligence SaaS** (Spring AI + MCP + Next.js), and I work on **RAG pipelines** with vector search, reranking and cited answers.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/daniel-esteban-casta%C3%B1eda-huerfano-87b490230/)

</div>

---

## 💼 Professional work

> Most of my day-to-day work lives in **private repositories** for my own business, so the code isn't public — here's what I build there.

### 📊 BI MCP Platform — AI-powered Business Intelligence SaaS *(founder & sole developer)*

A multi-tenant platform that connects to a company's databases and lets managers and analysts **ask questions about their data in plain Spanish** and get exact answers, charts and executive reports in seconds — no SQL required.

**Backend** — Java 21 · Spring Boot 3.3 · Spring AI
- Modular **hexagonal architecture** (5 Maven modules: pure domain, metadata, DB connector, MCP server, API).
- **Multi-database & multi-tenant:** connects to MySQL, MariaDB, PostgreSQL and SQL Server with dynamic HikariCP pools per tenant; automatic **schema discovery** and daily change detection.
- **Natural language → SQL** with an LLM, guarded by a SQL validator (read-only `SELECT`), tenant-scoped table access, row limits and automatic retries.
- Own **MCP server** (JSON-RPC 2.0, Streamable HTTP) that exposes the platform's data as tools for AI assistants such as Claude Desktop.
- **Enterprise-grade security:** JWT auth with refresh tokens, role-based access (Viewer / Analyst / Admin), encrypted credentials (Jasypt).
- **Observability & audit:** full query log, Prometheus metrics and Grafana dashboards; Flyway migrations; Docker Compose environment.

**Frontend** — Next.js 14 · TypeScript · Tailwind · React Query · Zustand · ECharts
- Natural-language query console with auto-generated charts, clarification questions and answer feedback.
- Interactive BI dashboards with filters, drill-down and export.
- **Executive report builder** with a block editor and server-side **PDF generation**.
- **Excel ingestion pipeline:** upload, schema review, delta stats and a quarantine for invalid rows.
- Database connection management, user/role administration, usage statistics, command palette and dark mode.

---

## 🚀 Featured projects

| Project | What it is | Stack |
|---|---|---|
| **[RAG assistant with web scraping](https://github.com/DanyyelDev/SISTEMA-RAG-CON-WEB-SCRAPING)** | Conversational assistant that answers questions about a bank's public website. Scrapes ~200 pages, indexes them in a vector DB, reranks results and answers **with citations** — and says "I don't know" instead of making things up. Runs 100% locally, no API keys. Includes an analytics dashboard and **81 automated tests**. | Python · FastAPI · ChromaDB · Ollama (Llama 3.2) · cross-encoder reranker · SQLite · Docker Compose |
| **[Callejero – Bogotá mobility app](https://github.com/DanyyelDev/app-movilidad-bog)** | Functional Android prototype: trip planner with a transparent 0–100 score, "Do I need a car?" cost calculator, community routes with privacy zones and a rule-based assistant that cites sources. Built with privacy (Ley 1581) and accessibility in mind. | Flutter · Dart · OpenStreetMap |
| **[Item Detail API](https://github.com/DanyyelDev/mercadolibre_test)** | Product-detail REST API inspired by MercadoLibre, built with **Hexagonal Architecture** (ports & adapters), global error handling and unit + integration tests. | Java · Spring Boot · Maven · JUnit |
| **[To-Do API](https://github.com/DanyyelDev/To_do_list-Django)** | Task-management REST API with JWT authentication and async jobs with Celery. | Python · Django REST Framework · Celery |
| **[PetCheck](https://github.com/DanyyelDev/PetCheck)** | Pet-care web app with SSR. | Angular 19 · PrimeNG · Angular Material |
| **[Iglesia C.R.I. website](https://github.com/DanyyelDev/web-cri)** | Responsive website for a real client. | Angular 17 (standalone, signals) · SCSS |

---

## 🛠️ Tech stack

**Languages**
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-323330?style=flat-square&logo=javascript&logoColor=F7DF1E)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)

**Backend**
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-404D59?style=flat-square&logo=express&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white)

**Frontend & Mobile**
![Angular](https://img.shields.io/badge/Angular-DD0031?style=flat-square&logo=angular&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white)

**AI / Data**
![Spring AI](https://img.shields.io/badge/Spring_AI-6DB33F?style=flat-square&logo=spring&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-Model_Context_Protocol-111111?style=flat-square)
![Claude API](https://img.shields.io/badge/Claude_API-D97757?style=flat-square&logo=anthropic&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white)
![ChromaDB](https://img.shields.io/badge/ChromaDB-FF6446?style=flat-square)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)

**Databases**
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white)
![MariaDB](https://img.shields.io/badge/MariaDB-003545?style=flat-square&logo=mariadb&logoColor=white)
![DynamoDB](https://img.shields.io/badge/DynamoDB-4053D6?style=flat-square&logo=amazondynamodb&logoColor=white)

**DevOps & Tools**
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=flat-square&logo=postman&logoColor=white)
![Swagger](https://img.shields.io/badge/Swagger-85EA2D?style=flat-square&logo=swagger&logoColor=black)
![Jira](https://img.shields.io/badge/Jira-0052CC?style=flat-square&logo=jira&logoColor=white)

---

## 🧭 How I work

- **Product mindset:** I design, build and ship complete products — from the value proposition to production.
- **Architecture first:** hexagonal / ports & adapters, Repository, Strategy, Factory, dependency injection.
- **Tested code:** unit and integration tests that run without network or external services.
- **Documented decisions:** every project README explains the *why*, the trade-offs and known limitations.
- **One-command setup:** Docker Compose or setup scripts so anyone can run the project.

---

## 📊 GitHub stats

<div align="center">

![Stats](https://github-readme-stats.vercel.app/api?username=DanyyelDev&show_icons=true&hide_border=true&include_all_commits=true)
![Top languages](https://github-readme-stats.vercel.app/api/top-langs/?username=DanyyelDev&layout=compact&hide_border=true&langs_count=8)

![Streak](https://streak-stats.demolab.com/?user=DanyyelDev&hide_border=true)

</div>
