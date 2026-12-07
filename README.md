<div align="center">
  <img src="assets/header.svg" width="100%" alt="Mehmet Emin Barutcu, AI and Data Engineer. ML pipelines from data to production.">
</div>

<p align="center">
  <a href="https://www.linkedin.com/in/mehmeteminbarutcu"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:barutcumehmetemin34@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://github.com/Memedem1n/Memedem1n/blob/main/cv/Mehmet-Emin-Barutcu-CV-EN.pdf"><img src="https://img.shields.io/badge/CV-English-1F3A5F?style=for-the-badge" alt="CV in English"></a>
  <a href="https://github.com/Memedem1n/Memedem1n/blob/main/cv/Mehmet-Emin-Barutcu-CV-TR.pdf"><img src="https://img.shields.io/badge/CV-T%C3%BCrk%C3%A7e-1F3A5F?style=for-the-badge" alt="CV in Turkish"></a>
</p>

## 👋 Hi, I'm Mehmet Emin

I'm a Python-focused **AI and data engineer** based in Istanbul. I build ML systems end to end: collecting and cleaning data, training models, running experiments on HPC clusters, and serving the results through production APIs.

I also ship complete products on my own by running AI coding agents (Claude Code, Codex, Gemini CLI) the way you would run a team: with specs, roles, tests and code review.

- 🔭 **Now:** AI & Data Forward Deployed Engineer, part-time (details under NDA)
- 🧪 **Before:** led the AI team at BlueSense, where I trained a BERT-based skin-concern classifier and shipped it as a FastAPI recommender
- 🖥️ **At home on HPC:** SLURM job arrays on NVIDIA H100 GPUs and reproducible training pipelines over SSH
- 🛠️ **Building:** DekOnay, a forgery-detection system for bank transfer receipts
- 🎓 **Education:** BSc in Information Systems Engineering, Muğla Sıtkı Koçman University (2026)
- 💼 **Open to:** full-time AI / ML and data engineering roles (remote, hybrid or on-site)

<div align="center">
  <img src="assets/numbers.svg" width="100%" alt="By the numbers: 116K training examples for a BERT classifier, 9 experiment scenarios on NVIDIA H100 GPUs, 1,164 real bank receipts used to measure DekOnay, 1,037 automated tests in a solo-built product.">
</div>

## 🚀 Featured work

