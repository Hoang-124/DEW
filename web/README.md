# DEW Web App (`web/`)

React + Vite + Tailwind CSS + HTML5 Canvas application serving:
- **Guest** & **Consumer** (Web portal)
- **Warehouse Staff** (Inbound check-in, hardware assessment, 2D Warehouse Canvas Map, B2B outbound batching)
- **B2B Partner** (Incoming batches, QR receipt verification, CoR upload)
- **System Admin** (Dispatch clustering, 3-tier pricing & CO₂ config, partner contracts, AI kill-switch, reports)

## Directory Layout
- `src/pages/{public,consumer,warehouse,partner,admin}/` — Role-scoped screens
- `src/components/` — Shared UI components & HTML5 Canvas warehouse map
- `src/services/` — Axios API client & Socket.io hooks
