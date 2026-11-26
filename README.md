# CareBridge

**A structured nurse handoff and patient status system for hospital wards.**

Nursing shift handoffs are usually verbal and leave no record. CareBridge turns them into one: nurses log patient status through the shift, hand each patient to a named colleague, and that colleague has to **Accept**, **Decline** or **Report an issue** before care changes hands. Every step is timestamped, so handoffs are auditable and measurable.

> UCS503 Software Engineering Lab project · Group 3Q24 · Thapar Institute of Engineering and Technology

---

## Features

**Nurse**
- See only your own admitted patients, with notes split into **Details**, **Major Decisions** and a full **Log**
- Add notes by typing or by **voice** (English or Hindi); the transcript is always reviewed before it's saved
- Hand off patients at the end of a shift with an **AI-drafted summary** you can edit, sent to a named nurse
- Accept, decline (with a reason) or report an issue on incoming handoffs
- **Alert the patient's doctor** with a short message
- Shift starts when you sign in; **End shift** is only allowed once your patients are handed off, and signs you out

**Doctor**
- See your patients, with those that have open alerts first
- Read each patient's full log across every nurse and shift
- Receive and acknowledge nurse alerts

**Administrator**
- Create nurse and doctor logins, deactivate and reactivate accounts
- **Admit** patients, assign their nurse and doctor, and **discharge** them (discharged patients stay in a history tab)
- See which nurses are **on shift** and which are off
- Handoff metrics: **time-to-acknowledgement** and **clean-accept rate**

## Architecture

```
 React + Tauri client  ──HTTPS + JWT──▶  FastAPI service  ──▶  Supabase (PostgreSQL + Auth)
                                               │
                                               └──▶  Groq (Whisper STT, LLM) · Sarvam (Hindi STT)
```

- The **client** holds no business logic and only talks to Supabase to sign in.
- The **FastAPI** service owns every rule, verifies the Supabase JWT on each request, and is the only component that reads or writes data.
- **PostgreSQL** enforces the key rules as constraints (no self-handoff, a reason for decline, one pending handoff per patient, one active shift per nurse) with Row Level Security as a second layer.

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | React 19, TypeScript, Vite, Tailwind CSS v4, Framer Motion, Tauri v2 |
| Backend | Python 3.13, FastAPI, Uvicorn, Pydantic v2 |
| Database & auth | Supabase — PostgreSQL 17 with RLS, Supabase Auth |
| AI | Groq (Whisper transcription, LLM for corrections and summaries), Sarvam AI (Hindi) |
| Tests | pytest + FastAPI TestClient |

## Repository layout

```
backend/     FastAPI service — routes/, services/, tests/
frontend/    React app and Tauri shell — src/, src-tauri/
journals/    Weekly journals for each team member
report/      final/ end-semester report · srs/ · proposal/ · midsem/
```

## Getting started

You need **Python 3.13**, **Node 20+** and a **Supabase** project. Groq and Sarvam keys are optional; without them voice notes and AI summaries are turned off, and everything else works.

### 1. Backend

```bash
cd backend
python -m venv venv
venv\Scripts\activate            # macOS / Linux: source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env             # then fill in the values
uvicorn main:app --reload --port 8000
```

Check it's running: <http://localhost:8000/health>. API docs: <http://localhost:8000/docs>.

| Variable | Needed | What it is |
|---|---|---|
| `SUPABASE_URL` | yes | Your Supabase project URL |
| `SUPABASE_SECRET_KEY` | yes | The **secret** (service role) key — never put this in the frontend |
| `GROQ_API_KEY` | no | English transcription, autocorrect and handoff summaries |
| `SARVAM_API_KEY` | no | Hindi transcription |
| `ALLOWED_ORIGINS` | no | Extra CORS origins (localhost, Tauri and `*.vercel.app` are allowed by default) |

### 2. Frontend

```bash
cd frontend
npm install
cp .env.example .env             # then fill in the values
npm run dev                      # http://localhost:1420
```

| Variable | What it is |
|---|---|
| `VITE_API_BASE_URL` | Backend URL, e.g. `http://localhost:8000` |
| `VITE_SUPABASE_URL` | Your Supabase project URL |
| `VITE_SUPABASE_PUBLISHABLE_KEY` | The **publishable** key (safe in the browser) |

To run it as a desktop app instead: `npm run tauri dev`.

### 3. Accounts

Staff sign in with email and password through Supabase Auth. Each login needs a matching row in the `staff` table with a role of `nurse`, `doctor` or `admin`. Create the first administrator in Supabase, then use the admin screen to add everyone else.

## Running the tests

```bash
cd backend
venv\Scripts\activate
python -m pytest tests -q
```

104 route tests cover the handoff state machine, note recording, voice, AI fallbacks, doctor alerts and the admin rules. `npm run build` in `frontend/` type-checks the whole client.

## Deployment

The frontend is a static build and deploys to Vercel from `frontend/` (`vercel.json` is included). The backend can run on any Python host; for a quick demo it can run locally behind an HTTPS tunnel:

```bash
cloudflared tunnel --url http://127.0.0.1:8000
```

Then build the frontend with `VITE_API_BASE_URL` set to the tunnel URL.

## Documentation

- [Final report](report/final/CareBridge_Final_Report.docx) — analysis, design (UML, DFDs), implementation and testing
- [Software Requirements Specification](report/srs/CareBridge_SRS.pdf)
- [Project proposal](report/proposal/project_proposal.pdf)
- [Mid-semester report](report/midsem/CareBridge_Midsem_Report.pdf)

## Team

| Name | Roll No. | Area |
|---|---|---|
| Arnav Sharma | 1024170251 | Authentication, frontend integration, voice notes, admin screens, deployment |
| Dhruv Dwivedi | 1024170243 | API routes: patients, shifts, notes, handoffs, alerts, doctor, admin |
| Pratham Nandwani | 1024170238 | Database schema and rules, data layer, AI autocorrect and summaries |
| Jalaj Poonia | 1024170225 | Visual design system and UI components |

Submitted to **Anushka Choudhary**, Computer Science and Engineering Department, TIET Patiala.
