# 📋 README — Publish with DIU

<div align="center">

```
╔═══════════════════════════════════════════════════════════════╗
║          PUBLISH WITH DIU — Academic Integrity Platform        ║
║     AI Detection · Plagiarism Check · Journal Management      ║
║                 Daffodil International University              ║
╚═══════════════════════════════════════════════════════════════╝
```

[![Python](https://img.shields.io/badge/Python-3.9+-blue.svg)](https://python.org)
[![Flask](https://img.shields.io/badge/Flask-3.0.3-green.svg)](https://flask.palletsprojects.com)
[![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-2.0-orange.svg)](https://sqlalchemy.org)
[![JWT](https://img.shields.io/badge/Auth-JWT%20%2B%20bcrypt-red.svg)](https://flask-jwt-extended.readthedocs.io)
[![License](https://img.shields.io/badge/License-Institutional-purple.svg)](#)

</div>

---

## 🎯 What is Publish with DIU?

**Publish with DIU** is a full-stack academic integrity and journal management platform for Daffodil International University. It combines:

| Feature | Technology |
|---|---|
| 🔬 AI Content Detection | 5-signal ForensicEngine (custom Python) |
| 📊 Plagiarism Analysis | 5-gram SimilarityEngine + source attribution |
| ✍️ AI Humanization | Ollama (local) + Groq (cloud) LLM integration |
| 📚 Journal Management | Complete editorial pipeline (submit→review→publish) |
| 🤖 AI Assistant | Groq LLM + SerpApi web search |
| 🔐 Auth | JWT + bcrypt + Google OAuth 2.0 |

---

## ⚡ Quick Start

```bash
# Clone / navigate to project
cd "publish with diu"

# Start everything
bash START.sh
```

Open: **http://127.0.0.1:5005**

### Manual Setup

```bash
cd backend
python3 -m venv venv
source venv/bin/activate          # macOS/Linux
# venv\Scripts\activate           # Windows
pip install -r requirements.txt
python3 app.py
```

---

## 🏗️ Architecture

```
Browser (SPA)  ←─────────────→  Flask API (Port 5005)
    │                                     │
    │  JWT REST API                       │
    │                           ┌─────────┴─────────┐
    │                           │                   │
    │                      SQLite DB          AI Services
    │                      (10 tables)    ┌──────────────────┐
    │                                     │ Ollama (local)   │
    │                                     │ Groq (cloud)     │
    │                                     │ CrossRef API     │
    │                                     │ Semantic Scholar │
    │                                     └──────────────────┘
```

---

## 👥 User Roles

```
admin → chief_editor → managing_editor → reviewer → author
```

| Role | Key Capability |
|---|---|
| **author** | Submit manuscripts, run analysis |
| **reviewer** | Peer-review assigned manuscripts |
| **managing_editor** | Assign reviewers, manage manuscripts |
| **chief_editor** | Oversee full pipeline, assign editors |
| **admin** | Full system control, user management |

---

## 📁 Project Structure

```
publish with diu/
├── START.sh                   ← Startup script
├── backend/
│   ├── app.py                 ← Flask API (70+ routes, 1785 lines)
│   ├── models.py              ← SQLAlchemy ORM (10 tables)
│   ├── forensic_engine.py     ← AI detection + similarity engine
│   ├── config.py              ← App configuration
│   ├── seed.py                ← Default data seeder
│   └── requirements.txt       ← Python dependencies
├── frontend/
│   └── publish-with-diu-v2.html  ← SPA frontend (15,980 lines)
├── v3-frontend/               ← React/Vite next-gen frontend
└── docs/
    ├── PROJECT_PROPOSAL.md    ← Formal project proposal
    ├── ARCHITECTURE.md        ← System design + diagrams
    ├── FEATURES.md            ← Complete feature documentation
    ├── STRUCTURE.md           ← Codebase structure analysis
    └── USER_GUIDE.md          ← End-user documentation
```

---

## 🔬 AI Detection Engine

The ForensicEngine applies **5 independent signals** per sentence:

| Signal | Description | Max Score |
|---|---|---|
| A: Lexical Sentinels | 44 known AI marker words detected | 75 pts |
| B: Robotic Rhythm | Syllable variance < 0.45 threshold | 35 pts |
| C: Zipf Deviation | Abnormal word frequency distribution | 30 pts |
| D: Connector Density | Overuse of formal connectors | 20 pts |
| E: Perplexity | Average word length > 5.5 chars | 20 pts |

Academic calibration: citations reward **-25 points**.

Classification:
- `clean` → score < 35%
- `paraphrased` → 35–59%
- `raw` → ≥60% + low rhythm variance

---

## 📚 JMS Manuscript Pipeline

```
SUBMITTED → UNDER_EDITOR_REVIEW → REVIEWER_ASSIGNED
    → UNDER_PEER_REVIEW → REVISION_REQUESTED ↔ RESUBMITTED
    → REVIEWER_APPROVED → APPROVED → PUBLISHED
                                   → REJECTED
```

---

## 🛠️ Tech Stack

| Layer | Technology | Version |
|---|---|---|
| Backend | Python / Flask | 3.9 / 3.0.3 |
| ORM | SQLAlchemy | 2.0.30 |
| Auth | JWT + bcrypt | flask-jwt-extended 4.6.0 |
| Database | SQLite → MySQL | — |
| Frontend | Vanilla HTML/CSS/JS | Single-file SPA |
| AI Local | Ollama (qwen2.5:7b) | Latest |
| AI Cloud | Groq (Mixtral-8x7b) | API |
| Charts | Chart.js | CDN |
| PDF | html2pdf.js, pdf-lib | CDN |

---

## 🔑 Environment Variables

Create `backend/.env`:

```env
SECRET_KEY=your-flask-secret-key
JWT_SECRET_KEY=your-jwt-secret-key
GROQ_API_KEY=your-groq-api-key
OLLAMA_URL=http://localhost:11434/api/chat
OLLAMA_MODEL=qwen2.5:7b
```

---

## 📖 Documentation

| Document | Description |
|---|---|
| [PROJECT_PROPOSAL.md](docs/PROJECT_PROPOSAL.md) | Formal project proposal with problem statement and objectives |
| [ARCHITECTURE.md](docs/ARCHITECTURE.md) | System architecture, database schema, API map |
| [FEATURES.md](docs/FEATURES.md) | Full feature documentation with API examples |
| [STRUCTURE.md](docs/STRUCTURE.md) | Codebase structure analysis, file-level breakdown |
| [USER_GUIDE.md](docs/USER_GUIDE.md) | End-user guide for all roles |
| [QUICK_START.md](docs/QUICK_START.md) | 5-minute setup guide |
| [TESTING_GUIDE.md](docs/TESTING_GUIDE.md) | Testing instructions |
| [OLLAMA_SETUP.md](docs/OLLAMA_SETUP.md) | Local LLM setup guide |

---

## 🔒 Security Notes

> ⚠️ **Before Production Deployment**:
> - Replace all default `SECRET_KEY` and `JWT_SECRET_KEY` values
> - Change all seed user passwords in `seed.py`
> - Restrict `CORS_ORIGINS` from `["*"]` to your domain
> - Enable HTTPS via nginx reverse proxy
> - Migrate from SQLite to MySQL/PostgreSQL
> - Move `GROQ_API_KEY` and `SerpApi` key to environment variables

---

## 🤝 Contributing

This is an institutional project for Daffodil International University. For contributions or issues, contact the DIU Research & Publication Office.

---

## 📜 License

This software is property of Daffodil International University. All rights reserved. Not for redistribution without institutional approval.

---

<div align="center">
Made with ❤️ for Daffodil International University | June 2026
</div>
