# Hi, I'm Amir Diba 👋

**Computer Science student at the University of Toronto (Expected May 2028 · 3.64 GPA)** · Toronto, ON  
Full-stack & backend software developer

🔎 **Looking for Summer 2027 software engineering internships in Canada** (full-stack, backend, or frontend)

📫 [amir.diba.da@gmail.com](mailto:amir.diba.da@gmail.com) · [LinkedIn](https://www.linkedin.com/in/amir-diba-da/)

I build and ship complete web and backend systems—React/Next.js frontends, Python/FastAPI APIs, Postgres/Redis data layers, Dockerized services, and automated test suites in CI.

---

## 💻 Experience

- **Cedar Made** — *Software Developer (Industry Partner Project)* · Built client-portal file sharing, threaded project messaging, and business contacts features (`React`, `TypeScript`, `Node.js/Express`, `Supabase/PostgreSQL`) with **PostgreSQL Row-Level Security (RLS)** policies for private message threads and attachments, server-authorized 60-second signed URLs, unified magic-byte upload validation, and `Vitest` + `Supertest` + `pgTAP` tests in GitHub Actions CI for an 8-person team.
- **You're Next Career Network (YNCN)** — *Software Developer* · Built interactive SVG booth drag-and-drop editing (custom React pointer events + pixel-to-SVG coordinate transforms) and a multi-format admin map export pipeline (`PNG`/`JPEG`/`PDF`, multi-floor layouts, role-specific label modes) for `maps.yourenext.ca` (`React`, `Node.js/Express`, `Firestore`).
- **University of Toronto Formula Racing** — *Web Developer* · Built and maintain the club's responsive `React` + `Tailwind CSS` web application (cars, members, sponsors) serving 400+ users, with Netlify CI/CD pull-request preview deploys.

---

## 🚧 Currently building

### 🔍 [Resume Matcher](https://github.com/Amir8-5/resume-matcher)
Full-stack job matching platform that ranks Canadian postings against an uploaded resume, showing matched bullets and missing requirements.
- **Data & ingestion:** ETag-aware Greenhouse ingestion across 26 company boards (~6,000 postings / ~950 in Canada), stored in `PostgreSQL + pgvector` with SQLAlchemy models, Alembic migrations, and automated schema-drift tests
- **Backend & infra:** `FastAPI` service with cursor-paginated jobs/filter APIs, multi-service `Docker Compose` (`web`, `api`, `worker`, `postgres`, `redis`), Codespaces dev container, and 3-job GitHub Actions CI (`ruff` + `pytest` against pgvector, `Vitest` + Next.js build, full Compose smoke check)
- **Next up:** Next.js jobs UI (generated OpenAPI TypeScript client), resume parsing, and two-stage vector + requirement matching

`Next.js` `TypeScript` `FastAPI` `PostgreSQL + pgvector` `Redis` `Docker Compose` `GitHub Actions`

---

## 🚀 Featured projects

### 🗡️ [FromSoftware Image Classifier](https://github.com/Amir8-5/fromsoft_classifier) · [Live demo](https://fromsoft-frontend.vercel.app/)
Fine-tuned ResNet50 identifying which of 7 FromSoftware games a screenshot came from, served by a Dockerized FastAPI backend.
- Trained on **130k+ images**, reaching **0.95 weighted F1** on 14k held-out test images (improving accuracy from 85% to 95% via inverse-frequency class weights, data augmentation, and layer freezing)
- Fail-open **Redis caching** keyed by image SHA-256, **per-IP rate limiting** (10 req/min), and pre-inference upload validation; deployed on Hugging Face Spaces with a React + Vite frontend on Vercel

`PyTorch` `FastAPI` `Redis` `Docker` `React` `Tailwind CSS`

### 🤖 [AgenticArmy — Multi-Agent VS Code Extension (Genesis Hackathon)](https://github.com/HasNate618/genai-genesis-2026)
Team project: a human-in-the-loop multi-agent coding pipeline pairing a VS Code extension UI with a FastAPI orchestration backend.
- **My part:** built the TypeScript VS Code extension (webview sidebar, live job/log polling, plan/result review UI) and the initial FastAPI job pipeline with `asyncio.Event` human approval gates for plans and results
- **Team:** extended the pipeline into a 10-stage workflow with pre-execution conflict detection for overlapping file edits, loopbacks on merge/QA failures, and RAG memory

`TypeScript` `VS Code API` `FastAPI` `Python` `LLM` `RAG`

### 📚 [University Course Manager](https://github.com/Amir8-5/University-Course-Manager)
Next.js app for tracking university courses, grades, and GPA, featuring an LLM-powered syllabus parser that extracts structured grading schemes from PDFs.
- **LLM syllabus parser** (`LlamaParse` + `Groq`) converts syllabus PDFs into normalized, weighted grading tables
- Cuts API cost and payload size via **client-side PDF cropping** (`pdf-lib`) and **browser gzip compression** (`CompressionStream`), protected by per-account rate limiting (2 parses/day), SHA-256 result caching, and GitHub Actions CI

`Next.js` `TypeScript` `React 19` `Tailwind CSS` `Zustand` `LLM APIs`

### 🌐 [Distributed Model Training Server in C](https://github.com/Amir8-5/CSC209-Final)
Team project: a multi-client TCP server in C that coordinates linear regression training across concurrent clients.
- Handles concurrent connections using `select()`-based I/O multiplexing over POSIX sockets
- Implements a custom binary wire protocol for exchanging training batches and model parameters

`C` `POSIX Sockets` `Make`

### ⬇️ [Quercus / Canvas Material Downloader](https://github.com/Amir8-5/Quercus-Material-Downloader)
Python CLI that downloads course materials from Quercus / Canvas LMS pages into organized local directories.
- Multi-strategy scraper (wiki pages, modules, file tables, Canvas REST API) with resume/skip support, file-type filtering, and exponential backoff retries

`Python` `REST APIs` `CLI`

### 🌪️ [Weather Safety Application](https://github.com/Amir8-5/weather-safety-application) · [Video demo](https://www.youtube.com/watch?v=bqQsm49eXjg)
Django emergency-response app that maps friends' locations against live disaster zones from the Kontur API across 100+ countries, with area-of-effect caching to cut redundant API overhead by 20%.

`Django` `Django REST Framework` `Leaflet.js` `Shapely` `SQL`

---

## 🛠️ Skills

<p align="left">
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/python/python-original.svg" alt="Python" width="36" height="36"/>
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/typescript/typescript-original.svg" alt="TypeScript" width="36" height="36"/>
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/javascript/javascript-original.svg" alt="JavaScript" width="36" height="36"/>
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/java/java-original.svg" alt="Java" width="36" height="36"/>
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/c/c-original.svg" alt="C" width="36" height="36"/>
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/react/react-original-wordmark.svg" alt="React" width="36" height="36"/>
<img src="https://cdn.worldvectorlogo.com/logos/nextjs-2.svg" alt="Next.js" width="36" height="36"/>
<img src="https://www.vectorlogo.zone/logos/tailwindcss/tailwindcss-icon.svg" alt="Tailwind CSS" width="36" height="36"/>
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/fastapi/fastapi-original.svg" alt="FastAPI" width="36" height="36"/>
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/django/django-plain.svg" alt="Django" width="36" height="36"/>
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/postgresql/postgresql-original-wordmark.svg" alt="PostgreSQL" width="36" height="36"/>
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/supabase/supabase-original.svg" alt="Supabase" width="36" height="36"/>
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/redis/redis-original-wordmark.svg" alt="Redis" width="36" height="36"/>
<img src="https://www.vectorlogo.zone/logos/pytorch/pytorch-icon.svg" alt="PyTorch" width="36" height="36"/>
<img src="https://upload.wikimedia.org/wikipedia/commons/0/05/Scikit_learn_logo_small.svg" alt="scikit-learn" width="36" height="36"/>
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/docker/docker-original-wordmark.svg" alt="Docker" width="36" height="36"/>
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/git/git-original.svg" alt="Git" width="36" height="36"/>
</p>

**Languages:** Python, TypeScript, JavaScript, SQL, C, Java, HTML/CSS  
**Frontend:** React, Next.js, Tailwind CSS, Vite  
**Backend & Data:** FastAPI, Django, PostgreSQL, Supabase, Redis, SQLAlchemy, REST APIs  
**ML:** PyTorch, scikit-learn, NumPy  
**Testing & DevOps:** Docker, GitHub Actions, pytest, Vitest, pgTAP, Git, Linux, Netlify, Vercel

🧠 **[125+ NeetCode problems solved](https://github.com/Amir8-5/neetcode-submissions)** (data structures and algorithms)