<table>
<tr>
<td width="50%" valign="top">
<img src="assets/cover-dekonay.svg" width="100%" alt="DekOnay">
<br><br>
<b>DekOnay</b> · <i>private repo</i>
<br><br>
Forgery detection for Turkish bank transfer receipts (PDF, photo and HTML). It combines PDF forensics (hidden text, overwritten values, incremental saves, editor traces) with four-engine OCR voting, and serves results through a Telegram bot, a review panel and a local HTTP API.
<br><br>
📊 Measured on <b>1,164 real receipts</b> from 12 institutions<br>
✅ <b>1,037 automated tests</b><br>
⚡ Built in seven weeks with Claude Code
<br><br>
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
<img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI">
<img src="https://img.shields.io/badge/aiogram-2CA5E0?style=flat-square&logo=telegram&logoColor=white" alt="aiogram">
<img src="https://img.shields.io/badge/pikepdf-555555?style=flat-square" alt="pikepdf">
<img src="https://img.shields.io/badge/RapidOCR-555555?style=flat-square" alt="RapidOCR">
<img src="https://img.shields.io/badge/Tesseract-555555?style=flat-square" alt="Tesseract">
<img src="https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white" alt="pytest">
</td>
<td width="50%" valign="top">
<a href="https://github.com/Memedem1n/Recommendation-Systems-BlueSense"><img src="assets/cover-recsys.svg" width="100%" alt="Recommendation Systems"></a>
<br><br>
<b><a href="https://github.com/Memedem1n/Recommendation-Systems-BlueSense">Recommendation Systems</a></b> · <i>BlueSense</i>
<br><br>
An end-to-end skincare recommendation pipeline: parallel Selenium scrapers, ingredient normalization, a BERT-based concern classifier and a FastAPI service that returns ranked products.
<br><br>
📊 <b>116K training examples</b> built from 16.5K products<br>
🧬 <b>18K ingredients</b> normalized<br>
🖥️ 9-scenario sweep on <b>NVIDIA H100</b> GPUs with SLURM
<br><br>
<img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch">
<img src="https://img.shields.io/badge/Transformers-FFD21E?style=flat-square&logo=huggingface&logoColor=black" alt="Hugging Face Transformers">
<img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI">
<img src="https://img.shields.io/badge/Selenium-43B02A?style=flat-square&logo=selenium&logoColor=white" alt="Selenium">
<img src="https://img.shields.io/badge/SLURM-2E3440?style=flat-square" alt="SLURM">
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/Memedem1n/bdd100k-traffic-perception"><img src="assets/cover-bdd100k.svg" width="100%" alt="BDD100K Traffic Perception"></a>
<br><br>
<b><a href="https://github.com/Memedem1n/bdd100k-traffic-perception">BDD100K Traffic Perception</a></b>
<br><br>
A traffic perception prototype on BDD100K: object detection and drivable-area segmentation with YOLO11, driving overlays on video and a Streamlit panel for metrics and demos.
<br><br>
🛣️ Drivable area: <b>mIoU 0.76</b>, mask mAP50 0.94<br>
🚗 Object detection: <b>mAP50 0.51</b>
<br><br>
<img src="https://img.shields.io/badge/Ultralytics_YOLO11-111F68?style=flat-square" alt="Ultralytics YOLO11">
<img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white" alt="OpenCV">
<img src="https://img.shields.io/badge/CUDA-76B900?style=flat-square&logo=nvidia&logoColor=white" alt="CUDA">
<img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" alt="Streamlit">
</td>
<td width="50%" valign="top">
<img src="assets/cover-codex-company.svg" width="100%" alt="Codex Company">
<br><br>
<b>Codex Company</b> · <i>private repo</i>
<br><br>
A repo-first CLI that runs OpenAI Codex like a software company: a CEO agent orchestrates 20+ specialist roles (product, architecture, engineering, security, QA, DevOps), with decisions and state tracked in Git.
<br><br>
🏢 <b>CEO + 20+ roles</b><br>
🗂️ Decisions and state live in the repository
<br><br>
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
<img src="https://img.shields.io/badge/Codex_CLI-412991?style=flat-square" alt="Codex CLI">
<img src="https://img.shields.io/badge/YAML-CB171E?style=flat-square&logo=yaml&logoColor=white" alt="YAML">
</td>
</tr>
</table>

### More things I've built

