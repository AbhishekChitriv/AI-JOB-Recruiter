# AI-JOB-Recruiter (JobJugad)

An end-to-end AI-powered interview and career assessment platform built with **FastAPI**. It guides candidates through a linear, server-guarded hiring pipeline—from resume/JD analysis to aptitude, coding, conversational AI interviews, and a final performance report.

---

## Workflow Pipeline

```text
/dashboard  ─▶  /setup  ─▶  /interview  ─▶  /coding  ─▶  /ai-interview  ─▶  /performance
```

1. **Dashboard (`/dashboard`)** — Session launcher and interview recording/history viewer.
2. **Resume & JD Setup (`/setup`)** — Extracts text from PDF/DOCX/TXT resumes, builds a structured candidate profile, and analyzes job description alignment.
3. **Aptitude & Reasoning (`/interview`)** — 20-question quantitative and logical reasoning assessment (10 + 10 MCQs) with live transcript WebSocket support.
4. **Coding Round (`/coding`)** — 5-question, resume-tailored coding assessment with role-based language plans, Python execution support, and AI evaluation.
5. **AI Interview (`/ai-interview`)** — Conversational AI interview ("Eliora") with resume-grounded questions, per-answer scoring, and optional speech synthesis (`edge-tts`).
6. **Performance Report (`/performance`)** — Aggregated scoring summary, LLM executive debrief, and downloadable PDF/HTML report.

Stage progression is enforced server-side via session cookies (`jj_session`), automatically redirecting users back if a prior stage is incomplete.

---

## Tech Stack

- **Backend:** Python 3.12, FastAPI, Uvicorn, Pydantic
- **Frontend:** Vanilla HTML, CSS, JavaScript (served by FastAPI with an injected workflow navigation shell)
- **LLM Providers:** Groq (default), OpenAI, Google Gemini, Anthropic (unified HTTP switcher in `llm_factory.py`)
- **Document & Media Processing:** `pypdf`, `python-docx`, `edge-tts`, `reportlab`
- **Optional Persistence:** Redis (`REDIS_URL`) and MongoDB (`MONGO_URI`), with automatic in-memory / local fallback

---

## Repository Structure

```text
AI-JOB-Recruiter/
├── main.py                        # Root ASGI entrypoint (FastAPI app)
├── jobjugad.py                    # Alternate root ASGI entrypoint
├── requirements.txt               # Root Python dependencies
├── run_jobjugad_ngrok.bat         # Windows launcher with ngrok
├── Jobjugad Agent/
│   └── jobjugad/                  # Unified FastAPI platform
│       ├── jobjugad.py            # Main orchestrator, page guards & static mounts
│       ├── config.py              # Environment config & storage path resolution
│       ├── llm_factory.py         # Multi-provider LLM client
│       ├── session_manager.py     # Stage state machine & Redis/memory backend
│       ├── routers/               # API routers per stage
│       ├── modules/               # Core aptitude, coding & AI interview logic
│       ├── frontend/              # Stage UIs and shared workflow shell
│       └── .env.example           # Environment variable template
├── Coding_Round_Standalone/       # Standalone coding round module
└── phase 1.1/                     # Standalone Eliora AI interview phase
```

---

## Local Setup

### 1. Clone the repository
```bash
git clone https://github.com/AbhishekChitriv/AI-JOB-Recruiter.git
cd AI-JOB-Recruiter
```

### 2. Create a virtual environment & install dependencies
```bash
python -m venv .venv
# Windows:
.venv\Scripts\activate
# macOS / Linux:
# source .venv/bin/activate

pip install -r requirements.txt
```

### 3. Configure environment variables
Copy the example file into `Jobjugad Agent/jobjugad/.env` and add your API key(s):
```bash
# Windows
copy "Jobjugad Agent\jobjugad\.env.example" "Jobjugad Agent\jobjugad\.env"
```

Minimum configuration (using Groq):
```env
LLM_PROVIDER=groq
GROQ_API_KEY=your_groq_api_key
CORS_ORIGINS=*
```

### 4. Run the application
```bash
python main.py
```
Open `http://127.0.0.1:8000` in your browser.
- API docs: `http://127.0.0.1:8000/docs`
- Health check: `http://127.0.0.1:8000/healthz`

---

## Environment Variables

| Variable | Default | Description |
| --- | --- | --- |
| `LLM_PROVIDER` | `groq` | Active LLM provider (`groq`, `openai`, `gemini`, `anthropic`) |
| `GROQ_API_KEY` | — | Groq API key |
| `OPENAI_API_KEY` | — | OpenAI API key |
| `GEMINI_API_KEY` | — | Google Gemini API key |
| `ANTHROPIC_API_KEY` | — | Anthropic API key |
| `CORS_ORIGINS` | `*` | Comma-separated allowed CORS origins |
| `REDIS_URL` | — | Optional Redis URL for multi-worker / serverless session persistence |
| `MONGO_URI` | — | Optional MongoDB connection string |
| `MONGO_DB` | `jobjugad` | MongoDB database name |
| `LLM_TIMEOUT` | `45` | LLM HTTP request timeout in seconds |
| `SESSION_TTL` | `43200` | Session expiration time in seconds (12 hours) |

---

## Deploying to Vercel

1. Import the GitHub repository in Vercel.
2. **Application / Framework Preset:** Select **FastAPI** (or **Other** — Vercel detects `main.py` and `requirements.txt` automatically).
3. **Build & Output Settings:** Keep defaults (`Build Command: None`, `Output Directory: N/A`, `Install Command: pip install -r requirements.txt`).
4. **Environment Variables:** Add `LLM_PROVIDER` and your API key(s) in Vercel Project Settings. Add `REDIS_URL` if you want sessions to persist across serverless invocations.
