<h1 align="center">Hi, I'm Mandar Patil</h1>

<h3 align="center">Computer Science Student · Backend Engineering · AI Systems</h3>

<p align="center">
  <a href="https://github.com/mandarpatil-cmd">
    <img src="https://img.shields.io/badge/GitHub-mandarpatil--cmd-181717?style=for-the-badge&logo=github" alt="GitHub" />
  </a>
  <a href="https://www.linkedin.com/in/mandar-patil-in/">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin" alt="LinkedIn" />
  </a>
</p>

---

## About

I'm a Computer Science student at **VIT Pune** interested in building reliable backend systems, data-intensive applications, and practical AI tools.

I enjoy working beyond basic CRUD applications: designing APIs and data models, processing asynchronous workloads, optimizing database queries, building analytics pipelines, and integrating machine learning into usable software. I care about understanding a system end to end—from the request lifecycle and storage layer to testing, observability, and deployment.

## Technical Skills

| Area | Technologies |
|---|---|
| **Languages** | Python, JavaScript, C++, Java, C |
| **Backend** | FastAPI, Django, Node.js, REST APIs, WebSockets, SQLAlchemy |
| **Databases** | PostgreSQL, TimescaleDB, MySQL, SQLite, MongoDB, Redis, Neo4j |
| **AI / ML** | PyTorch, scikit-learn, Hugging Face, LLM applications, RAG, embeddings, Grad-CAM |
| **Frontend & Visualization** | React, HTML, CSS, D3.js |
| **Infrastructure & Tools** | Docker, Docker Compose, Linux, Git, GitHub, uv, pytest |

---

## Featured Projects

### 1. Beacon — Privacy-First Web Analytics

**FastAPI · PostgreSQL · TimescaleDB · React · Docker**  
[Repository](https://github.com/mandarpatil-cmd/beacon)

A self-hosted web analytics platform that collects pageviews and custom events without cookies or persistent visitor tracking. A lightweight browser tracker sends events to a FastAPI service, while TimescaleDB stores and aggregates the data for analytics dashboards.

- Implemented batched event ingestion with validation, partial acceptance, idempotency, origin checks, and bot filtering.
- Designed privacy-preserving daily visitor identifiers using HMAC-SHA256 salts; IP addresses are not stored.
- Used TimescaleDB hypertables, compression and retention policies, and continuous aggregates for time-series analytics.
- Built read APIs for summaries, time-series, traffic breakdowns, real-time visitors, and paginated event exports.
- Added health/readiness endpoints, Prometheus metrics, structured logs, migrations, automated checks, and Docker-based workflows.

### 2. Tender Pipeline — Public Procurement Data Automation

**Python · SQLite · LLMs · Web Search · Email Integrations · pytest**  
[Repository](https://github.com/mandarpatil-cmd/tender-pipeline)

A three-stage automation pipeline that collects Award of Contract records from India's public procurement portal, enriches winning companies with publicly available contact details, and manages company-specific outreach.

- Split the workflow into independent scraping, contact-enrichment, and outreach stages backed by a shared SQLite database.
- Used an LLM with web search to look up public company email addresses and phone numbers.
- Modelled tenders, awards, vendors, enrichment results, and outreach history separately to preserve the distinction between contracts and winning companies.
- Built a local operations UI and database commands for queue inspection, imports, backups, restores, and status checks.
- Added dry-run and preview defaults, explicit live-send controls, database backup/migration safeguards, and isolated tests that do not require network access or real credentials.

### 3. AI Code Intelligence & Repository Analysis

**React · Node.js · Tree-sitter · Neo4j · MongoDB · Redis · BullMQ · RAG**  
[Repository](https://github.com/mandarpatil-cmd/repo-analyzer)

An AI-assisted codebase analysis platform designed to turn source repositories into structured, searchable engineering knowledge.

- Parse Python, JavaScript, and Java source code into syntax structures using Tree-sitter.
- Represent files, functions, contributors, and code relationships in a Neo4j knowledge graph.
- Use Redis and BullMQ for asynchronous repository analysis and pull-request review workflows.
- Combine code chunking, embeddings, retrieval, and LLMs for natural-language codebase questions with file- and function-level references.
- Integrate GitHub diffs for AI-assisted pull-request feedback and generate repository onboarding summaries.

### 4. TimetableAI — Constraint-Based Schedule Generator

**FastAPI · React · DSatur · Simulated Annealing · WebSockets · D3.js**  
[Repository](https://github.com/mandarpatil-cmd/timetable-generator-app)

A full-stack timetable generator that combines graph coloring and optimization to produce conflict-free schedules while improving soft scheduling preferences.

- Model lecture sessions as graph nodes and teacher/student-group conflicts as edges.
- Use **DSatur graph coloring** to construct an initial schedule.
- Apply **Simulated Annealing** to optimize soft constraints while rejecting changes that introduce hard conflicts.
- Visualize graph-coloring progress in real time with D3.js and WebSockets.
- Support timetable filtering, CSV export, print views, and automated tests for scheduling constraints and API behavior.

### 5. Brain Tumor MRI Classification & Explainable AI

**PyTorch · EfficientNet-B0 · Grad-CAM · Monte Carlo Dropout · FastAPI · Gradio**  
[Repository](https://github.com/mandarpatil-cmd/Brain-tumor-detection-app)

A deep-learning project that classifies brain MRI images into four categories: glioma, meningioma, pituitary tumor, and no tumor. It pairs model predictions with visual explanations and uncertainty estimates.

- Fine-tuned an EfficientNet-B0 model for four-class MRI image classification.
- Generated Grad-CAM heatmaps to visualize image regions influencing predictions.
- Used 30-pass Monte Carlo Dropout to estimate predictive uncertainty and flag ambiguous cases for review.
- Exposed the model through a Gradio interface and FastAPI endpoints returning structured predictions and heatmap images.
- Added pytest coverage for model behavior, Grad-CAM outputs, uncertainty estimation, and API endpoints.

*This project is for research and educational purposes; it is not a clinical diagnostic system.*

---

## Additional Projects

**Green AI Agent — Energy-Aware Email Classification**  
*Python · FastAPI · scikit-learn · PyTorch · Transformers · SQLite · CodeCarbon*

A cascading email-classification system that starts with TF-IDF and Logistic Regression, then escalates uncertain predictions to DistilBERT and DeBERTa. The FastAPI service exposes single and batch classification endpoints and records inference metrics.

**FitBuddy — AI Fitness Plan Generator**  
*FastAPI · Gemini · SQLite · Jinja2*

An AI-powered web application that generates personalized seven-day workout plans, with a FastAPI backend, Gemini integration, and SQLite persistence.

---

## Engineering Interests

- Backend architecture, API design, and asynchronous processing
- Relational data modelling, indexing, query optimization, and time-series databases
- Distributed systems, caching, queues, and observability
- LLM applications, retrieval-augmented generation, and code intelligence
- Graph algorithms, constraint solving, and optimization

## GitHub Activity

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=mandarpatil-cmd&show_icons=true&hide_border=true&theme=transparent" alt="GitHub statistics" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=mandarpatil-cmd&layout=compact&hide_border=true&theme=transparent" alt="Most used languages" />
</p>

---

<p align="center"><b>Build systems. Understand trade-offs. Keep improving.</b></p>
