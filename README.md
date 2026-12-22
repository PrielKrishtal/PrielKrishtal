<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./banner-dark.svg">
  <img src="./banner-light.svg" width="100%" alt="Priel Krishtal, junior software developer building production systems with ML and AI"/>
</picture>

<a href="https://linkedin.com/in/prielkrishtal"><img src="https://custom-icon-badges.demolab.com/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin-white&logoColor=white" alt="LinkedIn"/></a>
<a href="https://prielkrishtal.github.io"><img src="https://img.shields.io/badge/Portfolio-111827?style=for-the-badge&logo=githubpages&logoColor=white" alt="Portfolio"/></a>
<a href="https://linkedin.com/in/prielkrishtal"><img src="https://img.shields.io/badge/CV-available_on_request-374151?style=for-the-badge&labelColor=111827" alt="CV available on request via LinkedIn"/></a>

</div>

<br/>

Final-year Computer Science student at Afeka College of Engineering. I design, build and deploy software end to end, with a focus on reliable backend systems and applied AI.
I currently run two systems in production: **FilingBot**, an event-driven pipeline that has processed over 570 live SEC filings, and **ClarityScan**, an OCR platform for Hebrew and English receipts.
I am looking for a part-time software engineering role in Israel.

---

## Now building

### [Hebrew Prompt Compression](https://github.com/PrielKrishtal/hebrew-prompt-compression) · final-year project

![Status](https://img.shields.io/badge/status-in_development-F59E0B?style=for-the-badge)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)
![DictaBERT](https://img.shields.io/badge/DictaBERT-1F2937?style=for-the-badge)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

A local proxy that removes low-value Hebrew words from prompts before they reach an LLM API, to cut token cost without hurting the answer.
Currently in R&D: building the teacher-student distillation pipeline, from LLM teacher selection to labeled training data for a Hebrew BERT classifier.

---

## Projects

### [FilingBot](https://github.com/PrielKrishtal/FilingBot) · insider-trading alerts from SEC filings

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Redis Streams](https://img.shields.io/badge/Redis_Streams-FF4438?style=for-the-badge&logo=redis&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Groq](https://img.shields.io/badge/Groq-gpt--oss--120b-F55036?style=for-the-badge)
![Docker Compose](https://img.shields.io/badge/Docker_Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Oracle Cloud](https://custom-icon-badges.demolab.com/badge/Oracle_Cloud-F80000?style=for-the-badge&logo=oracle&logoColor=white)
![Sentry](https://img.shields.io/badge/Sentry-362D59?style=for-the-badge&logo=sentry&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)

Watches SEC EDGAR for insider trades (Form 4), scores them, and sends Telegram alerts. Runs 24/7 on an Oracle Cloud VM.

Event-driven pipeline that watches SEC EDGAR for insider trades (Form 4), scores them, and sends Telegram alerts. Live 24/7 on Oracle Cloud since October 2026.

<p align="center">
  <img src="./alert.png" width="80%" alt="A real FilingBot Telegram alert: signal rating, the trade, and why it matters"/>
</p>

- **18,000+** filings processed across **3,300+** companies, with **3,100+** high-signal trades surfaced.
- **62%** of filings are resolved by rules, without an LLM call. The rest go to GPT-OSS 120B, with Pydantic-validated output and multi-model failover.
- 4 Python microservices connected by Redis Streams consumer groups, with explicit acks, a dead-letter queue, and duplicates rejected at the database.
- **60+** automated tests in CI, Sentry on all 4 services, nightly off-site PostgreSQL backups, and Docker images cut from **1.8 GB to 427 MB**.

<br/>

### [ClarityScan](https://github.com/PrielKrishtal/clarity-scan) · AI receipt management

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React_18-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)
![Google Vision](https://img.shields.io/badge/Google_Vision-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white)
![OCR](https://img.shields.io/badge/OCR-0F766E?style=for-the-badge)
![Render](https://img.shields.io/badge/Render-000000?style=for-the-badge&logo=render&logoColor=white)

Turns crumpled, low-light Hebrew and English receipt photos into structured ILS/USD expense data, ready for review and approval. Deployed on Render.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./clarityscan-dark.png">
  <img src="./clarityscan-light.png" width="100%" alt="ClarityScan: a crumpled invoice photo turned into structured expense data"/>
</picture>

- Non-blocking OCR pipeline (Google Cloud Vision + FastAPI background tasks); receipt status is a typed state machine enforced in the database.
- OpenCV preprocessing (Gaussian blur, Otsu threshold, 4-point perspective transform) for degraded Hebrew and English receipts.
- JWT + Argon2 auth; multi-currency ILS/USD with money stored as `Numeric(10,2)`.

---

## Tech stack

| Area | Tools |
|:--|:--|
| **Languages** | ![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white) ![C](https://img.shields.io/badge/C-00599C?style=for-the-badge&logo=c&logoColor=white) ![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white) ![C#](https://img.shields.io/badge/C%23-239120?style=for-the-badge) |
| **Backend** | ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white) ![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=for-the-badge&logo=pydantic&logoColor=white) ![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=for-the-badge&logo=sqlalchemy&logoColor=white) ![Redis](https://img.shields.io/badge/Redis_Streams-FF4438?style=for-the-badge&logo=redis&logoColor=white) |
| **Data & AI** | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white) ![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black) ![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white) |
| **Infra** | ![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black) ![Bash](https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white) ![Oracle Cloud](https://custom-icon-badges.demolab.com/badge/Oracle_Cloud-F80000?style=for-the-badge&logo=oracle&logoColor=white) |
