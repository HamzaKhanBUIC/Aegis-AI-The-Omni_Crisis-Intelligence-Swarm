# Aegis-AI: Omni-Crisis Intelligence Swarm

> A LangGraph multi-agent backend that triages urban-crisis reports with Llama-3-70B and picks a response dispatch, with Flutter citizen and admin clients on Firebase — built to cut the time dispatchers spend cross-checking conflicting reports.

**Status:** Prototype (security hardening merged via [PR #13](https://github.com/HamzaKhanBUIC/Aegis-AI-The-Omni_Crisis-Intelligence-Swarm/pull/13)) · Karachi-focused demo scenario · May–Aug 2026 (hardened Nov 2026) · runs in mock mode without an LLM key or Firebase credentials
**Demo:** [Screen recording in this repo (83 MB)](https://github.com/HamzaKhanBUIC/Aegis-AI-The-Omni_Crisis-Intelligence-Swarm/raw/main/Antigravity_prompts_usage.mp4) · no live deployment

---

## Architecture & Workflow

The backend (`src/main_api.py`, FastAPI) receives reports over REST or from a Firestore listener on `crisis_reports` and runs them through a compiled LangGraph (`src/agents/graph.py`).

```mermaid
graph TD
    R["Report: POST /api/v1/sentinel/submit or Firestore 'crisis_reports'"] --> F[DataFuserNode]
    F --> T[TriageEngineNode]
    T -->|"social and sensor data conflict"| V[ValidationNode]
    T -->|"no conflict"| A[ResourceAllocatorNode]
    V --> C[PredictCascadeNode]
    C --> A
    A --> O["Dispatch + reasoning trace"]
    O --> FS[(Firestore)]
    FS --> M[Flutter mobile client]
    FS --> D[Flutter admin dashboard]
```

The demo scenario in `demo/` (written up in `demo/demo_summary.md`) feeds flood reports alongside a weather sensor reading 0.0 mm of rain; the validation node reclassifies the incident as a burst water main.

## Key Features

- **Staged agent graph:** five nodes — data fuser, triage, validation, cascade prediction, resource allocator (`src/agents/graph.py`).
- **LLM triage:** `meta-llama/Meta-Llama-3-70B-Instruct` through the Hugging Face `InferenceClient` (`src/agents/swarms/triage_agent.py`).
- **Deterministic fallback:** with `USE_LIVE_AI=False`, no token, or an LLM failure, triage uses a rule-based classification and a circuit-breaker response.
- **Input guard:** a phrase denylist sanitizes incoming text (`src/security/guardrails.py`).
- **Reasoning trace:** each run returns the step-by-step trace; the API also appends to a text log.
- **Clients:** Flutter mobile and admin apps under `Aegis-Omni-Master/`, using Firestore, Firebase Auth and `flutter_map`.

## Quickstart & Installation

### Prerequisites
- Python 3.10 or newer (`pyproject.toml`; CI and the Dockerfile use 3.11)
- [Poetry](https://python-poetry.org/)
- Flutter SDK, only for the clients
- A Firebase service-account JSON, for the API server

### Setup
```bash
git clone https://github.com/HamzaKhanBUIC/Aegis-AI-The-Omni_Crisis-Intelligence-Swarm.git
cd Aegis-AI-The-Omni_Crisis-Intelligence-Swarm
poetry install
cp .env.example .env     # set USE_LIVE_AI="False" to run in mock mode
poetry run python src/main_api.py   # serves on 127.0.0.1:8000 (set HOST=0.0.0.0 in containers)
```
`deploy/docker-compose.yml` is also provided; its header lists the files it expects.

`poetry install` timed out on PyPI in the audit environment, so the locked set was installed another way. The main API server was not started for this pass.

## Configuration & Environment

From `.env.example` and the code:

| Variable | Default | Description |
| :--- | :--- | :--- |
| `HF_API_TOKEN` | empty | Hugging Face token for Llama-3-70B |
| `USE_LIVE_AI` | `False` in the agents, `True` in `src/core/` | `True` calls the LLM; `False` uses mock/rule-based output |
| `FIREBASE_CREDENTIALS_PATH` | `config/serviceAccountKey.json` | Firebase Admin credentials (never commit; falls back to `MockFirestoreClient` when absent) |
| `AEGIS_INGEST_API_KEY` | empty | Required shared secret (`X-API-Key`, >= 32 chars) for `POST /api/v1/sentinel/submit`; fails closed (`503`) when unset/short |
| `ALLOWED_ORIGINS` | empty | Comma-separated CORS browser origins (empty = no cross-origin access; `*` rejected) |
| `INGEST_RATE_LIMIT`, `INGEST_RATE_WINDOW_SECONDS` | `10`, `60` | Per-client-IP in-memory sliding window limit for `/submit` |
| `SWARM_LISTENER_MAX_PER_MINUTE` | `30` | Global per-minute cap on swarm runs triggered by the Firestore listener |
| `MAX_REQUEST_BYTES` | `16384` | Maximum HTTP request body size (`413` if exceeded) |
| `HOST`, `PORT` | `127.0.0.1`, `8000` | Bind host and port for `src/main_api.py` |

## Testing & Verification

```bash
poetry run ruff check src/
poetry run pytest tests/ -v
```
- **CI (`.github/workflows/ci-cd.yml`):** Both `ruff check src/` and `pytest tests/` pass on `main` (**31 tests passed**).
- **Security & gateway test suite ([`tests/security/test_api_guard.py`](tests/security/test_api_guard.py), 29 tests):** Tests [`src/security/api_guard.py`](src/security/api_guard.py) and FastAPI `TestClient` enforcement (with `run_swarm_orchestration` stubbed): fail-closed `AEGIS_INGEST_API_KEY` checks (`503` when unconfigured/short, `401` on invalid/missing key), per-IP `SlidingWindowRateLimiter` (`429` + `Retry-After` applied before auth), `MAX_INPUT_CHARS` (`2000`) and safe `doc_id` validation (`422`), `BodySizeLimitMiddleware` (`413` including chunked bodies), and explicit `ALLOWED_ORIGINS` CORS filtering (`allow_credentials=False`).
- **Smoke runs (`tests/unit/test_core.py`, `tests/integration/test_integration.py`, 2 tests):** Print-only LangGraph mock-mode execution scripts without assertions (the core test logs the Curveball scenario; `test_integration.py` executes fixtures in `tests/integration/crisis_data.json`). Treat those two scripts as smoke runs rather than assertion-based verification.

## Architectural Decisions & Trade-offs

- **LangGraph over ad-hoc calls:** the conditional edge after triage routes conflicting signals to validation, which keeps that branch explicit and testable.
- **Mock mode first:** the swarm runs with no key (and `MockFirestoreClient` when Firebase credentials are absent), so the graph can be demonstrated without paid inference.
- **Firestore as the client bus:** Flutter clients write reports and read dispatches directly, governed by least-privilege [`Aegis-Omni-Master/firestore.rules`](Aegis-Omni-Master/firestore.rules) and capped server-side by the listener limiter.

## Limitations & Roadmap

- **Security hardening merged ([PR #13](https://github.com/HamzaKhanBUIC/Aegis-AI-The-Omni_Crisis-Intelligence-Swarm/pull/13)):**
  - `Aegis-Omni-Master/firestore.rules` locks down writes (`crisis_reports` reads are public for the live dashboard, creates require an admin or a signed-in `isValidCitizenReport()` matching `auth.uid` and `PENDING` status, updates require admin claims, and `sentinel_applications` is admin-only; deploy rules with Firebase CLI when hosting).
  - `POST /api/v1/sentinel/submit` enforces [`src/security/api_guard.py`](src/security/api_guard.py): fail-closed `X-API-Key` auth (`503` when unset/`<32` chars), per-IP rate limiting before auth (`10`/60s default), `16 KiB` body cap, strict `doc_id`/`input_text` bounds, and explicit `ALLOWED_ORIGINS` CORS (`allow_credentials=False`).
  - Rate limiters (`ingest_limiter` and `SWARM_LISTENER_MAX_PER_MINUTE`) are in-memory and per-process (not shared across multi-worker replicas; move to Redis before horizontal scaling).
- **Prototype mock-mode behavior:** Without `HF_API_TOKEN` (or with `USE_LIVE_AI=False`), triage falls back to deterministic rule-based classification; without `config/serviceAccountKey.json`, Firestore calls go to `MockFirestoreClient`.
- **Allocation is hard-coded.** The resource allocator is an `if` on the crisis type that returns fixed Karachi agencies. There is no pathfinding or route optimization.
- **Placeholder modules:** `src/security/zero_trust_policy.py`, `src/tools/cyber_scanners.py` and `src/tools/patch_generator.py` are stubs and are not imported.
- **Not implemented:** an offline or peer-to-peer mobile client, local Ollama support, and persisted LangGraph checkpoints.
- **Dependencies:** the locked set had 65 advisories at initial audit time (check Dependabot/advisories before production use).
- **Repo contents:** the tree includes an 83 MB video, a trace log, `requirements_old.txt` and a nested duplicate `frontend_admin/frontend_admin/` directory.
- **Not verified:** the Flutter apps were not built, and a live-LLM run was not made in CI.

## License

MIT. See [LICENSE](LICENSE).
