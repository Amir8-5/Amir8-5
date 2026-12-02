# Hi, I'm Amir Diba 👋

**Computer Science student at the University of Toronto (graduating 2028)** · Full-stack and backend developer

🔎 **Looking for Summer 2027 software engineering internships** (full stack, backend or frontend)

📫 [amir.diba.da@gmail.com](mailto:amir.diba.da@gmail.com) · [LinkedIn](https://www.linkedin.com/in/amir-diba-da/)
<!-- TODO: add " · [Resume (PDF)](./resume.pdf)" once a resume is added -->


I build and deploy complete products: a React or Next.js frontend, a Python API, a cache, a database and a Docker container, then I measure how well it works.

---

## Featured projects

### 🗡️ [FromSoftware Image Classifier](https://github.com/Amir8-5/fromsoft_classifier) · [Live demo](https://fromsoft-frontend.vercel.app/)
A fine-tuned ResNet50 that identifies which of 7 games a screenshot came from, served by a FastAPI backend.
- Trained on **130k+ images**; reached a **0.95 weighted F1** on 14k held-out test images (accuracy went from 85% to 95% after tuning)
- Fixed class imbalance with inverse-frequency class weights, plus data augmentation and layer freezing
- API has **Redis caching** keyed by image SHA-256, **per-IP rate limiting**, and upload validation; runs in Docker on Hugging Face Spaces with a React + Vite frontend on Vercel

`PyTorch` `FastAPI` `Redis` `Docker` `React` `Tailwind`

### 📚 [University Course Manager](https://github.com/Amir8-5/University-Course-Manager) · [Live demo](https://university-course-manager.vercel.app)
A Next.js app where students track courses, grades and GPA, and upload a syllabus to get its grading scheme extracted automatically by an LLM.
- **LLM syllabus parser** (LlamaParse + Groq) turns PDFs into structured, weighted grading rows
- Cuts cost and payload size by **cropping PDFs in the browser** (pdf-lib) and **gzip-compressing uploads** with `CompressionStream`
- Per-IP rate limiting on the LLM endpoint to prevent abuse

`Next.js` `TypeScript` `React 19` `Tailwind` `Zustand` `LLM APIs`

### 🌐 [Distributed Model Training Server in C](https://github.com/Amir8-5/CSC209-Final)
Team project: a multi-client TCP server that coordinates training of a linear regression model across several clients.
- Handles many connections at once with `select()`-based I/O multiplexing
- Defines a custom binary protocol for exchanging data and model parameters

`C` `POSIX sockets` `Make`

### ⬇️ [Quercus / Canvas Material Downloader](https://github.com/Amir8-5/Quercus-Material-Downloader)
A Python CLI that downloads every course file from a Canvas LMS page into an organized folder.
- Several scraping strategies (pages, modules, file tables, Canvas REST API)
- Skips files it already has, retries with exponential backoff, and filters by file type

`Python` `REST APIs` `CLI`

### 🌪️ [Weather Safety Application](https://github.com/Amir8-5/weather-safety-application) · [Video demo](https://www.youtube.com/watch?v=bqQsm49eXjg)
A Django app that shows friends' locations on a map and alerts you when any of them is inside a live disaster zone.

`Django` `Django REST Framework` `Leaflet.js` `Shapely`

---

## 🚧 Currently building

**[Resume Matcher](https://github.com/Amir8-5/resume-matcher)**: upload a resume and get ranked Canadian job postings, each showing which of your bullets match which requirements and what's missing.<br>
Two-stage retrieval (vector search, then per-requirement scoring), a nightly job ingestion pipeline, and auth with argon2 and Redis sessions.<br>
`Next.js` `FastAPI` `PostgreSQL + pgvector` `Redis` `Docker Compose`

**[Vector Search Engine](https://github.com/Amir8-5/vector-search-engine)**: a C++ approximate nearest neighbour engine (HNSW) that will replace pgvector inside Resume Matcher, benchmarked on recall and latency.<br>
`C++`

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
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/redis/redis-original-wordmark.svg" alt="Redis" width="36" height="36"/>
<img src="https://www.vectorlogo.zone/logos/pytorch/pytorch-icon.svg" alt="PyTorch" width="36" height="36"/>
<img src="https://upload.wikimedia.org/wikipedia/commons/0/05/Scikit_learn_logo_small.svg" alt="scikit-learn" width="36" height="36"/>
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/docker/docker-original-wordmark.svg" alt="Docker" width="36" height="36"/>
<img src="https://www.vectorlogo.zone/logos/git-scm/git-scm-icon.svg" alt="Git" width="36" height="36"/>
</p>


**Languages:** Python, TypeScript, JavaScript, Java, C, SQL, HTML/CSS<br>
**Frontend:** React, Next.js, Tailwind CSS, Vite<br>
**Backend:** FastAPI, Django, Django REST Framework, REST API design, Redis, PostgreSQL<br>
**ML:** PyTorch, torchvision, scikit-learn<br>
**Tools and deployment:** Docker, Git, Vercel, Hugging Face Spaces, Linux

🧠 **[125+ NeetCode problems solved](https://github.com/Amir8-5/neetcode-submissions)** (data structures and algorithms)
