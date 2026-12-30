# DEW Core Backend (`backend/`)

Node.js + Express (**Modular Monolith**) + MongoDB + Socket.io + `node-cron`.

## Directory Layout
- `src/modules/` — 10 domain modules (`routes`, `controller`, `service`, `model`):
  - `auth/` — Login, OTP registration/reset, RBAC (5 authenticated roles)
  - `catalog-pricing/` — Categories, 3-tier pricing matrix, CO₂ factors (US EPA WARM), pricing simulator
  - `orders/` — Multi-item Pickup & Drop-off orders (`1 PickupOrder – N OrderItem`)
  - `dispatch/` — K-Means clustering, OSRM/Mapbox routing, Collector field workflow
  - `warehouse/` — Intake, hardware assessment, 3-stream sorting, 2D Warehouse Map rules
  - `dispute-return/` — 48h price approval & home/hub return logistics
  - `wallet/` — Dual Cash/GP Smart Wallet, VNPay/PayOO Sandbox, Partner Vouchers
  - `outbound-b2b/` — B2B batches, QR handover, weight mismatch (>2% / >5%), CoR & Partner contracts
  - `ai-gateway/` — Internal proxy to `ai/` service, prediction logs & manual fallback kill-switch
  - `admin-reports/` — Guidelines CMS, notifications, complaints, Audit Logs & ESG Dashboard
- `src/jobs/` — 4 automated Cron jobs (`UC-101`..`UC-104`)
- `src/middlewares/` — JWT auth, RBAC guards, validation, error handler
- `src/config/` — MongoDB, Cloudinary, Nodemailer, Sandbox payment config
