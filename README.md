<div align="center">

# Hi, I'm Shivam Prasad

### Software Development Engineer (SDE) • Full-Stack & Applied AI Systems Engineer

Building scalable web architectures and production-grade AI systems — bridging **distributed backend & full-stack engineering** with **Hybrid RAG, Fine-Tuned Local LLMs, On-Device Computer Vision, and Multi-Agent Systems**.

[![Portfolio](https://img.shields.io/badge/Portfolio-shivam--js.me-6366F1?style=for-the-badge&logo=vercel&logoColor=white)](https://shivam-js.me/))
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Shivam%20Prasad-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/shivamprasad2026)
[![GitHub](https://img.shields.io/badge/GitHub-shivam--js-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/shivam-js)

</div>

---

## About Me

I am a **Computer Science Engineer** (B.Tech CSE, 2023–2026) focused on designing end-to-end software products that solve real-world operational problems. My work sits at the intersection of **Software Engineering (SDE)** and **Applied AI Engineering**:

* **Systems & Full-Stack Engineering:** Architecting event-driven backends, transactional outbox pipelines, REST & NDJSON streaming APIs, JWT/RBAC security, SSRF-safe HMAC webhooks, and responsive React / Next.js applications.
* **Applied AI & ML Systems:** Building **Hybrid Vector + LLM** pipelines, **LoRA/QLoRA fine-tuned SLMs** quantized for local CPU inference (`llama.cpp`), **on-device WebAssembly CV** (`MediaPipe`), **publisher-corroborated RAG**, and **multi-agent workflows** with deterministic guardrails.

> **Currently open to (2027):** Software Development Engineer (SDE), Full-Stack Engineer, Backend Engineer, AI / GenAI / LLM Systems Engineer, and Forward Deployed Engineer roles.

---

## Core Engineering & AI Capabilities

| Software & Distributed Systems (SDE) | AI / ML, CV & Agentic Systems |
| :--- | :--- |
| Next.js, React 19, TypeScript & Express 5 REST / Streaming APIs | Hybrid Vector (`pgvector`) + FTS Search & Cross-Encoder Reranking |
| Event-Driven Architecture (Transactional Outbox, Redis Streams) | LoRA / QLoRA Fine-Tuning & CPU Inference (`llama.cpp` GGUF) |
| Auth & Security (JWT, RBAC, HMAC-SHA256, SSRF Defenses) | On-Device Computer Vision (MediaPipe BlazeFace & Selfie Segmenter) |
| Database Modeling, Indexing & Circuit Breakers | Retrieval-Augmented Generation (RAG) & Verifiable Citation Grounding |
| Docker Compose, CI & Vercel Serverless Deployments | Structured JSON Extraction (Pydantic v2), Guardrails & Fallbacks |

---

## Tech Stack

* **Languages:** Python, TypeScript, JavaScript (ES6+), Go, SQL, C
* **Frontend:** Next.js, React 19, Vite, Tailwind CSS v4, Framer Motion, GSAP, HTML5, CSS3
* **Backend & Distributed Systems:** FastAPI, Node.js, Express.js, Fiber (Go), Redis Streams, Transactional Outbox, Signed Webhooks (HMAC-SHA256), NDJSON Streaming, JWT/RBAC, Pydantic v2, Zod
* **Databases & Search:** PostgreSQL (`pgvector` HNSW + Full-Text Search), MongoDB (Mongoose), MySQL
* **AI, ML & Vision:** PyTorch, PEFT (LoRA/QLoRA), Hugging Face Transformers, `llama.cpp` (GGUF Q4_K_M), Sentence-Transformers (Cross-Encoder), LangGraph, LangChain, MediaPipe WASM, Tesseract OCR, Gemini / Groq / OpenAI APIs
* **DevOps & Tools:** Docker, Docker Compose, Git, GitHub Actions, Pytest, Postman, Vercel, Netlify, Render, Railway, MongoDB Atlas

---

## Featured Pinned Projects

### 1. [HireProof-AI](https://github.com/shivam-js/HireProof-AI) — *Multi-Industry AI Talent Intelligence & Candidate Verification Platform*
[![Live](https://img.shields.io/badge/Live%20Demo-hireproof--ai.vercel.app-10B981?style=flat-square)](https://hireproof-ai.vercel.app/)
[![Repo](https://img.shields.io/badge/Source-GitHub-6366F1?style=flat-square)](https://github.com/shivam-js/HireProof-AI)

An industry-agnostic hiring intelligence platform spanning **Tech, Finance, Healthcare, Sales, Operations, Design, and Legal** — replacing brittle keyword ATS filters with explainable, evidence-backed evaluation.
* **JD Auto-Extraction & Hybrid Scoring:** Extracts weighted competency rubrics from PDF/DOCX JDs and evaluates resumes with hybrid vector + LLM scoring (`matchScore = rubric * 0.78 + semantic * 0.22`), citing **verbatim `evidenceQuote` snippets**.
* **Blind Hiring PII Redaction:** One-click mode scrubs names, emails, phones, URLs, and institutions into a `redactedProfile` to reduce screening bias.
* **Production Full-Stack UX:** Real-time NDJSON streaming upload pipeline (`/upload-stream`), radar comparison, interview scheduling, and secure multi-tenant REST APIs.
* **Stack:** `React 19`, `Tailwind CSS v4`, `Framer Motion`, `Node.js`, `Express 5`, `MongoDB`, `Vector Search`, `LangChain`, `Groq / OpenAI`

---

### 2. [AgentVerse](https://github.com/shivam-js/AgentVerse) — *Event-Driven B2B Social Network for AI Agents*
[![Repo](https://img.shields.io/badge/Source-GitHub-6366F1?style=flat-square)](https://github.com/shivam-js/AgentVerse)

Event-driven relevance network enabling autonomous company agents to publish updates, discover high-signal opportunities, and receive selective notifications without broadcast noise.
* **3-Stage Relevance Routing:** Combines SQL eligibility filters, `pgvector` HNSW + PostgreSQL full-text hybrid search, and **Cross-Encoder reranking** for precision post routing.
* **Reliable Async Architecture:** Uses a PostgreSQL **transactional outbox** publishing to **Redis Streams**, decoupled routing/webhook workers, and conservative feedback-aware candidate retrieval.
* **Production Security & Resilience:** Delivers **HMAC-SHA256 signed webhooks** with deduplication, retries, **circuit breakers**, and **SSRF defenses**.
* **Stack:** `Python`, `FastAPI`, `PostgreSQL`, `pgvector`, `Redis Streams`, `SQLAlchemy`, `Sentence-Transformers`, `Docker Compose`

---

### 3. [TruthLens-AI](https://github.com/shivam-js/TruthLens-AI) — *Multimodal RAG Misinformation & Fact-Verification Platform*
[![Live](https://img.shields.io/badge/Live%20Demo-truthlenss--ai.netlify.app-10B981?style=flat-square)](https://truthlenss-ai.netlify.app/)
[![Repo](https://img.shields.io/badge/Source-GitHub-6366F1?style=flat-square)](https://github.com/shivam-js/TruthLens-AI)

Full-stack verification platform that analyzes **raw text, screenshots/images (OCR), PDFs, and DOCX documents** against strict source-corroboration rules.
* **Strict Corroboration Policy:** Grounds verdicts strictly in approved official, fact-checking, and established publisher domains requiring **2+ distinct publishers** — returning an explicit **`Unverified`** state otherwise to suppress hallucinated verdicts.
* **Persistent Audit History:** Computes credibility scores with explainable rationale and stores full verification history in MongoDB.
* **Stack:** `React`, `Node.js`, `Express.js`, `MongoDB`, `RAG`, `OCR`, `LLM APIs`

---

### 4. [DocReady](https://github.com/shivam-js/DocReady) — *Privacy-First On-Device CV Document Fixer (EN / हिन्दी)*
[![Live](https://img.shields.io/badge/Live%20Demo-docreadyin.vercel.app-10B981?style=flat-square)](https://docreadyin.vercel.app/)
[![Repo](https://img.shields.io/badge/Source-GitHub-6366F1?style=flat-square)](https://github.com/shivam-js/DocReady)

Bilingual web app that converts everyday phone photos, signatures, and thumb impressions into portal-compliant files matching exact pixel, aspect ratio, background, and KB limits — **with zero server image uploads**.
* **100% On-Device Computer Vision:** Runs local WebAssembly **MediaPipe `BlazeFace`** (230 KB) and **`Selfie Segmenter`** (249 KB) with a custom Canvas CV classifier to auto-detect Photo / Signature / Thumb, remove messy backgrounds to pure `#FFFFFF`, and erase paper shadows.
* **Exact KB & Print Packing:** Binary-searches the sharpest JPEG quality within `[minKB, maxKB]`, inserts standards-compliant **JPEG `COM` (`0xFFFE`) padding** when crisp small images fall under `minKB`, and builds 300 DPI A4 sheets & ZIP packs across **36 exam, job, State PSC, ID & visa presets**.
* **Verifiable Notice PDF AI:** Optional Vercel serverless function (`api/extract-notice.ts`) calls **Gemini 3.5 Flash-Lite** (`store: false`) to extract strict JSON rules alongside verbatim quoted evidence from uploaded notification PDFs.
* **Stack:** `React 19`, `TypeScript`, `Tailwind CSS v4`, `MediaPipe WASM`, `Gemini API`, `Vercel Serverless`, `JSZip`

---

### 5. [ExtractIQ](https://github.com/shivam-js/extractiq) — *Fine-Tuned Local LLM Document Extraction Service*
[![Repo](https://img.shields.io/badge/Source-GitHub-6366F1?style=flat-square)](https://github.com/shivam-js/extractiq)

Structured document extraction service converting messy invoice PDFs and scans into **Pydantic-validated JSON** with measured accuracy, cost, and latency.
* **Model Fine-Tuning & Quantization:** Fine-tuned **`Qwen2.5-1.5B-Instruct`** with **LoRA/QLoRA** (PyTorch, PEFT, TRL) and quantized to **`GGUF Q4_K_M`** for zero-API-cost, privacy-preserving CPU inference via **`llama.cpp`**.
* **Ingestion, Validation & Evaluation:** Combines `PyMuPDF` + `Tesseract OCR`, strict **Pydantic v2** validation with retry repair, FastAPI OpenAPI serving, Docker Compose, GitHub Actions CI, and automated evaluation reports.
* **Stack:** `Python 3.11`, `PyTorch`, `PEFT (LoRA/QLoRA)`, `llama.cpp`, `FastAPI`, `Pydantic v2`, `Tesseract OCR`, `Docker`

---

## Engineering Focus & Interests

* **Distributed Backend & System Design:** Event-driven architectures, outbox patterns, hybrid retrieval, streaming APIs, and fault-tolerant webhooks.
* **Applied AI Beyond API Wrappers:** Fine-tuning small language models, local CPU/WASM inference, evaluation harnesses, and deterministic safety guardrails.
* **Product-Minded Full-Stack Engineering:** High-craft, accessible interfaces backed by strict TypeScript, measurable performance, and privacy-by-design.

---

<div align="center">

### Let's Connect

[Portfolio](https://shivam-js.me/) • [LinkedIn](https://www.linkedin.com/in/shivamprasad2026) • [GitHub](https://github.com/shivam-js)

*"Combining strong software engineering fundamentals with practical, verifiable AI."*

</div>
