# AutoCare AI — Smart Vehicle Service Assistant

A training-ready AI assistant for an automotive service center, built with Python, FastAPI, SQLAlchemy and SQLite. It combines document-grounded Q&A (RAG-style retrieval), service search, vehicle records and appointment booking tools.

## What is included
- Arabic/English chat API with evidence snippets from uploaded workshop documents.
- Document ingestion for PDF, TXT and Markdown with chunking and duplicate detection.
- Hybrid-ready retrieval interface: lightweight lexical baseline included; optional sentence-transformer embeddings documented as an extension.
- Service catalogue and vehicle registration.
- Appointment availability and booking with idempotency-key protection.
- Assistant tool routing for service lookup and appointment booking.
- Optional OpenAI-compatible LLM integration; local evidence-based fallback works without a key.
- Swagger UI at `/docs`, tests, sample knowledge base and Docker support.

## Run locally
```bash
python -m venv .venv
# Windows PowerShell:
.venv\Scripts\Activate.ps1
# macOS/Linux:
# source .venv/bin/activate
pip install -r requirements.txt
copy .env.example .env
uvicorn app.main:app --reload
```
Open `http://127.0.0.1:8000/docs`.

## Optional LLM
Set `LLM_PROVIDER=openai`, `OPENAI_API_KEY`, and `OPENAI_MODEL` in `.env`.
For an OpenAI-compatible endpoint, set `LLM_BASE_URL` and `LLM_API_KEY`.
Never commit `.env` or real customer data.

## Main endpoints
- `GET /health`
- `GET /services`
- `POST /vehicles`
- `GET /vehicles`
- `GET /appointments/slots`
- `POST /appointments`
- `GET /appointments/{id}`
- `DELETE /appointments/{id}`
- `POST /documents`
- `GET /documents`
- `DELETE /documents/{id}`
- `POST /search`
- `POST /chat`

## Example chat
```json
{
  "message": "عايز أحجز تغيير زيت يوم الخميس",
  "conversation_id": "demo-session"
}
```

## Project structure
```text
app/
  api/routes.py
  core/config.py
  db/database.py
  db/models.py
  services/assistant.py
  services/booking.py
  services/documents.py
  services/retrieval.py
  services/llm.py
  services/tools.py
  schemas.py
  main.py
data/knowledge_base.md
tests/
```

## Safety and scope
This is a student demo, not a certified vehicle diagnostic system. The assistant must not guide users through hazardous repairs, high-voltage systems, lifting a vehicle, fuel-system work, or disabling safety equipment. For warning lights, braking, steering, smoke, fuel smell or other safety-critical issues, it should recommend stopping in a safe place and contacting a qualified technician or roadside assistance. Estimates and sample slots are fictional.
