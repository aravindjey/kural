# Kural (குரல்) — Tamil/English Civic Grievance Voice Router

An autonomous **Tanglish (code-mixed Tamil/English) voice agent and civic grievance routing engine** for Tamil Nadu. A citizen calls one number, speaks naturally in Tamil, English, or Tanglish, and Kural understands the complaint, deterministically resolves the exact owning government body and department across **31 civic sectors and 37 districts**, detects electricity bill overcharges, deduplicates repeat reports into hotspots, files an SLA-tracked ticket, dispatches an SMS confirmation, and **self-evaluates its own call quality in Tamil (`KuralEval`)**.

> **Runs fully offline out of the box.** With no API keys configured, SMS notifications are logged locally and NLU/eval fall back to deterministic heuristics—so you can run the full backend, dashboard, and Tanglish text demo immediately.

![Kural Operations Dashboard](brag-output/composition/assets/shots/dashboard.png)

---

## Core Idea

**Probabilistic understanding, deterministic routing.**

- An LLM handles noisy, code-mixed Tanglish speech (*"200 units use pannen, aana bill ₹2000 vandhuchu"*, *"Enga street-la pothole, bike விழுந்துடுச்சு"*).
- Owning-body resolution is a plain, auditable lookup table (`kural/app/routing.py`) across Tamil Nadu's municipal, utility, and state agencies (GCC, CMWSSB, TNPDCL, TWAD, Town Panchayats, Rural Development, CM Helpline 1100 fallback)—so Kural never hallucinates which office owns a complaint.

---

## Key Capabilities

| Capability | Module | What it does |
| --- | --- | --- |
| **Tanglish NLU** | `kural/app/nlu.py` | Classifies code-mixed Tamil/English complaints into `{sector, locality, region, severity}` (LLM with offline heuristic fallback). |
| **Deterministic Routing** | `kural/app/routing.py` | Normalizes free-text sectors and resolves **31 sectors × city × region → owning body, department, cadre, channel, and SLA days** (unmapped issues fall back to CM Helpline 1100). |
| **Bill Anomaly Detection** | `kural/app/billing.py` | Calculates expected Tamil Nadu domestic electricity tariffs vs. charged amount, flags over-charges, and marks disputes for CGRF appeal. |
| **Dedup & Hotspot Clustering** | `kural/app/service.py` + `db.py` | Merges repeat reports for the same issue and locality into one ticket, tracks reporter counts, and flags areas with `≥ 3` reporters as hotspots. |
| **SLA & Tiered Escalation** | `kural/app/sla.py` | Computes business-day SLA due dates and tiered escalation levels (`ward → zonal → regional → commissioner`), with hotspots jumping an escalation rung. |
| **Dispatch & SMS** | `kural/app/dispatch.py` + `sms.py` | Logs office dispatch reports and sends citizen confirmation SMS via Plivo (or logs locally when Plivo credentials are omitted). |
| **KuralEval (Vernacular QA)** | `kural/app/eval.py` | Scores post-call transcripts on ASR quality, code-switching, language match, task completion, and self-repair. |
| **Live Ops Dashboard** | `kural/web/index.html` | Self-contained Tailwind SPA served directly at `/` with a Tamil Nadu district map, live tickets, SLA countdowns, routing breakdown, hotspot alerts, over-charge badges, KuralEval panel, and inline complaint submission. |

---

## Architecture

```text
 ┌───────────┐   phone call (Tamil / English / Tanglish)
 │  CITIZEN  │─────────────────────────────────┐
 └───────────┘                                 ▼
                                   ┌──────────────────────────────┐
                                   │  BOLNA (hosted voice agent)  │
                                   │  Sarvam / Soniox ASR ─► LLM  │
                                   │  ─► Cartesia / Sarvam TTS    │
                                   └───────────┬──────────────────┘
                   tool calls: /file,          │  post-call: /call-webhook
                   /area-status, /ticket-status│
                                               ▼
                           ┌──────────────────────────────────────┐
                           │  KURAL BRAIN (FastAPI)               │
                           │  normalize → classify → RESOLVE      │
                           │  owning body (31 sectors × region)   │
                           │  → billing anomaly → dedup-merge     │
                           │  → ticket + SLA → dispatch + SMS     │
                           │  → KuralEval (per-call scorecard)    │
                           └───────────┬───────────────┬──────────┘
                                       │               │
                                 SQLite DB        Plivo SMS
                                       │
                                       ▼
                           ┌──────────────────────────┐
                           │  DASHBOARD (served at /) │
                           │  Tailwind SPA + TN Map   │
                           └──────────────────────────┘
```

---

## Quickstart (Local / Offline Demo Mode)

No telephony account or API keys required.

```bash
git clone https://github.com/aravindjey/kural.git
cd kural/kural

python3 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt

# Optional: seed sample tickets, a hotspot, and KuralEval rows
python scripts/seed.py

# Start FastAPI brain + ops dashboard at http://localhost:8000
uvicorn app.main:app --reload
```

Open `http://localhost:8000` in your browser to view the dashboard. In a second terminal, test Tanglish complaints against the API:

```bash
python scripts/demo_call.py
python scripts/demo_call.py "Enga street-la pothole, bike விழுந்துடுச்சு"
```

### Run Tests

```bash
cd kural
pytest
```

Covers deterministic routing, sector coverage, billing over-charge calculation, deduplication/hotspot merging, SLA escalation, KuralEval scoring, and agent autonomy endpoints.

---

## Configuration

Copy `kural/.env.example` to `kural/.env`. Every variable is optional:

