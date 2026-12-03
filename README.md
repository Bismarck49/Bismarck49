# Hi, I'm Sanidhya Koranne 👋

**Backend Engineer & Team Lead** · Python · Django · DRF · FastAPI · PostgreSQL · Redis · Celery
📍 Indore, India · 🌍 Open to remote roles · ✅ Available immediately

> ### 🔒 Why this profile looks quiet
> My major work lives in **private repositories**: a multi-tenant SaaS I built solo for a paying client, and the backend of a social media startup where I lead the team.
> GitHub doesn't show private code publicly, so the work is summarised below. **I'm happy to walk through the architecture and code live in an interview.**

---

## 🍽️ GUC Manager · sole developer · [live ↗](https://gucmanager.onrender.com)
A restaurant-operations SaaS used in production by a paying restaurant client. Full case study: **[gucmanager-case-study](https://github.com/Bismarck49/gucmanager-case-study)**

- **Multi-tenant SaaS:** I re-architected a single-restaurant app into tenant-scoped data access, with a global DRF permission blocking cross-tenant reads, self-serve sign-up with admin approval, and a **zero-downtime PostgreSQL migration on live data**
- **Offline-first desktop app (Electron):** crash-safe on-disk outbox (fsync + atomic rename), ordered sync replay, per-user cache, and server-validated original timestamps
- **Domain engines:** payroll and attendance, a double-entry inventory ledger across 3 storage levels, recipe-based kitchen stock deduction, and food costing with daily history
- **118 backend tests** · auto-deploy to Render · features shipped the same day from client voice notes

`Django REST Framework` `SimpleJWT` `PostgreSQL` `React (Vite)` `Electron` `Render`

## 🏗️ Savvyo · Backend Team Lead (10/2026 – present) · private
Social media startup. I lead a team of Python and Go engineers.

- **Media pipeline (shipped):** direct-to-S3 uploads via presigned URLs, with Celery workers running ffprobe validation and metadata extraction
- **Post creation API (shipped):** multiple media attachments, drafts and scheduled publishing; atomic and idempotent, so retries never create duplicates; documented in OpenAPI and Bruno
- **AI avatar service (prototype):** FastAPI + Gemini on Vertex AI, with cancel/resume, backoff, crash recovery and cost limits; runs on Azure
- **Team practices:** code-quality standards (conventional commits, reviews, API contracts) and sprint planning

`Django 5` `DRF` `PostgreSQL` `Redis` `Celery` `AWS S3` `Docker` `FastAPI` `Vertex AI` `Azure`

## 💼 Before that
- **American Chase LLP** (2023–2026), US payroll & workforce platform: API latency **~5s → 109ms**, **740 → 2** queries per request, LLM CV matching that cut manual screening **~80%**, and Playwright scrapers handling hundreds of thousands of postings a day. **3× Employee of the Quarter.**
- **Inoffice Pay** (2022–2023), FinTech payments backend.

More (older projects, [mmtijobs.com](https://www.mmtijobs.com)): **[github.com/sanidhyarc200](https://github.com/sanidhyarc200)**

## 📫 Contact
[LinkedIn](https://www.linkedin.com/in/sanidhya49/) · paracammando123@gmail.com
