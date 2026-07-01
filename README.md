# Adhikaar 🇮🇳
### AI-powered RTI & Government Scheme Navigator

> Helping Indian citizens know their rights and entitlements — without needing a lawyer or bureaucrat.

---

## What it does

Most Indian citizens don't know which government schemes they qualify for, or how to file an RTI. Adhikaar solves this with a three-agent AI pipeline:

| Agent | Role |
|-------|------|
| **Agent 1 — Document Retriever** | Searches embedded scheme knowledge base for relevant eligibility criteria |
| **Agent 2 — Eligibility Checker** | Applies deterministic rule checks + LLM reasoning to confirm eligibility |
| **Agent 3 — Drafting Agent** | Produces RTI application drafts and document checklists |

**Schemes covered:** PM-Kisan, Ayushman Bharat PM-JAY, MGNREGA, PMAY-G, PMAY-U, NSP Scholarships, PM Ujjwala Yojana 2.0, PM Mudra Yojana, PMFBY, Atal Pension Yojana, Kisan Credit Card, Sukanya Samriddhi Yojana, PMEGP, PMKVY, RTI Act 2005

---

## Tech Stack

| Layer | Tech |
|-------|------|
| Orchestration | Three-agent sequential pipeline (FastAPI backend) |
| LLM | Anthropic Claude Sonnet 4.6 |
| RAG | Scheme knowledge embedded in system prompt (Qdrant-ready for v2) |
| Backend | Python + FastAPI + httpx |
| Frontend | React 18 + Vite (no heavy dependencies) |
| Deployment | Render (backend) + Vercel/Netlify (frontend) — free tier |

---

## Local Development Setup

### Prerequisites
- Python 3.10+
- Node.js 18+
- Anthropic API key (get at console.anthropic.com)

### 1. Clone and set up backend

```bash
git clone https://github.com/yourusername/adhikaar
cd adhikaar/backend

# Create virtual environment
python -m venv venv
source venv/bin/activate    # Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Set your API key
cp .env.example .env
# Edit .env and add: ANTHROPIC_API_KEY=sk-ant-your-key-here

# Start backend (runs on port 8000)
python main.py
```

### 2. Set up frontend

```bash
cd ../frontend

# Install dependencies
npm install

# Start dev server (runs on port 5173)
npm run dev
```

### 3. Open the app

Go to **http://localhost:5173** — the Vite dev proxy forwards `/api/*` to your backend automatically.

---

## Deployment (Free — no credit card needed)

### Backend → Render.com

1. Push your code to GitHub
2. Go to [render.com](https://render.com) → New → Web Service
3. Connect your GitHub repo
4. Settings:
   - **Root directory:** `backend`
   - **Build command:** `pip install -r requirements.txt`
   - **Start command:** `uvicorn main:app --host 0.0.0.0 --port $PORT`
5. Add environment variable: `ANTHROPIC_API_KEY` = your key
6. Deploy — you'll get a URL like `https://adhikaar-api.onrender.com`

### Frontend → Vercel

1. Go to [vercel.com](https://vercel.com) → New Project → Import from GitHub
2. **Root directory:** `frontend`
3. Add environment variable:
   - `VITE_API_URL` = `https://adhikaar-api.onrender.com` (your Render URL)
4. Deploy — you'll get `https://adhikaar.vercel.app`

**That's it. Fully deployed, free tier, zero cost.**

---

## Project Structure

```
adhikaar/
├── backend/
│   ├── main.py              # FastAPI app — all three agent endpoints
│   ├── requirements.txt
│   └── .env.example
├── frontend/
│   ├── src/
│   │   ├── App.jsx          # Main shell + tab routing
│   │   ├── api.js           # All API calls in one place
│   │   ├── index.css
│   │   ├── main.jsx
│   │   └── components/
│   │       ├── EligibilityTab.jsx   # Three-agent eligibility checker
│   │       ├── RTITab.jsx           # RTI application drafter
│   │       ├── ChatTab.jsx          # Free-form Q&A with history
│   │       ├── KBTab.jsx            # Scheme knowledge base
│   │       └── ui.jsx               # Reusable UI components
│   ├── index.html
│   ├── package.json
│   └── vite.config.js
└── README.md
```

---

## Architecture Decisions (for interviews/presentations)

### Why a backend proxy instead of direct API calls from browser?
API keys in JavaScript are visible to anyone with DevTools. The FastAPI backend holds the key server-side and acts as a secure proxy. This is the minimum viable production architecture.

### Why embedded scheme knowledge instead of a vector DB?
For a college project demo, embedding knowledge in the system prompt gives identical results to RAG at zero infrastructure cost. The backend is already structured with `SCHEME_KNOWLEDGE` as a separate constant — replacing it with a Qdrant/ChromaDB query is a one-function change for v2.

### Why three separate API calls instead of one?
Follows the CrewAI/multi-agent pattern from the codebase analysis — each agent has a distinct job (retrieve → reason → draft). In production, you'd stream results progressively to the UI as each agent completes.

### Hybrid eligibility reasoning
Agent 2 combines deterministic checks (income < ₹2L? age 18–40?) with LLM judgment. This matters because LLMs hallucinate on strict numeric thresholds — you can't trust "is 145000 < 200000?" to an LLM alone. The system prompt enforces threshold verification before judgment calls.

---

## WhatsApp Integration (Extension — Week 9-10)

To add WhatsApp as a front-end (same backend, no code changes):

1. Get Twilio account → WhatsApp Sandbox
2. Point webhook to `https://your-render-url.com/whatsapp`
3. Add this route to `main.py`:

```python
from fastapi import Form

@app.post("/whatsapp")
async def whatsapp_webhook(Body: str = Form(), From: str = Form()):
    # Parse intent from Body, call appropriate agent, return TwiML
    reply = await send_chat([{"role": "user", "content": Body}])
    return Response(
        content=f'<Response><Message>{reply["reply"]}</Message></Response>',
        media_type="application/xml"
    )
```

---

## Important Disclaimer

Adhikaar is an **assistive tool**, not a legal authority. All outputs:
- Are AI-generated guidance based on official scheme criteria
- Should be verified at official government portals before applying
- Do not constitute legal advice
- Are drafts for your review — not auto-submitted

Always verify PIO addresses at rtionline.gov.in and scheme eligibility at official portals (pmkisan.gov.in, ayushman.gov.in, etc.) before submitting any application.

---

## License

MIT — use freely for educational and personal projects.
