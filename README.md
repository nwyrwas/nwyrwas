<div align="center">

# 👋 Hi, I'm Nick Wyrwas (@nwyrwas)

![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&pause=1000&color=58A6FF&width=435&center=true&lines=Software+Engineer;Marine+Corps+Veteran;Full-Stack+Developer;Data+Pipeline+Builder)

**Software Engineer | Marine Corps Veteran | AI/ML Enthusiast**

Recent **Computer Science graduate** from **Southern New Hampshire University** (Honor Roll, Dean's List) with hands-on experience building production-ready applications. From leading infantry operations in the Marine Corps to FDA-regulated manufacturing at Stryker Medical to software engineering — I bring discipline, problem-solving, and a relentless drive to build impactful technology.

![Profile Views](https://komarev.com/ghpvc/?username=nwyrwas&color=58a6ff&style=flat)
![Repos](https://img.shields.io/badge/Public_Repos-24-58a6ff?style=flat&logo=github)
![Experience](https://img.shields.io/badge/Internships-3-58a6ff?style=flat)
![Graduated](https://img.shields.io/badge/CS_Graduate-2025-58a6ff?style=flat)

</div>

---

## 🔧 Tech Stack

<div align="center">

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat&logo=nextdotjs&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=flat&logo=django&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=flat&logo=postgresql&logoColor=white)
![dbt](https://img.shields.io/badge/dbt-FF694B?style=flat&logo=dbt&logoColor=white)
![Apache Airflow](https://img.shields.io/badge/Airflow-017CEE?style=flat&logo=apacheairflow&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazonaws&logoColor=white)
![Google Cloud](https://img.shields.io/badge/Google_Cloud-4285F4?style=flat&logo=googlecloud&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind-06B6D4?style=flat&logo=tailwindcss&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)

</div>

---

## 🚀 Featured Projects

### Project Alpha (Private Repo) — AI Swing Trading Research Bot
Autonomous bot that researches the S&P 500 with Claude every trading morning, trades on paper, and has to prove each idea on unseen data before it is trusted. In active development.
- **Stack**: Python, Claude API (Haiku + Opus), PyTorch, Stable-Baselines3, Alpaca API, PostgreSQL
- **AI Pipeline**: Rule filters → Claude Haiku quick screen → Claude Opus deep research on the top 15 → weighted score → PPO model makes the buy-or-skip call
- **Research**: 12 trading signals tested against the S&P 500 after costs, with rules written before results and one final test on held-out years. None has passed yet, so it stays on paper money
- **Reliability**: Runs unattended every trading day, with a watchdog, automatic restart, daily order reconciliation against Alpaca, and database backups

### iOS Alarm App (Private Repo) — Prove You're Awake
Free iPhone alarm for heavy sleepers that keeps coming back until you finish a short mission, such as push-ups counted by the camera. Planning is done and prototyping is next.
- **Planned stack**: Swift, SwiftUI, AlarmKit, on-device camera processing (iOS 26+)
- **Privacy**: Designed to work offline, with no account and no camera images saved or sent
- **Process**: Built with Claude Code and a team of role-based AI agents, with a review gate at the end of every phase

### [UptraceIQ](https://github.com/nwyrwas/UptraceIQ) — System Health Monitoring Platform
Distributed system health monitor with async concurrent checks, intelligent alerting, and a real-time React dashboard.
- **Stack**: Java 21, Spring Boot 3, CompletableFuture, AWS SNS, React, PostgreSQL
- **Concurrency**: Parallel health checks via CompletableFuture — non-blocking, timeout-aware, fault-isolated per service
- **Alerting**: Multi-channel AWS SNS notifications triggered on threshold breaches with configurable severity levels
- **Dashboard**: React frontend with live status indicators, historical uptime graphs, and incident timeline

### [PulseBoard](https://github.com/nwyrwas/PulseBoard) — Real-Time Data Pipeline & Live Dashboard
End-to-end data pipeline that ingests trending stories from Hacker News and NewsAPI, transforms and ranks them with dbt, orchestrates hourly runs with Airflow, and serves everything through a live Next.js dashboard.
- **Stack**: Python 3.13, PostgreSQL, dbt, Apache Airflow, FastAPI, Next.js 14, Tailwind CSS, SWR
- **Pipeline**: Automated hourly ingestion with idempotent upserts, staging/marts transformation layers, 6 passing data quality tests
- **API**: FastAPI REST API with 3 endpoints — GET /trending, GET /hn/stories, GET /news/articles — with auto-generated Swagger docs
- **Frontend**: Responsive Next.js dashboard with auto-refresh, proportional volume bars, loading and error states per component

### [Neural-OS](https://github.com/nwyrwas/neural-os) — AI-Powered Notes Application
Full-stack app with semantic search and context-aware responses using RAG pipelines.
- **Stack**: React, FastAPI, OpenAI API, Pinecone, Supabase, PostgreSQL
- **Technical**: OpenAI text-embedding-3-small, Pinecone vector database, Google/GitHub OAuth, RAG pipeline with GPT-4o-mini
- **Architecture**: Notes → Supabase → OpenAI embeddings → Pinecone → Semantic search & AI-synthesized answers
- **Innovation**: Finds notes by meaning not keywords — search "machine learning projects" finds notes about "neural networks"

### [LedgerIQ](https://github.com/nwyrwas/LedgerIq) — Personal Finance Manager with AI Categorization
Next.js 14 finance application with AI-powered transaction categorization and real-time analytics.
- **Stack**: Next.js 14, TypeScript, Prisma, PostgreSQL, OpenAI GPT-4, Tailwind CSS, Recharts
- **Features**: AI transaction categorization, real-time budget tracking, interactive Recharts visualizations
- **Quality**: 96.7% TypeScript coverage, Prisma ORM for type-safe database queries

---

## 💼 Professional Experience

**Junior Design QA Engineer** @ Other World Computing (OWC) *(Jul 2026 - Present)*
Execute EVT/DVT/PVT test plans for Thunderbolt, USB4, and USB storage and connectivity products across Mac, Windows, and Linux. Investigate root causes of host crashes and link failures, validate firmware, run reliability and data-integrity testing, and built a validation-matrix generation tool adopted by teammates.

**Quality Technician** @ TEQ – A Toppan Company *(Mar 2026 - Jul 2026)*
Precision dimensional inspection, SPC data logging, ISO 13485 non-conformance documentation, and production floor advisory in a regulated manufacturing environment

**Autocare Technician** @ Walmart *(Jun 2025 - Mar 2026)*
Vehicle maintenance, diagnostics, safety inspections, and customer service

**Generative AI Engineer (Internship)** @ Reality AI Lab *(Dec 2024 - Apr 2025)*
Built Marvel AI (Teaching Assistant) and Sky AI (Career Coach) using LangChain, LlamaIndex, RAG workflows, OpenAI embeddings, and Redis Vector Search. Deployed on Google Cloud Run with LangSmith optimization.

**Full-Stack Developer (Internship)** @ Connectyfi *(Oct 2024 - Dec 2024)*
Developed scalable web applications with Django/React/Vue, built RESTful APIs, implemented CI/CD pipelines with GitHub Actions, and collaborated in agile teams for production-ready solutions.

**Software Developer (Full-Stack) (Internship)** @ Radical AI *(Apr 2024 - Aug 2024)*
Built AI career companion platform with React/Python, integrated third-party APIs, performed unit/integration testing, and maintained technical documentation.

**Manufacturing Process Lead** @ Stryker Sage *(Feb 2017 - Jun 2023)*
Led FDA/ISO 13485 compliant training programs, managed Document Change Orders (DCOs), audited production floors, and mentored teams in regulated medical device manufacturing.

**Infantry Rifleman** @ United States Marine Corps *(Aug 2013 - Dec 2016)*
Ground combat operations, reconnaissance missions, weapons systems operation, and team leadership in high-stakes environments.

---

## 📚 Currently

| Status | Project | Description |
|--------|---------|-------------|
| 📐 Planning | [**NexaMetrics**](https://github.com/nwyrwas/NexaMetrics) | High-volume data ingestion — Java, S3 data lake, Lambda |
| 🛰️ Planning | [**TelemIO**](https://github.com/nwyrwas/TelemIO) | Real-time IoT telemetry dashboard — Java, AWS Kinesis, React |

---

## 🎓 Education

**BS Computer Science — Software Engineering**
Southern New Hampshire University *(Graduated: November 2025)*
- Honor Roll: Spring 2023, Fall 2023, Spring 2024
- Dean's List: Fall 2024, Spring 2025, Fall 2025

**Relevant Coursework**: Software Development Lifecycle, Software Security, Reverse Engineering, Data Structures & Algorithms, Full Stack Development, Mobile Architecture, System Analysis & Design, Database Environments

---

## 📊 GitHub Stats

<div align="center">

[![GitHub Streak](https://streak-stats.demolab.com?user=nwyrwas&theme=dark&hide_border=true&background=0d1117&stroke=58a6ff&ring=58a6ff&fire=58a6ff&currStreakLabel=58a6ff)](https://git.io/streak-stats)

</div>

---


## 🌍 Let's Connect

- 🌐 **Portfolio**: [nwyrwas.github.io](https://nwyrwas.github.io)
- 💼 **LinkedIn**: [Nicholas Wyrwas](https://www.linkedin.com/in/nicholas-wyrwas/)
- 📧 **Email**: [nick.wyrwas@outlook.com](mailto:nick.wyrwas@outlook.com)

---

*Marine Corps veteran • CS graduate • Always building • Always learning*
