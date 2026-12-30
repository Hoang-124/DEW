# E-WasteX (DEW) — E-Waste Reverse Logistics & Sorting Platform

**FPT University Da Nang — Capstone Project (`CP_SEP490`, Spring 2027)**  
**Supervisor:** MSc. Nguyễn Thị Hạnh  
**Repository:** https://github.com/Hoang-124/DEW

---

## 1. Monorepo Structure

```text
DEW/
├── web/        # React + Vite + Tailwind + HTML5 Canvas (Guest, Consumer, Warehouse Staff, B2B Partner, Admin)
├── mobile/     # React Native (Expo) — Collector (100% Mobile) & Consumer
├── backend/    # Node.js + Express (Modular Monolith) + MongoDB + Socket.io + node-cron
├── ai/         # Python + FastAPI — NLP ONNX + Safety Guardrail + Chatbot RAG
└── docs/       # Capstone specifications, 104-UC Excel matrix, 10-module guide & UML diagrams
```

## 2. Architecture Overview

- **Client–Server (`Modular Monolith` + `AI Microservice`):**
  - `web/` and `mobile/` communicate strictly with `backend/` via REST API & Socket.io.
  - `backend/` owns authentication (RBAC), 3-tier pricing & CO₂ config, 48h anti-dispute jobs, Smart Wallet & Green Points (`VNPay / PayOO Sandbox`), 2D warehouse map rules, B2B batching, and calls `ai/` internally with a manual fallback kill-switch (`UC-94`).
  - `ai/` runs isolated Python NLP classification (`PhoBERT/MiniLM ONNX` + hazard keyword guardrail) and `LLM + RAG` consultation chatbot.

## 3. Team & Ownership (5 Members)

| Member | Student ID | Role | Primary Ownership |
|---|---|---|---|
| Trần Quang Bửu Hoàng | DE180962 | Leader | Core Backend, Auth/RBAC, 3-Tier Pricing, Audit Logs, 48h Scheduler |
| Lê Thị Bảo Uyên | DE180515 | Member | Consumer Web/Mobile, Guest Portal, Smart Wallet & Green Points, Reports |
| Mai Xuân Tùng | DE180507 | Member | Warehouse Operations, 2D Warehouse Canvas Map, Outbound Batching |
| Phạm Quốc Cả | DE181033 | Member | Collector Mobile App, K-Means Clustering & Mapbox/OSRM Routing |
| Nguyễn Trần Vĩnh Khánh | DE181058 | Member | B2B Partner Portal, CoR Traceability, Python AI Service (NLP + RAG) |

## 4. Git Workflow & Commit Convention

- **Branches:**
  - `main` — stable production-ready code (release only).
  - `dev` — integration & testing branch.
  - Feature branches from `dev`: `feat/web-<name>`, `feat/mobile-<name>`, `feat/backend-<name>`, `feat/ai-<name>`, `fix/<scope>-<name>`.
- **Conventional Commits:**
  - `feat(orders): add multi-item pickup order creation`
  - `fix(wallet): enforce atomic balance deduction on withdraw`
  - `docs(report): sync 104 use cases and 10 feature modules`