| Variable | Purpose | Default / Fallback |
| --- | --- | --- |
| `LLM_API_KEY` | API key for any OpenAI-compatible provider (OpenAI, Groq, Gemini, Sarvam) | Heuristic NLU & eval |
| `LLM_BASE_URL` | Custom OpenAI-compatible base URL | OpenAI default |
| `LLM_MODEL` | Model identifier (e.g. `gpt-4o-mini`, `llama-3.3-70b-versatile`) | `gpt-4o-mini` |
| `PLIVO_AUTH_ID` | Plivo Auth ID for citizen confirmation SMS | Logged locally |
| `PLIVO_AUTH_TOKEN` | Plivo Auth Token | Logged locally |
| `PLIVO_SRC_NUMBER` | Plivo sender phone number | Logged locally |
| `KURAL_DB` | SQLite database file path | `kural.db` |

---

## Live Voice Setup & Deployment

### Deploy the Backend (Render or Docker)

- **Render Blueprint:** This repository includes [`render.yaml`](render.yaml) targeting `rootDir: kural`. On Render, select **New → Blueprint**, connect `aravindjey/kural`, and set the secret environment variables (`LLM_*`, `PLIVO_*`).
- **Docker:**
  ```bash
  cd kural
  docker build -t kural-brain .
  docker run -p 8000:8000 --env-file .env kural-brain
  ```

### Wire the Bolna Voice Agent

1. In **Bolna Agent Studio**, create an agent using the system prompt in [`kural/agent/system_prompt.md`](kural/agent/system_prompt.md) and tool definitions in [`kural/agent/bolna_agent.json`](kural/agent/bolna_agent.json).
2. Configure ASR (`Sarvam` / `Soniox`), TTS (`Cartesia Sonic-3` or `Sarvam Bulbul`), LLM, and telephony (`Plivo`).
3. Point custom tools to your deployed backend:
   - `file_grievance` → `https://<your-host>/file` (or `POST /v1/grievance` / `POST /grievance`)
   - `area_status` → `https://<your-host>/area-status`
   - `ticket_status` → `https://<your-host>/ticket-status/{ticket_id}`
4. Set the post-call webhook to `https://<your-host>/call-webhook` so `KuralEval` scores every completed call.

See [`docs/architecture/03-go-live.md`](docs/architecture/03-go-live.md) and [`docs/architecture/04-bolna-wiring.md`](docs/architecture/04-bolna-wiring.md) for step-by-step instructions.

---

## API Reference

| Method & Endpoint | Description |
| --- | --- |
| `GET /` | Serves the live Tailwind operations dashboard (`web/index.html`). |
| `GET /health` | Health check (`{"ok": true, "service": "kural-brain"}`). |
| `POST /intake` | Text demo mode: classify raw Tanglish text and file a ticket. |
| `POST /grievance` | Structured grievance filing contract for voice agents. |
| `POST /v1/grievance` | PII-safe flat JSON grievance endpoint for Bolna custom tasks. |
| `GET / POST /file` | Flat-parameter grievance endpoint supporting optional electricity billing fields (`units`, `charged`, `expected`). |
| `GET /area-status` | Checks existing open reports and hotspot status for a locality + sector. |
| `GET /ticket-status/{ticket_id}` | Returning-caller ticket lookup with spoken Tanglish status response. |
| `GET /ticket/{ticket_id}` | Full ticket details, reporter list, and escalation rung. |
| `POST /ticket/{ticket_id}/resolve` | Marks a ticket as resolved. |
| `POST /call-webhook` | Bolna post-call webhook; stores transcript and computes `KuralEval` scores. |
| `GET /api/tickets` | Lists all tickets for the dashboard. |
| `GET /api/stats` | Aggregate metrics (by sector, owning body, hotspots, SLA status). |
| `GET /api/escalations` | Lists breached-open tickets with current escalation tiers. |
| `GET /api/evals` | Lists `KuralEval` call-quality scorecards. |

---

## Repository Layout

```text
.
├── README.md                  # Project overview (this file)
├── render.yaml                # Render Blueprint deployment config
├── BUILD_PLAN.md              # Original 48-hour build plan
├── kural/                     # Application source code
│   ├── app/                   # FastAPI backend (main, routing, nlu, billing, sla, service, eval, dispatch, sms, db, llm, models)
│   ├── web/                   # Tailwind dashboard (index.html) & TN district SVG geometry (tn_districts.json)
│   ├── agent/                 # Bolna agent config (bolna_agent.json) & Tanglish system prompt (system_prompt.md)
│   ├── scripts/               # Seed data (seed.py) & CLI text demo (demo_call.py)
│   ├── tests/                 # Pytest suite (test_kural.py)
│   ├── Dockerfile             # Container image definition
│   ├── Procfile               # Process start command
│   ├── requirements.txt       # Python dependencies
│   └── .env.example           # Optional environment variables template
├── docs/
│   ├── architecture/          # System design, stack decisions, go-live, Bolna wiring, end-to-end pipeline
│   ├── research/              # Tamil Nadu civic service trees, municipal feasibility & R&D dossiers
│   ├── PITCH.md               # Pitch playbook
│   ├── PROJECT-PLAN.md        # Project roadmap & milestones
│   └── review-dashboard.html  # Standalone review view
└── brag-output/               # Demo videos, explainers, and media compositions
```

---

## Documentation

- [End-to-End Pipeline & Workflow](docs/architecture/05-end-to-end-pipeline.md)
- [System Design](docs/architecture/01-kural-system-design.md)
- [Tech Stack Decisions](docs/architecture/02-tech-stack-decision.md)
- [Go-Live Checklist](docs/architecture/03-go-live.md)
- [Bolna Agent Wiring Guide](docs/architecture/04-bolna-wiring.md)
- [Pitch Playbook](docs/PITCH.md)
