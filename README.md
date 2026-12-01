<h1 align="center">Hi, I'm Mandar Patil</h1>

<h3 align="center">Backend Engineering · AI Systems · Python</h3>

<p align="center">
  <a href="https://github.com/mandarpatil-cmd">
    <img src="https://img.shields.io/badge/GitHub-mandarpatil--cmd-181717?style=for-the-badge&logo=github" alt="GitHub" />
  </a>
  <a href="https://www.linkedin.com/in/mandar-patil-in/">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin" alt="LinkedIn" />
  </a>
</p>

<p align="center">
  <em>Building backend platforms, data-intensive applications, and practical AI systems.</em>
</p>

---

## About

I'm a Computer Science student at **VIT Pune** focused on backend engineering and AI application development. I enjoy building systems that go beyond basic CRUD: asynchronous processing pipelines, data platforms, API architectures, retrieval systems, and model-serving workflows.

My approach is to understand the full engineering lifecycle—from request validation and data modelling to query performance, observability, testing, and deployment. I primarily work with **Python**, and also build with **JavaScript/TypeScript** and modern backend and data technologies.

## Technical Skills

| Area | Technologies |
|---|---|
| **Languages** | Python, JavaScript, C++, Java, C |
| **Backend & APIs** | FastAPI, Django, Node.js, REST APIs, WebSockets, SQLAlchemy, Pydantic |
| **Databases & Data** | PostgreSQL, TimescaleDB, MySQL, SQLite, MongoDB, Redis, Neo4j |
| **AI / ML** | PyTorch, scikit-learn, Hugging Face, LLM applications, RAG, embeddings, NLP, Grad-CAM |
| **Frontend & Visualization** | React, HTML, CSS, Streamlit, D3.js |
| **Infrastructure & Tools** | Docker, Docker Compose, Linux, Git, GitHub, uv, pytest |

---

## Featured Projects

### 1. AI Code Intelligence & Repository Analysis Platform

