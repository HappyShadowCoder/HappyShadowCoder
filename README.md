<div align="center">
  <img src="assets/profile-banner.svg" alt="Swastiek Kala — AI Systems & Full-Stack Engineering" width="100%" />
</div>

<br />

Third-year **B.Tech CSE (Data Science)** student focused on **production-style LLM systems**: RAG pipelines, multi-LLM routing and fallback infrastructure, agent orchestration, and AI-assisted geospatial tooling. Completed two defence-tech internships building real-time operational dashboards, agentic PostgreSQL RAG systems, and ConvLSTM forecasting workflows.

---

### Selected Projects

| Project | Summary | Stack |
| :--- | :--- | :--- |
| **[LLM Gateway with Fallback Routing](https://github.com/HappyShadowCoder/llm-gateway-fallback-router)** | OpenAI-compatible proxy with Redis-backed circuit-breaker failover (`OpenAI → Gemini → Ollama`) and atomic per-team rate limits/budget reservations via Lua scripts. Served **750/750** requests at 50 req/s through a simulated outage. | `FastAPI` `Redis` `PostgreSQL` `Prometheus` `Grafana` |
| **[DiffGate — Agent Orchestration](https://github.com/HappyShadowCoder/agent-orchestration-system)** | Parallel security, performance/style, and test-runner PR review agents in LangGraph with checkpointed human-in-the-loop pause/resume, hardened Docker test sandbox, SSE live dashboard, and inline GitHub review posting. | `LangGraph` `FastAPI` `Celery` `Redis` `React` `Docker` |
| **[DocuMind — AI Document Manager](https://github.com/HappyShadowCoder/DocuMind-AI-Document-Manager)** | Full-stack PDF management & RAG platform with hybrid keyword + `pgvector` semantic search, Tesseract OCR, semantic caching, auth-gated DB blob storage, and BYOK chat across Ollama, OpenAI, Gemini, and Claude. | `Next.js` `TypeScript` `PostgreSQL` `pgvector` `Prisma` |
| **[SAST + LLM Review Engine](https://github.com/HappyShadowCoder/sast-llm-review-engine)** | AST-aware code review combining Tree-sitter, Semgrep SAST, and cross-file LLM analysis with remediation PR workflows. | `Python` `FastAPI` `Tree-sitter` `Semgrep` `Next.js` |
| **[Semantic Document RAG](https://github.com/HappyShadowCoder/semantic-document-rag)** | Offline-capable PDF Q&A chatbot with page-level source citations, local `nomic-embed-text` embeddings, Qdrant vector search, and automatic `OpenAI → Gemini → Ollama` fallback routing. | `LangChain` `Qdrant` `Streamlit` `Docker` `Ollama` |

---

### Experience

**Software Engineer Intern · Knowledge Spatial** `Aug 2026 – Dec 2026`
- Engineered AI-driven features for **Military Planning Tools**, integrating spatial intelligence, mapping workflows, and automated operational planning.
- Architected geospatial data pipelines with **GDAL 3** to convert, reproject, and translate raster/vector formats for downstream analytics and document workflows.

**Full-Stack & AI/ML Intern · WARDEC, HQ ARTRAC (Ministry of Defence)** `May 2026 – Aug 2026`
- Deployed production-grade RAG pipelines with vector embeddings using **pgEdge Agentic AI Toolkit** on PostgreSQL for context-aware semantic search across the simulation backend.
- Built an AI weather intelligence system using **ConvLSTM** deep learning and geospatial analysis for location-specific operational forecasts.
- Integrated local LLMs (**Ollama**) to streamline data querying workflows.
- Engineered a real-time **Svelte / TypeScript** operational dashboard for tracking force structures (ORBAT), boundaries, and ISR assets, with a state-driven timeline for distributed simulation sync.
- Built Python GIS pipelines on dynamic DEM rasters for **Least Cost Path** routing and **VLOS/LOS** analysis.

---

### Technical Stack

| Domain | Technologies |
| :--- | :--- |
| **GenAI & LLM Systems** | RAG, LangChain (LCEL), LangGraph, Qdrant, pgvector, pgEdge AI Toolkit, Sentence Transformers, OpenAI API, Gemini API, Anthropic API, Ollama |
| **ML & Data** | ConvLSTM, NLP, scikit-learn, Pandas, NumPy, Matplotlib, Seaborn |
| **Languages** | Python, TypeScript, JavaScript, Java, SQL |
| **Backend & Web** | FastAPI, Celery, Next.js, React, Svelte, Node.js, Flask, Prisma |
| **Databases & Caching** | PostgreSQL, Redis, Qdrant, MongoDB, MySQL |
| **Geospatial & Infra** | GDAL 3, GIS, Docker, Prometheus, Grafana, Git, GitHub, Vercel, Render, Neon |

---

### Credentials & Education

- **Internship Certificate** — Wargaming Development Centre (WARDEC), HQ ARTRAC, Ministry of Defence
- **NPTEL Programming in Java** — Elite + Gold
- **B.Tech, Computer Science & Engineering (Data Science)** — Manipal University Jaipur (`2024 – 2028`, CGPA: `8.52 / 10.0`)  
  *Coursework: Data Structures & Algorithms, Machine Learning, Statistics, Database Systems*

---

<div align="center">
  <sub>Focused on reliable AI systems, clean architecture, and practical engineering.</sub>
</div>
