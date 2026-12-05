# PostmortemAI — AI-Assisted Kubernetes Incident Analysis & Reliability Prototype

> **Status:** `Prototype` — Codebase implemented across backend, edge agent, Kubernetes/Helm manifests, chaos scripts, and React dashboard; live multi-tenant runtime and scheduled chaos CI are **not** independently verified in this review (inspected commit `cc91dee4e4`, `2026-05-02`).

PostmortemAI is an AI-assisted Kubernetes observability and incident analysis prototype. It receives Prometheus Alertmanager webhooks, gathers metric and log context (or edge-agent telemetry), queries OpenCost allocation data (with a simulated fallback), and calls Anthropic's Claude API to generate structured JSON postmortem reports with suggested Kubernetes YAML fixes.

---

## Problem Statement

During Kubernetes incidents, on-call engineers spend critical time manually correlating Alertmanager payloads, Prometheus resource metrics, Loki log streams, and namespace cost data before identifying root cause and remediation steps. PostmortemAI explores automating that correlation into a single webhook-driven analysis workflow paired with chaos resilience scoring and namespace FinOps visibility.

---

## Implemented Features vs. Planned / Unverified

| Area | Implemented in Repository | Planned / Simulated / Unverified |
| :--- | :--- | :--- |
| **FastAPI Incident Service** | `service/main.py`, `service/core/prometheus_client.py`, `service/core/loki_client.py`, `service/core/report_writer.py`, `slowapi` rate limiting | Runtime execution against live Prometheus, Loki, and PostgreSQL not verified in this review |
| **AI Postmortem Engine** | `service/core/ai_analyzer.py` (`AIAnalyzer` using `anthropic` SDK and `ANTHROPIC_API_KEY`, defaulting to `claude-3-5-sonnet-20241022`) | `service/.env.example` lists `NVIDIA_API_KEY` / `NVIDIA_MODEL` while `ai_analyzer.py` uses Anthropic; NVIDIA endpoint path is not active |
| **Multi-Tenant Storage** | `service/core/db.py` (SQLAlchemy schema for `users`, `tenants`, `api_keys`, `clusters`, `chaos_experiments`, `ai_reports`, `cost_reports`, defaulting to SQLite `/tmp/postmortem_ai.db` unless `DATABASE_URL` is set) | Production PostgreSQL deployment and tenant isolation under load not verified |
| **Auth & API Key Checks** | `service/auth.py` (`validate_api_key` via `X-API-Key` header; `get_current_user` JWT decode) | Full Clerk JWKS (`RS256`) verification and production auth hardening pending |
| **Edge SRE Agent** | `agent/agent.py` (uses `psutil` for CPU/memory metrics and posts heartbeats/metrics/logs to `/agent/*`) + `helm/sre-agent/` | Log collection in `agent/agent.py` generates **simulated** log lines rather than tailing real cluster pods or Loki |
| **FinOps Cost Engine** | `cost/cost_engine.py` (queries OpenCost `/allocation/compute` and writes to DB) | Falls back to randomized simulated namespace cost data when OpenCost is unreachable |
| **Chaos & SLO Monitoring** | `chaos/pod-delete-experiment.yaml`, `chaos/random-pod-kill.sh`, `monitoring/slo_checker.py`, `scripts/install_litmus.sh` | `.github/workflows/chaos-test.yaml` failed across 61 scheduled runs (LitmusChaos CRDs are not installed in a blank Kind cluster) and is disabled |
| **Frontend Dashboard** | `frontend/src/App.jsx` (React + Vite + Tailwind + Recharts + `@clerk/react`) | Live Vercel/Render SaaS deployment and MTTR savings are not independently verified |

---

## Architecture

The following diagram reflects the implemented code paths in the inspected repository. Dashed lines indicate optional, simulated-fallback, or unverified integrations.

```mermaid
flowchart LR
  AM["Alertmanager Webhook"] --> API["FastAPI Service (service/main.py)"]
  P["Prometheus Metrics"] --> API
  L["Loki Logs"] --> API
  AG["Edge SRE Agent (agent/agent.py: psutil + simulated logs)"] -->|"X-API-Key"| API
  OC["OpenCost API (or simulated fallback)"] -.-> CE["Cost Engine (cost/cost_engine.py)"]
  CE --> DB["SQLAlchemy DB (SQLite /tmp/postmortem_ai.db or DATABASE_URL)"]
  API --> DB
  API --> AI["Anthropic Claude API (service/core/ai_analyzer.py)"]
  UI["React Dashboard (frontend/ + @clerk/react)"] --> API
  SLO["SLO Checker (monitoring/slo_checker.py)"] -.->|"Synthetic /alert webhook"| API
```

