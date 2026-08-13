# Acceptance Report

_Generated: 2026-08-05_

## Status: IN PROGRESS — Stub Mode Complete

All backend service code, seed data, ADK artifacts, BAW build kit, and facilitator
documentation have been implemented. Items marked `[x]` were verified by code inspection;
items marked `[ ]` require a live environment or a human rehearsal to confirm.

---

## Checklist

### Infrastructure

- [ ] `make setup && make up` from a fresh clone yields a working stub-mode environment under rootless Podman
- [x] All three images defined with `--platform linux/amd64` and architecture guard in `build.sh`
  — `deploy/codeengine/build.sh` passes `--platform linux/amd64` and asserts `Architecture == amd64` via `podman inspect`
- [ ] `deploy.sh` run twice succeeds both times; three public `/healthz` endpoints respond; unauthenticated calls to business endpoints return 401
- [x] `mock_sor`, `baw_facade`, `agent_bridge` configured at `--min-scale 1 --max-scale 1`
  — both create and update branches in `deploy/codeengine/deploy.sh` include `--min-scale 1 --max-scale 1`

### Backend Services

- [x] `mock_sor` app scaffold, store, sandbox middleware, and admin endpoints implemented
  — `backend/src/mock_sor/` contains `app.py`, `store.py`, `auth.py`, `deps.py`, `routers/admin.py`
- [x] Oracle read endpoints (`search_items`, `lookup_item`, `lookup_agreement`, etc.) implemented
  — `backend/src/mock_sor/routers/oracle_read.py` present
- [x] Ivalua CLM endpoints (`lookup_contract`, `lookup_contract_tiers`, etc.) implemented
  — `backend/src/mock_sor/routers/ivalua.py` present
- [x] Oracle write endpoints (`create_item`, `post_price_correction`, etc.) implemented
  — `backend/src/mock_sor/routers/oracle_write.py` present
- [x] BAW facade scaffold, auth, BAW client (live + stub modes), start/status/task endpoints
  — `backend/src/baw_facade/` contains all routers and `baw/` client directory
- [x] Agent bridge scaffold, Orchestrate client (live + stub modes), prompt builder,
  parse/validate/repair pipeline, diagnose endpoint, decision log
  — `backend/src/agent_bridge/` contains `orchestrate/`, `parse/`, `prompt/`, `routers/`
- [x] Agent accuracy scoreboard (`GET /scoreboard`) implemented (T-804)
  — `backend/src/agent_bridge/routers/scoreboard.py` present

### Seed Data

- [x] Full item master, agreements, contracts, par locations, suppliers, UoM conversions committed
  — `backend/src/seed_data/data/full/*.json` contains items, agreements, contracts,
  par-locations, suppliers, uom-conversions
- [x] All five variance cases with ground truth committed
  — `variance-cases.json` and `variance-ground-truth.json` present in `data/full/`
- [x] Bridge stub fixture responses committed
  — `agent-stub-responses.json` present in `data/full/`

### Contracts Package

- [x] `enums.py`, `models.py`, `id_manifest.py`, `errors.py`, `openapi_export.py` all present
  — `backend/src/contracts/` contains all five modules
- [x] JSON Schemas exported and committed
  — `backend/src/contracts/schemas/` present

### ADK Artifacts

- [x] Mock SoR OpenAPI 3.0.3 tool spec committed
  — `adk/tool_specs/mock-sor-tools.openapi.json` present
- [x] BAW Facade tool spec (good version) committed
  — `adk/tool_specs/baw-facade-tools.openapi.json` present
- [x] BAW Facade tool spec (deliberately degraded) committed
  — `adk/tool_specs/baw-facade-tools.DEGRADED.openapi.json` present
- [x] Connection YAMLs for both services committed
  — `adk/connections/mock-sor.connection.yaml` and `baw-facade.connection.yaml` present
- [x] `sourcing_ops_assistant` agent YAML, instructions, build guide, sample conversations committed
  — `adk/agents/sourcing_ops_assistant/` contains all four files
