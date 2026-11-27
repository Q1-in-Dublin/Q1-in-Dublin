<div align="center">

👋 Jacob Gyuwon Jung

### Software Engineer · Python, Data & AI

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/jacobgyuwonjung)

</div>

Python engineer in Dublin building data pipelines, internal tools and LLM-powered features. Currently an **Investment Data Specialist at Utmost Group**, where I run Airflow ETL pipelines and build Flask tools for finance teams. Looking for Software Engineer (AI), AI Engineer and Python backend roles.

### 📌 Highlights

- ⚡ Cut a batch pipeline's execution time by **52%** (25 → 12 minutes)
- 🚀 Optimised a query on a **375M-row table** from 3–5 minutes down to **9 seconds** (95%+ improvement)
- 📊 Pipelines processing **500K+ records** per cycle
- ☁️ AWS Certified Solutions Architect – Associate (Aug 2026)

### 🛠️ Tech Stack

**Backend & APIs**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=for-the-badge&logo=sqlalchemy&logoColor=white)
![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=for-the-badge&logo=pydantic&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)

**AI & LLM**

![Gemini](https://img.shields.io/badge/Gemini%20(Vertex%20AI)-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge)
![pgvector](https://img.shields.io/badge/pgvector-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)

**Data**

![Airflow](https://img.shields.io/badge/Apache%20Airflow-017CEE?style=for-the-badge&logo=apacheairflow&logoColor=white)
![dbt](https://img.shields.io/badge/dbt-FF694B?style=for-the-badge&logo=dbt&logoColor=white)
![T-SQL](https://img.shields.io/badge/T--SQL%20%2F%20SQL%20Server-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)

**Cloud & DevOps**

![AWS](https://img.shields.io/badge/AWS%20Certified%20SAA-232F3E?style=for-the-badge&logo=amazon-aws&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)

Also used: Java · Spring Boot · JavaScript

### ⭐ Featured Project

**[event-driven-async-rag-ai-orchestration-backend](https://github.com/Q1-in-Dublin/event-driven-async-rag-ai-orchestration-backend)** — Slack-triggered RAG backend: FastAPI → Redis Streams → LangGraph → pgvector → Gemini.

- Responds in under 100 ms (202 Accepted) while the LLM call runs in a background worker
- At-least-once processing with Redis consumer groups + XACK; zero message loss in a 200-message load test
- Retrieval accuracy checked with 8 tests, including filtering unrelated questions by a measured cosine-distance threshold
- Slack HMAC signature verification, API-key auth, Docker Compose, pytest

### 🚧 Currently Building

**[doc-pipeline-api](https://github.com/Q1-in-Dublin/doc-pipeline-api)** — a pipeline for financial holdings documents: typed models, row-level validation with error reporting, and per-custodian Excel/PDF reports. Next: FastAPI service, LLM-based extraction with an accuracy evaluation set, human review for failed records, and deployment to AWS with GitHub Actions CI.

### 📁 Other Projects

- [financial-data-platform-dbt](https://github.com/Q1-in-Dublin/financial-data-platform-dbt) — Airflow ETL into PostgreSQL with dbt staging/mart models, data-quality tests and GitHub Actions CI
- [airflow-financial-data-pipeline](https://github.com/Q1-in-Dublin/airflow-financial-data-pipeline) — Airflow 3 ETL with schema validation, rejected-record handling and dynamic task mapping
 