| Project | What it is | Stack |
|---|---|---|
| [Ridesharing&nbsp;SuperApp](https://github.com/Memedem1n/ridesharing-app) | Shared-ride platform covering people, pets, cargo and food delivery, with QR boarding, document verification and real-time chat. | Flutter, Riverpod, NestJS, Prisma, PostgreSQL, Socket.io, Docker |
| [Sparse&nbsp;Ride](https://github.com/Memedem1n/projectnext) | Vehicle classifieds platform with a six-step listing wizard, visual damage reports, dealer accounts and map integration. | Next.js 16, React 19, TypeScript, Prisma, Supabase, Tailwind CSS |
| [Yoliva](https://github.com/Memedem1n/Yoliva-V2) | Native iOS app for intercity ride sharing: trip search and publishing, boarding QR tickets, a women-only mode and price-bounded fares. | SwiftUI, Keychain, Face ID, GitHub Actions |
| [Scraper&nbsp;Lens](https://github.com/Memedem1n/trendyol-hepsiburada-product-scraper-dashboard) | Trendyol and Hepsiburada scrapers plus a browser dashboard with a profit engine, filtering, comparison and CSV export. | Python, JavaScript |
| [DevExit](https://github.com/Memedem1n/DevExit) | Marketplace for buying and selling software projects: listings, offers, an NDA flow, watchlists and chat. | Next.js, Prisma, NextAuth, Tailwind CSS |
| [EWG&nbsp;Scrapers](https://github.com/Memedem1n/Ewg_Scrapers) | Parallel Selenium scrapers that collect cosmetic product and ingredient data from EWG Skin Deep. | Python, Selenium, pandas |
| [Facial&nbsp;Age&nbsp;Estimation Benchmark](https://github.com/Memedem1n/aging-prediction-public) | Benchmarking environment for facial age estimation models (MiVOLO v2). | PyTorch, timm, Docker, MLflow |

<div align="center"><img src="assets/divider.svg" width="100%" alt=""></div>

## 🧰 Tech stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=py,pytorch,tensorflow,sklearn,opencv,fastapi,postgres,docker,linux,git,bash,selenium&perline=12" alt="Python, PyTorch, TensorFlow, scikit-learn, OpenCV, FastAPI, PostgreSQL, Docker, Linux, Git, Bash, Selenium">
</p>

| Area | Tools |
|---|---|
| **Languages** | Python · SQL · TypeScript |
| **ML / DL** | PyTorch · Hugging Face Transformers · scikit-learn · Ultralytics YOLO · OpenCV · TensorFlow |
| **LLM / NLP** | BERT fine-tuning · LLM workflows · prompt engineering |
| **MLOps** | SLURM / HPC (NVIDIA H100) · SSH · Linux · Docker · MLflow · Git |
| **Data / Backend** | FastAPI · PostgreSQL · ETL · data warehousing · pandas · Selenium · Streamlit |
| **AI agents** | Claude Code · OpenAI Codex · Gemini CLI |

## 🤖 How I build with AI agents

<div align="center">
  <img src="assets/agents.svg" width="100%" alt="My workflow: 1 Spec (requirements and acceptance tests), 2 Plan (tasks split by role, state kept in Git), 3 Agents (Claude Code, Codex, Gemini CLI), 4 Verify (tests, real data and code review), 5 Ship (bots, APIs, web and mobile apps).">
</div>

I treat coding agents as a team, not as autocomplete. I write the spec and the acceptance tests, split the work across role-specific agents, keep decisions and state in Git, and check everything against tests and real data before it ships.

- **DekOnay:** about 970 commits in seven weeks, 1,037 automated tests, measured on 1,164 real receipts
- **Codex Company:** the orchestration layer itself, with a CEO agent and 20+ specialist roles
- **Yoliva:** a three-agent workflow (architect, UI coder, QA and security) defined in the repository

<div align="center"><img src="assets/divider.svg" width="100%" alt=""></div>

## 💼 Experience

| When | Role | Where |
|---|---|---|
| Oct&nbsp;2026&nbsp;–&nbsp;now | **AI & Data Forward Deployed Engineer** (part-time) | Confidential (NDA) |
| Oct&nbsp;2025&nbsp;–&nbsp;Oct&nbsp;2026 | **AI & ML Engineer (Team Lead)** | BlueSense · USA (remote) |
| Jul&nbsp;–&nbsp;Oct&nbsp;2025 | AI & ML Intern | BlueSense |
| Jul&nbsp;–&nbsp;Sep&nbsp;2024 | Software & Data Engineering Intern | Istanbul Metropolitan Municipality, Smart City |
| Jun&nbsp;–&nbsp;Aug&nbsp;2024 | Software Engineering Intern | Likya Ofis Bilgisayar |
| Nov&nbsp;2023&nbsp;–&nbsp;Dec&nbsp;2025 | Founder | Barutcu Ltd (cross-border e-commerce) |
| Nov&nbsp;2022&nbsp;–&nbsp;Jul&nbsp;2025 | Instructor | BayAffluence |

## 🎓 Education and certifications

- **BSc, Information Systems Engineering** · Muğla Sıtkı Koçman University · 2020 – 2026
- **HackerRank (2026):** Software Engineer · SQL (Advanced) · Problem Solving (Intermediate)
- **BTK Akademi (2024):** Artificial Intelligence and Algorithms · Personalized GPTs
- **Google (2024):** AI-Powered Shopping Ads
- **Languages:** Turkish (native) · English (B2)

## 📫 Get in touch

The fastest way to reach me is [LinkedIn](https://www.linkedin.com/in/mehmeteminbarutcu) or email: barutcumehmetemin34@gmail.com. My CV is available in [English](https://github.com/Memedem1n/Memedem1n/blob/main/cv/Mehmet-Emin-Barutcu-CV-EN.pdf) and [Turkish](https://github.com/Memedem1n/Memedem1n/blob/main/cv/Mehmet-Emin-Barutcu-CV-TR.pdf).

<div align="center">
  <img src="assets/footer.svg" width="100%" alt="">
</div>