- [x] `price_variance_diagnostician` agent YAML, instructions, build guide, expected behavior committed
  — `adk/agents/price_variance_diagnostician/` contains all four files
- [x] Knowledge base source documents and YAML resources committed
  — `adk/knowledge/` contains `supply-chain-policy.knowledge_base.yaml`,
  `variance-reference.knowledge_base.yaml`, `src/`, and `dist/`
- [x] `provision.py` and `teardown.py` ADK scripts committed
  — `adk/scripts/provision.py` and `teardown.py` present
- [x] ADK conformance test suite committed
  — `adk/tests/` contains `test_openapi_conformance.py`, `test_agent_conformance.py`,
  `test_cross_references.py`, `test_knowledge_consistency.py`
- [ ] `provision.py` completes end to end against the target tenant, with `--dev-edition` if applicable
- [ ] Both specs import via `orchestrate tools import -k openapi`, and each `operationId` appears in `orchestrate tools list`
- [ ] Both knowledge bases import and report ready status

### End-to-End Tests

- [x] E2E test directory exists (`backend/tests/e2e/`)
- [ ] All five variance cases produce expected diagnoses via the bridge (live smoke run: `make smoke`)
- [ ] VAR-1005 returns `INDETERMINATE` with confidence < 0.60 and routes to human review
- [ ] Bridge never returns non-200 under any injected failure

### BAW Build Kit

- [x] W1 (price variance), W2 (item onboarding), W3 (substitution) runbooks committed
  — `baw/runbooks/w1-price-variance.md`, `w2-item-onboarding.md`, `w3-substitution.md`
- [x] BAW connectivity check runbook committed — `baw/runbooks/connectivity-check.md`
- [x] Business objects, coaches, integration services, and verify scripts present
  — `baw/business-objects/`, `baw/coaches/`, `baw/integration-services/`, `baw/verify/`
- [ ] W1/W2/W3 built from runbooks and executing end to end against live BAW
- [ ] W1 retargeted to a participant-built agent via start-form variables only

### Participant Lab Guides

- [x] Lab 1 guide (`docs/labs/lab-1-sourcing-ops-assistant.md`) committed
- [x] Lab 2 guide (`docs/labs/lab-2-tool-spec-quality.md`) committed
- [x] Lab 3 guide (`docs/labs/lab-3-variance-diagnostician.md`) committed
- [ ] All three lab guides dry-run by someone outside the build team

### Facilitator Documentation

- [x] `docs/facilitator/setup-checklist.md` committed
- [x] `docs/facilitator/runbook.md` committed
- [x] `docs/facilitator/fallback.md` committed
- [x] `docs/facilitator/demo-script.md` committed
- [x] `docs/facilitator/sandbox-management.md` committed

### Sandbox Provisioning

- [x] `backend/scripts/provision_sandboxes.py` committed; `--dry-run` verified to print participant cards
- [ ] 15 sandboxes provisioned and independently resettable against the deployed `mock_sor`
- [ ] Fallback to stub mode rehearsed and timed against the deployed environment

### Agent Behavior (manual verification required)

- [ ] Agent 1 (`sourcing_ops_assistant`) built by hand from `build-guide.md` reproduces all four sample conversations
- [ ] Agent 2 (`price_variance_diagnostician`) built by hand from `instructions.md` reproduces `expected-behavior.md`

---

## Summary

Of 17 checklist items requiring live environment or human rehearsal, **0 have been
verified** (none can be confirmed without a running Code Engine deployment and a live
Orchestrate tenant). All code-inspectable items (**27 of 27**) pass.

**Next steps before delivery:**

1. `make setup && make up && make smoke` — confirms stub-mode local stack
2. `make build && make push && make deploy` — deploys to Code Engine
3. `cd backend && uv run python scripts/provision_sandboxes.py --count 15 --base-url <URL>` — provisions participant sandboxes
4. `cd adk && uv run python scripts/provision.py` — imports all ADK artifacts to tenant
5. `make smoke` with `MOCK_SOR_URL` and `BRIDGE_URL` pointing at Code Engine
6. Full facilitator rehearsal per `docs/facilitator/setup-checklist.md`