---

## Technology Stack

- **Backend & Agent:** Python, FastAPI (`0.111.0`), Uvicorn, SQLAlchemy (`2.0.30`), `anthropic` (`0.28.1`), `python-jose`, `slowapi`, `httpx`, `psutil`
- **Frontend:** React (`18.2`), Vite (`5.2`), Tailwind CSS (`3.4`), Recharts (`2.12`), `@clerk/react` (`6.5`), Axios, Lucide icons
- **Kubernetes & Observability:** Kind, Kubernetes manifests (`k8s/`), Helm chart (`helm/sre-agent/`), `kube-prometheus-stack`, `loki-stack`, OpenCost, LitmusChaos (manifests in `chaos/`)

---

## Repository Structure

```text
PostmortemAI-AI-Powered-Site-Reliability-Platform/
├── .github/workflows/
│   └── chaos-test.yaml          # Scheduled/manual Kind + Litmus chaos workflow (currently disabled)
├── agent/
│   ├── Dockerfile
│   ├── agent.py                 # Heartbeat, psutil metrics, and simulated log forwarder
│   └── requirements.txt
├── app/                         # Demo Node.js target app ("demo-broken-app")
├── chaos/
│   ├── pod-delete-experiment.yaml
│   └── random-pod-kill.sh
├── cost/
│   └── cost_engine.py           # OpenCost poller with simulated fallback
├── frontend/                    # React + Vite + Clerk dashboard
├── helm/sre-agent/              # Helm chart for the edge SRE agent
├── k8s/
│   ├── app/deployment.yaml
│   ├── monitoring/              # Prometheus alert rules & Alertmanager webhook config
│   └── service/deployment.yaml
├── monitoring/
│   └── slo_checker.py           # Queries Prometheus for `up{app="demo-broken-app"} == 0`
├── scripts/
│   ├── install_litmus.sh
│   ├── setup.sh                 # Provisions local 3-node Kind cluster + monitoring + OpenCost + app
│   └── trigger-incident.sh
└── service/
    ├── .env.example             # Local env template (see Configuration discrepancy below)
    ├── Dockerfile
    ├── auth.py
    ├── main.py
    ├── requirements.txt
    └── core/                    # ai_analyzer.py, db.py, loki_client.py, models.py, prometheus_client.py, report_writer.py, resilience_tracker.py
```

---

## Installation & Configuration

### Prerequisites

- Docker, `kind`, `kubectl`, and `helm`
- Python 3.10+ (for local backend, cost engine, or agent execution)
- Node.js & npm (for `frontend/`)
- A test-only `ANTHROPIC_API_KEY` stored outside Git

### Local Isolated Kind Cluster Setup

Inspect `scripts/setup.sh` and `service/.env.example` before running anything. Run only in an isolated local environment with no production cluster context:

```bash
git clone https://github.com/yashsonawane25/PostmortemAI-AI-Powered-Site-Reliability-Platform.git
cd PostmortemAI-AI-Powered-Site-Reliability-Platform

# Review scripts/setup.sh first; provide a non-production ANTHROPIC_API_KEY when prompted
chmod +x scripts/*.sh
./scripts/setup.sh
```

`scripts/setup.sh` performs the following local steps:
1. Creates a 3-node `kind` cluster named `postmortem-ai`.
2. Installs `kube-prometheus-stack` and `loki-stack` in the `monitoring` namespace, wiring Alertmanager webhooks to `http://postmortem-ai-service.default.svc.cluster.local:8000/alert`.
3. Installs `opencost/opencost` in the `opencost` namespace and applies `k8s/monitoring/alert-rules.yaml`.
4. Builds and loads `demo-broken-app:latest` and `postmortem-ai-service:latest` into Kind and deploys them to `default`.
5. Creates Kubernetes secret `postmortem-ai-secrets` with `ANTHROPIC_API_KEY`.
6. Port-forwards `svc/postmortem-ai-service` to `http://localhost:8000` and starts `frontend/` via `npm run dev` on `http://localhost:5173`.

### Running the Backend Service Standalone (Development)

```bash
cd service
pip install -r requirements.txt

# Set environment variables locally (do NOT commit .env files)
export ANTHROPIC_API_KEY="your-test-anthropic-key"
export PROMETHEUS_URL="http://localhost:9090"
export LOKI_URL="http://localhost:3100"
export CORS_ORIGINS="http://localhost:5173"

uvicorn main:app --reload --port 8000
```

