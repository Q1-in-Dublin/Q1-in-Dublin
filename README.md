<div align="center">

👋 Jacob Gyuwon Jung

### Software Engineer · Python Backend · Applied AI Automation

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/jacobgyuwonjung)
[![Portfolio](https://img.shields.io/badge/Portfolio-111827?style=for-the-badge&logo=githubpages&logoColor=white)](https://q1-in-dublin.github.io/jacob-gyuwon-GithubPage/)

</div>

Software Engineer in Dublin building Python backend services for financial data systems and shipping LLM-powered automation to production. My work focuses on REST APIs, data validation, idempotent processing and production reliability.

Currently an **Investment Data Specialist at Utmost Services Ireland**, building Python backend services and automation for investment-data reporting with Flask and Microsoft SQL Server.

### 📌 Highlights

- Migrated **81 legacy Access converters** to tested Python ingestion, covering **80%+ of asset value** handled
- Automated SFTP ingestion from **about 170 custodians**, processing **500K+ records per day**
- Built an AI-assisted migration harness validated against reconciliation ground truth
- Cut a large-table query from **3–5 minutes to 9 seconds**
- Building an internal ERP web service with Flask and Microsoft SQL Server, already used by internal teams ahead of a planned May 2027 launch
- ☁️ AWS Certified Solutions Architect – Associate (Aug 2026)

### 🛠️ Tech Stack

**Backend & APIs**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=for-the-badge&logo=sqlalchemy&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)

**Applied AI**

![Gemini](https://img.shields.io/badge/Gemini%20API-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge)
![pgvector](https://img.shields.io/badge/pgvector-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)

**Cloud & DevOps**

![AWS](https://img.shields.io/badge/AWS%20Certified%20SAA-232F3E?style=for-the-badge&logo=amazon-aws&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)

### ⭐ Featured Project

**[custody-report-service](https://github.com/Q1-in-Dublin/custody-report-service)** — FastAPI/PostgreSQL backend for custodian report ingestion, validation and holdings queries. Personal project, run locally on synthetic data.

- Scoped API-key authentication, storing only key hashes; uploads return **202** and are processed asynchronously by Redis/RQ workers
- PostgreSQL is the source of truth for job state, with conditional claims, leases, attempt fencing, exponential-backoff retries, dead-letter state and a crash-recovery sweeper
- Idempotency keys make upload retries safe; HMAC-signed webhooks are delivered at least once through a transactional outbox
- Redis caching and per-key rate limiting protect read and write paths
- Row-level validation reports exactly which rows were skipped and why; Decimal money handling and transactional upserts protect financial data
- Median uncached holdings-list latency cut from **44.3 ms to 8.4 ms** in a local benchmark on about 100,000 synthetic rows
- **165+ automated tests**; LLM-based PDF extraction is in progress, with accuracy measured against known answers

### 🤖 Applied AI Project

**[event-driven-async-rag-ai-orchestration-backend](https://github.com/Q1-in-Dublin/event-driven-async-rag-ai-orchestration-backend)** — Slack-triggered RAG backend: FastAPI → Redis Streams → LangGraph → pgvector → Gemini.

- Responds in under 100 ms with **202 Accepted** while the LLM call runs in a background worker
- At-least-once processing with Redis consumer groups and XACK; zero message loss in a 200-message load test
- Retrieval accuracy checked with tests, including filtering unrelated questions by a measured cosine-distance threshold
- Slack HMAC signature verification, API-key auth, Docker Compose and pytest

### 📫 Contact

- LinkedIn: [linkedin.com/in/jacobgyuwonjung](https://www.linkedin.com/in/jacobgyuwonjung)
- Portfolio: [q1-in-dublin.github.io/jacob-gyuwon-GithubPage](https://q1-in-dublin.github.io/jacob-gyuwon-GithubPage/)
- Email: jacob.jung.ireland@gmail.com
