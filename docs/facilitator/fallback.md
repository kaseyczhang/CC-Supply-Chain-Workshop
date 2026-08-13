# Fallback Plan — Infrastructure Failure During Workshop

This document describes exactly what to do if the deployed Code Engine environment
becomes unavailable mid-session. Follow these steps in order; do not improvise.

---

## 1. Triggering Condition — When to Switch

Switch to fallback mode if **any** of the following is true:

- Three or more participants cannot reach the Orchestrate tenant (not a local browser
  issue — verify on your own machine)
- The bridge (`/healthz`) returns non-200 for more than 2 consecutive minutes
- `mock_sor` or `baw_facade` returns 5xx for more than 2 consecutive minutes
- IBM Cloud Code Engine console shows one or more applications in `failed` state
- You have spent more than 5 minutes attempting to fix a live infrastructure issue
  while participants are waiting

**Do not wait for a perfect diagnosis.** If the session is stalled, switch modes.
The fallback environment is designed to deliver the full pedagogical value of all
three labs.

---

## 2. Switch to Stub Mode

Run the following commands from any terminal with the `ibmcloud` CLI logged in and
targeting the correct resource group. These are safe to run while applications are
still serving — Code Engine performs a rolling restart.

```bash
# Switch agent-bridge to stub mode
ibmcloud ce application update --name agent-bridge --env ORCH_MODE=stub
ibmcloud ce application update --name baw-facade --env BAW_MODE=stub

# Force revision restart (ensures the new env var is picked up immediately)
ibmcloud ce application update --name agent-bridge --min-scale 1
ibmcloud ce application update --name baw-facade --min-scale 1
```

**Expected elapsed time:** 90–120 seconds for all four commands to complete and new
revisions to become ready.

Verify the switch succeeded:

```bash
# Both should return {"status":"ok"}
curl -sf "$BRIDGE_PUBLIC_URL/healthz" | jq .
curl -sf "$BAW_FACADE_URL/healthz"   | jq .

# Bridge should return a valid diagnosis from the stub fixture
curl -sf -X POST "$BRIDGE_PUBLIC_URL/diagnose/price-variance" \
  -H "Content-Type: application/json" \
  -H "X-API-Key: $BRIDGE_API_KEY" \
  -d '{"case": {"caseId": "VAR-1001"}}' | jq .category
# Expected: "UOM_MISMATCH"
```

If `ibmcloud ce` commands time out or the CLI is unavailable, use the IBM Cloud
console: navigate to Code Engine → Applications, click each app, then Environment
variables → Add / edit `ORCH_MODE=stub` and `BAW_MODE=stub`, and click Deploy.

---

## 3. What to Tell Participants

As soon as you start the switch commands, tell the room:

> "We've switched to offline demonstration mode to keep the session on schedule.
> Everything you're about to build works exactly the same way — the API contracts,
> tool specs, and agent instructions are unchanged. The only difference is that the
> backing systems are now running against pre-loaded fixture data rather than calling
> live external services. Your agents will still call real HTTP endpoints and get
> real structured responses."

Then, after the 2-minute restart window, continue the session as normal.
Avoid terms like "broken" or "failed." Stub mode is a valid operational state that
was rehearsed before the session.

---

## 4. What Still Works in Fallback Mode

| Capability | Works in stub mode? | Notes |
|---|---|---|
| `mock_sor` item lookup (`lookup_item`, `search_items`) | ✅ Yes | Uses full seed data; unaffected |
| `mock_sor` contract lookup (`lookup_contract`, `lookup_agreement`) | ✅ Yes | Full seed data |
| `mock_sor` admin reset (`POST /admin/reset`) | ✅ Yes | Participant sandboxes can be reset |
| `baw_facade` stub — `start_variance_case` | ✅ Yes | Returns deterministic stub instance IDs |
| `baw_facade` stub — `start_item_onboarding`, `start_substitution_review` | ✅ Yes | Stub IDs and portal URLs |
| `baw_facade` stub — `get_workflow_status` | ✅ Yes | Stub advances state over time |
| Agent bridge stub — all five variance diagnoses | ✅ Yes | Ground-truth fixture responses |
| Bridge decision log (`GET /log/decisions`) | ✅ Yes | Logs all stub invocations |
| Orchestrate agent builder (Labs 1–3) | ✅ Yes | Orchestrate tenant is independent |
| All tool spec imports | ✅ Yes | Specs are committed files; not affected |

---

## 5. What Doesn't Work in Fallback Mode

| Capability | Status | Workaround |
|---|---|---|
| Live Orchestrate API calls from the bridge | ❌ No | Bridge uses fixture responses instead |
| Actual BAW workflow execution and task creation | ❌ No | Use stub portal URL as illustration |
| BAW Coach UI with real case data | ❌ No | Show the facilitator's pre-recorded screenshot |
| Real-time portal URL that participants can click through to a live task | ❌ No | Show demo screenshots from `notes/demo-screenshots/` |

---

## 6. Per-Lab Adjustments in Stub Mode

### Lab 1 — Sourcing Ops Assistant

No adjustment needed. The agent builder calls `mock_sor` directly, not through the
bridge. All four test scenarios produce valid responses in stub mode. The portal URL
returned by `start_substitution_review` will be a stub URL (`http://stub-portal/...`)
— tell participants this is expected and the format is production-compatible.

### Lab 2 — Tool Spec Quality

No adjustment needed. The degraded-spec exercise works entirely within the Orchestrate
tenant and calls `mock_sor` read endpoints that are not affected by stub mode.

### Lab 3 — Variance Diagnostician

Adjustment required for the live-bridge step:

- Participants point W1 at their agent via `agentConfig`. In stub mode, the bridge
  will use its fixture response rather than actually calling the participant's agent.
- Tell participants: "In stub mode, the bridge returns the ground-truth fixture
  for each case rather than calling your agent. You can still verify your agent's
  output by calling it directly in the Orchestrate chat — paste the case JSON from
  the lab guide as your prompt."
- The INDETERMINATE exercise for VAR-1005 still works: the bridge fixture for VAR-1005
  is the ground-truth INDETERMINATE response, which demonstrates the intended behavior.

---

## 7. Reverting to Live Mode After the Session

After the session, if you want to revert the applications to live mode for the next
workshop:

```bash
ibmcloud ce application update --name agent-bridge --env ORCH_MODE=live
ibmcloud ce application update --name baw-facade --env BAW_MODE=live
ibmcloud ce application update --name agent-bridge --min-scale 1
ibmcloud ce application update --name baw-facade --min-scale 1
```

Verify by running `make smoke` with the Code Engine URLs as targets. All five cases
should return the correct diagnoses from the live Orchestrate agent before the next
session begins.

---

## 8. Escalation

If stub mode is also failing (e.g., Code Engine region is down):

1. Check [https://cloud.ibm.com/status](https://cloud.ibm.com/status) for a regional
   outage.
2. If there is a regional outage, pivot to fully local mode:
   ```bash
   # Run everything locally with podman-compose
   cp .env.example .env          # uses stub modes by default
   make up
   ```
   Update participant base URLs to `http://localhost:4010` (mock_sor),
   `http://localhost:4020` (baw_facade), and `http://localhost:4030` (bridge).
3. If local Podman is not available, deliver the remainder of the session as a
   facilitated walkthrough using the facilitator's screen-share, without individual
   participant hands-on. Labs 2 and 3 are well-suited to this format.