---

## Testing & Validation

There is currently no automated unit test suite in `service/` or `frontend/`. Recommended validation steps in an isolated sandbox:

1. **Health & Readiness Probes:**
   ```bash
   curl -fsS http://localhost:8000/healthz
   curl -fsS http://localhost:8000/readyz   # Returns 503 if ANTHROPIC_API_KEY is unset
   ```
2. **Manual Incident Trigger (Local Kind Only):**
   ```bash
   ./scripts/trigger-incident.sh cpu
   ```
3. **SLO Checker Dry Verification:**
   ```bash
   PROMETHEUS_URL=http://localhost:9090 FASTAPI_URL=http://localhost:8000/alert python monitoring/slo_checker.py
   ```
4. **Chaos Experiment (Requires LitmusChaos Installed First):**
   Run `./scripts/install_litmus.sh` before applying `chaos/pod-delete-experiment.yaml`, or use `./chaos/random-pod-kill.sh` in a disposable Kind cluster.

---

## Screenshots & Demos

No verified screenshots or demo recordings are committed in the inspected repository tree. Genuine redacted captures of the dashboard and generated postmortem JSON/UI should be added only after running and verifying the stack locally.

---

## Security Considerations

- **Environment & Secret Hygiene:** Keep `.env` and `.env.local` files outside version control and configure API keys (`ANTHROPIC_API_KEY`) via Kubernetes Secrets or environment injection in isolated sandboxes.
- **Authentication & CORS Configuration:** Before deploying beyond a local sandbox, implement full Clerk JWKS (`RS256`) verification in `service/auth.py` and configure `CORS_ORIGINS` with an explicit allowlist of trusted dashboard origins.
- **Persistent Storage:** Configure `DATABASE_URL` with a persistent database instance for non-ephemeral environments rather than the default `/tmp/postmortem_ai.db` SQLite fallback.

---

## Troubleshooting

- **AI Analysis Returns Fallback Error JSON:** `service/core/ai_analyzer.py` requires `ANTHROPIC_API_KEY` (not `NVIDIA_API_KEY` listed in `service/.env.example`). Ensure `ANTHROPIC_API_KEY` is exported or present in `postmortem-ai-secrets`.
- **Readiness Probe (`/readyz`) Returns 503:** Confirm `ANTHROPIC_API_KEY` is set in the container environment and view logs with `kubectl logs -f deploy/postmortem-ai-service`.
- **Chaos Workflow Fails in GitHub Actions:** `.github/workflows/chaos-test.yaml` applies `chaos/pod-delete-experiment.yaml` (`ChaosEngine`) into a fresh Kind cluster without installing LitmusChaos CRDs or deploying the app/service first; install LitmusChaos (`scripts/install_litmus.sh`) and target services before running chaos tests.
- **Cost Metrics Look Randomized:** When OpenCost is unreachable at `OPENCOST_URL`, `cost/cost_engine.py` logs a warning and generates simulated cost metrics for `default`, `monitoring`, and `opencost`.

---

## Known Limitations

- `service/.env.example` contains stale `NVIDIA_API_KEY` / `NVIDIA_MODEL` keys that do not match `service/core/ai_analyzer.py` (`ANTHROPIC_API_KEY` / `ANTHROPIC_MODEL`).
- `agent/agent.py` collects host CPU/memory via `psutil` but generates synthetic log lines rather than reading live Kubernetes pod logs.
- `.github/workflows/chaos-test.yaml` failed across 61 scheduled runs and is disabled due to inactivity.
- Automated unit/integration tests for FastAPI routes, tenant isolation, and LLM JSON parsing are not yet implemented.

---

## Future Improvements

1. Align `service/.env.example` with `ANTHROPIC_API_KEY` and `DATABASE_URL` and standardize `.gitignore`.
2. Implement real Clerk JWKS (`RS256`) verification in `service/auth.py` and restrict `CORS_ORIGINS` defaults.
3. Replace simulated log generation in `agent/agent.py` with Kubernetes API or Loki log forwarding.
4. Fix `.github/workflows/chaos-test.yaml` to install LitmusChaos and dependencies before applying `ChaosEngine` manifests, or replace scheduled cron runs with PR-triggered integration checks.
5. Add `pytest` unit and integration tests for webhook ingestion, tenant isolation, and `AIAnalyzer._parse_response`.

---

## Original Contributions & License

- **Author:** Yash Sonawane ([yashsonawane25](https://github.com/yashsonawane25))
- **License:** No `LICENSE` file is currently committed in the repository. Confirm licensing terms before external distribution or reuse.