**React · Node.js · Tree-sitter · Neo4j · MongoDB · Redis · BullMQ · RAG · Groq LLM**  
[**View repository →**](https://github.com/mandarpatil-cmd/repo-analyzer)

An AI-assisted repository intelligence platform that turns source code into structured, searchable engineering knowledge. It combines syntax-aware parsing, a code knowledge graph, asynchronous analysis, and retrieval-augmented generation to help developers explore unfamiliar codebases.

- Parse Python, JavaScript, and Java source code with **Tree-sitter** to extract code structure.
- Model files, functions, contributors, and relationships in a **Neo4j knowledge graph**.
- Run repository analysis and pull-request review jobs through **BullMQ and Redis**.
- Combine code chunking, embeddings, retrieval, and LLMs for natural-language codebase Q&A with file- and function-level references.
- Retrieve GitHub pull-request diffs with **Octokit** and generate structured code-quality and security feedback.
- Generate repository, file, and function-level onboarding summaries; cache analysis insights and support PDF reports.

**Engineering focus:** AST parsing · Knowledge graphs · RAG · Background workers · GitHub integration · Code intelligence

---

### 2. GreenAI — Cost-Aware, Energy-Efficient Email Classifier

**Python · TF-IDF · scikit-learn · DistilBERT · DeBERTa-v3 · FastAPI · Streamlit · SQLite · CodeCarbon · Docker**  
[**View repository →**](https://github.com/mandarpatil-cmd/Cost-optimized-green-AI-EMAIL-CLASSIFIER)

An energy-aware email classification system that uses a confidence-based model cascade to balance prediction quality with inference cost. Instead of sending every email through the heaviest model, it starts with a lightweight classifier and escalates only uncertain cases.

- Classifies messages into categories such as `work`, `spam`, and `support`.
- Uses a three-stage cascade: **TF-IDF + Logistic Regression → DistilBERT → DeBERTa-v3**.
- Applies confidence thresholds to decide whether a prediction is accepted or passed to the next model.
- Tracks energy consumption and estimated **CO₂ emissions** alongside inference activity.
- Persists inference logs and metrics in **SQLite**.
- Exposes real-time inference through **FastAPI**, with a **Streamlit** dashboard for monitoring and visualization.
- Provides a Dockerized setup for the application stack.

#### Cascade Architecture

```mermaid
flowchart TD
    A[Incoming Email] --> B[FastAPI Backend]
    B --> C[TF-IDF + Logistic Regression]
    C -->|Confident| P[Final Prediction]
    C -->|Uncertain| D[DistilBERT]
    D -->|Confident| P
    D -->|Uncertain| E[DeBERTa-v3]
    E --> P
    B --> F[(SQLite: Inference Logs & Metrics)]
    B --> G[Energy & CO2 Tracking]
    F --> H[Streamlit Monitoring Dashboard]
    G --> H
```

**Engineering focus:** Model cascading · Confidence-based routing · Inference efficiency · Energy measurement · Model serving

---

### 3. Tender Pipeline — Public Procurement Data Automation

**Python · SQLite · LLMs · Web Search · Email Integrations · pytest · uv**  
[**View repository →**](https://github.com/mandarpatil-cmd/tender-pipeline)

A three-stage automation pipeline that finds companies winning Indian public tenders, enriches vendor records with publicly available contact details, and manages targeted outreach. The stages share a single SQLite database and can be operated independently.

- **Scrape:** collect Award of Contract records from [eprocure.gov.in](https://eprocure.gov.in), preserving the distinction between tenders, awards, and vendors.
- **Enrich:** use an LLM with web search to find public company email addresses and phone numbers.
- **Outreach:** prepare and send company-specific emails through Outlook, Gmail, or Microsoft Graph integrations.
- Build a local operations UI for inspecting queues and starting a scrape or contact lookup.
- Add database commands for status checks, spreadsheet imports, backups, restores, and maintenance.
- Use dry-run and preview defaults, explicit live-send controls, and safeguards that back up the database before schema or data migrations.
- Test stages against isolated databases without network access, API keys, or real email delivery.

**Engineering focus:** Multi-stage pipelines · Data modelling · LLM-assisted enrichment · Automation safety · Database migrations · Testing

---

### 4. Beacon — Privacy-First Web Analytics API

**Python · FastAPI · PostgreSQL · TimescaleDB · React · JavaScript · Docker · Alembic · Prometheus**  
[**View repository →**](https://github.com/mandarpatil-cmd/beacon) · Swagger UI available at `/docs` after local deployment

A self-hosted, cookieless web analytics platform. A lightweight browser tracker sends pageviews and custom events to a FastAPI service, which validates and enriches events before storing them in TimescaleDB. The system is designed to provide useful traffic analytics without storing IP addresses or using cookies.

- Build a lightweight **2 KB browser tracker** for pageviews and custom events.
- Implement batched ingestion for **1–500 events**, including per-event validation, partial acceptance, idempotency, origin allowlists, and bot filtering.
- Generate privacy-preserving daily visitor identifiers using **HMAC-SHA256** and rotating salts; do not store IP addresses in the database or logs.
- Use TimescaleDB hypertables, compression, retention policies, and continuous aggregates for time-series analytics.
- Expose summary, time-series, breakdown, real-time visitor, and paginated export APIs with read-key authentication.
- Add liveness/readiness endpoints, Prometheus metrics, structured request logs, Alembic migrations, and a Typer CLI.
- Containerize the API, database, migrations, and dashboard with Docker Compose.

**Engineering focus:** API design · Privacy-aware data collection · Time-series storage · Aggregation · Observability · Containerized services

---

## More Projects

### TimetableAI — Constraint-Based Schedule Generator

**FastAPI · React · DSatur · Simulated Annealing · WebSockets · D3.js**  
[**View repository →**](https://github.com/mandarpatil-cmd/timetable-generator-app)

A full-stack timetable generator that combines graph coloring and optimization to create conflict-free schedules while improving soft scheduling preferences.

- Model lecture sessions as graph nodes and teacher/student-group conflicts as edges.
- Use **DSatur graph coloring** to build an initial conflict-free schedule, then apply **Simulated Annealing** to improve soft constraints.
- Visualize scheduling progress with D3.js and WebSockets; support filtering, CSV export, and print views.
- Add automated tests for scheduling constraints, room assignment, and API behavior.

### Brain Tumor MRI Classification & Explainable AI

**PyTorch · EfficientNet-B0 · Grad-CAM · Monte Carlo Dropout · FastAPI · Gradio**  
[**View repository →**](https://github.com/mandarpatil-cmd/Brain-tumor-detection-app)

A deep-learning project that classifies brain MRI images into glioma, meningioma, pituitary tumor, and no-tumor categories, with visual explanations and uncertainty estimates.

- Fine-tune EfficientNet-B0 for four-class MRI image classification.
- Generate **Grad-CAM** heatmaps to visualize image regions influencing predictions.
- Use Monte Carlo Dropout to estimate predictive uncertainty and flag ambiguous cases for review.
- Expose predictions and heatmap outputs through Gradio and FastAPI.

*For research and educational use only; not a clinical diagnostic system.*

### FitBuddy — AI Fitness Plan Generator

**FastAPI · Gemini · SQLite · Jinja2**  
A web application that generates personalized seven-day workout plans using a FastAPI backend, Gemini integration, and SQLite persistence.

---

## Engineering Interests

- Backend architecture, API design, and asynchronous processing
- Database modelling, indexing, query optimization, and time-series systems
- Distributed systems, caching, queues, and observability
- LLM applications, retrieval-augmented generation, and code intelligence
- Graph algorithms, constraint solving, and optimization
- Efficient and measurable machine-learning inference

## GitHub Activity

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=mandarpatil-cmd&show_icons=true&hide_border=true&theme=transparent" alt="GitHub statistics" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=mandarpatil-cmd&layout=compact&hide_border=true&theme=transparent" alt="Most used languages" />
</p>

---

<p align="center"><b>Build systems. Understand trade-offs. Keep improving.</b></p>
