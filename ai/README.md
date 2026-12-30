# DEW AI Microservice (`ai/`)

Python + FastAPI microservice called internally by `backend/` (never exposed directly to clients):
1. **NLP Device Classification (`UC-14`):** PhoBERT / MiniLM (ONNX) classifying free-text Vietnamese device descriptions with confidence threshold + manual fallback.
2. **Hazard Safety Guardrail (`UC-14`):** Deterministic keyword & safety rule filter catching swollen batteries, CRT screens, mercury, and leaks (`100%` recall target).
3. **Consultation Chatbot (`UC-15`, `UC-92`):** LLM + RAG Vector Store grounded in E-WasteX safety guidelines & recycling policies.

## Directory Layout
- `app/routers/` — FastAPI endpoints (`/classify-text`, `/chat`, `/reindex`, `/health`)
- `app/services/` — ONNX inference & RAG pipeline
- `app/guardrails/` — Hazardous component safety rules
- `app/models/` — Request/response Pydantic schemas
- `data/nlp_dataset/` — Labeled Vietnamese e-waste descriptions
- `data/rag_docs/` — Safety & recycling policy documents for RAG indexing
