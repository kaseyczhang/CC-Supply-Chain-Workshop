# Pre-Session Setup Checklist

Facilitator: work through this list top to bottom. Each section has a time budget.
Do **not** start the next section until all boxes in the current one are checked.

---

## T-120 min — Deploy Infrastructure

Estimated time: 25 minutes. Run these steps from the project root.

- [ ] Pull the latest main branch and confirm a clean `git status`
- [ ] Confirm `ICR_HOST`, `ICR_NAMESPACE`, `IBMCLOUD_API_KEY`, and `TAG` are set in your shell
- [ ] Build all three images (≈15 min on first run, ~5 min cached):
  ```bash
  make build
  ```
- [ ] Confirm architecture guard passed for each image — look for
  `✓ Architecture: amd64` in the build output; abort if you see `arm64`
- [ ] Push images to ICR:
  ```bash
  make push
  ```
- [ ] Run the deployment (idempotent — safe to re-run):
  ```bash
  make deploy
  ```
- [ ] Confirm `deploy/codeengine/urls.env` was written with three `https://` URLs
- [ ] Verify all three `/healthz` endpoints respond HTTP 200:
  ```bash
  source deploy/codeengine/urls.env
  curl -sf "$MOCK_SOR_URL/healthz"     | jq .
  curl -sf "$BAW_FACADE_URL/healthz"   | jq .
  curl -sf "$BRIDGE_PUBLIC_URL/healthz"| jq .
  ```
  Expected output for each: `{"status":"ok"}`
- [ ] Verify unauthenticated business endpoints return 401:
  ```bash
  curl -s "$MOCK_SOR_URL/oracle/items" | jq .code
  # Expected: "UNAUTHORIZED"
  ```

---

## T-90 min — Provision Participant Sandboxes

Estimated time: 10 minutes.

- [ ] Set `MOCK_SOR_URL` and `MOCK_SOR_API_KEYS` in your shell (from `.env.codeengine`
  or `deploy/codeengine/urls.env`):
  ```bash
  source deploy/codeengine/urls.env
  export MOCK_SOR_API_KEYS="<admin-key-from-env>"
  ```
- [ ] Dry-run the provisioning script to confirm output format:
  ```bash
  cd backend
  uv run python scripts/provision_sandboxes.py --count 15 --dry-run \
    --base-url "$MOCK_SOR_URL"
  ```
- [ ] Run for real (remove `--dry-run`):
  ```bash
  uv run python scripts/provision_sandboxes.py --count 15 \
    --base-url "$MOCK_SOR_URL"
  ```
- [ ] Save the printed participant cards to a text file (pipe to `tee cards.txt`)
- [ ] Print or share cards — each participant needs their **Sandbox ID** and **API Key**
- [ ] Verify at least one sandbox responds correctly:
  ```bash
  curl -sf "$MOCK_SOR_URL/oracle/items" \
    -H "X-API-Key: <sandbox-01-key>" \
    -H "X-Sandbox-Id: sandbox-01" | jq '.items | length'
  # Expected: a non-zero integer
  ```

---

## T-60 min — Import ADK Artifacts

Estimated time: 15 minutes. Run from `adk/`.

- [ ] Confirm `ORCH_INSTANCE_URL`, `ORCH_API_KEY`, and target tenant env are set
- [ ] Run the provisioning script (add `--dev-edition` for Developer Edition tenants):
  ```bash
  cd adk
  uv run python scripts/provision.py
  ```
- [ ] Confirm script exits 0 with no `ERROR` lines in output
- [ ] In the Orchestrate UI, navigate to **Tools** and verify the following
  `operationId` values appear in the list:
  - `lookup_item`, `search_items`, `lookup_contract`, `lookup_agreement`
  - `start_variance_case`, `start_item_onboarding`, `start_substitution_review`
  - `get_workflow_status`, `list_my_tasks`, `find_workflows_by_business_key`
- [ ] Verify both knowledge bases show **ready** status:
  - `supply_chain_policy_kb`
  - `variance_reference_kb`
- [ ] Confirm the pre-built `sourcing_ops_assistant` agent appears in the agent list

---

## T-30 min — Smoke Test

Estimated time: 10 minutes.

- [ ] Run the full smoke suite against the deployed stack:
  ```bash
  # From project root; BASE_URL overrides the default localhost
  MOCK_SOR_URL="$MOCK_SOR_URL" BRIDGE_URL="$BRIDGE_PUBLIC_URL" make smoke
  ```
- [ ] Confirm **all 5 variance cases** produce the expected diagnosis:
  - VAR-1001 → `UOM_MISMATCH` / `AUTO_CORRECT_PO` / confidence ≥ 0.85
  - VAR-1002 → `TIER_NOT_APPLIED` / `REQUEST_CREDIT_MEMO` / confidence ≥ 0.85
  - VAR-1003 → `CONTRACT_EXPIRED` / `ESCALATE_TO_CONTRACT_OWNER` / confidence ≥ 0.80
  - VAR-1004 → `CONTRACTUAL_ESCALATION` / `ACCEPT_AND_PAY` / confidence ≥ 0.80
  - VAR-1005 → `INDETERMINATE` / `ESCALATE_TO_CONTRACT_OWNER` / confidence < 0.60
- [ ] Confirm bridge returns HTTP 200 (not 500) even for VAR-1005
- [ ] Note smoke suite elapsed time — if over 90 seconds, flag it

---

## T-0 — Quick Demo Dry-Run

Estimated time: 10 minutes. This is a personal rehearsal, not infrastructure work.

- [ ] Open the Orchestrate chat UI in your browser with `sourcing_ops_assistant` active
- [ ] Run through the W1 demo flow from `demo-script.md` at conversational pace
- [ ] Confirm you can reach the BAW process portal from the returned `portalUrl`
- [ ] Confirm the analyst Coach UI shows the AI diagnosis and evidence bullets
- [ ] Advance the case to **Accepted** and confirm it closes

If any of the above fail, see `fallback.md` before participants arrive.
