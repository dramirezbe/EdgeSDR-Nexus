# EdgeSDR-Nexus — Agent Context

## Project Type
Monorepo for a regulatory spectrum monitoring platform.

## Sections (see scaffold/)

| Section | Stack | Purpose |
|---------|-------|---------|
| frontend | React 19 + Vite + TypeScript | Operator dashboard SPA |
| backend | Node.js + Express + PostgreSQL | REST API + WebSocket |
| postprocesamiento | Python 3.11 + Flask | Spectral analysis microservice |
| edge | C99 + Python 3.11 (Raspberry Pi 5) | RF sensor engine |
| infra | Docker Compose + nginx | Deployment orchestration |

## Agent Entry Points
- **Root:** `AGENTS.md` — exploration protocol + repo map
- **Edge node:** `Edge-Node/AGENTS.md` — edge-specific docs
- **Scaffold:** `scaffold/INDEX.md` — structured navigation

## Critical Constraints
- CORS wide open on backend (any origin)
- Sensor-facing endpoints have NO auth by design
- Hardcoded JWT_SECRET fallback exists
- No TLS/SSL in current deployment
- Manual deployment only (no CI/CD)

## Data Flow
Sensors (Pi 5) → Backend API → PostgreSQL
Frontend ← Backend REST + WebSocket
Backend → Python microservice (compliance analysis)
