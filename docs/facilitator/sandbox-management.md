# Sandbox Management Guide

This guide covers everything the facilitator needs to provision, verify, and
troubleshoot participant sandboxes using `provision_sandboxes.py`.

---

## Overview

Each participant gets an isolated namespace in the `mock_sor` service. The
namespace is identified by a **Sandbox ID** (e.g. `sandbox-03`) and guarded
by a unique **API Key**. All reads and writes go to that namespace only —
one participant cannot see or affect another's data.

The `provision_sandboxes.py` script creates or resets sandboxes by calling
`POST /admin/reset` on the `mock_sor` service. Reset is idempotent: running it
twice brings the sandbox back to the base seed data both times.

---

## 1. Before a Session — Bulk Provision

### Prerequisites

- `MOCK_SOR_URL` set (or pass `--base-url`)
- `MOCK_SOR_API_KEYS` set to a comma-separated list; the first key is used as
  the admin key for reset calls (or pass `--admin-key`)

### Dry-run first

Always dry-run before provisioning to confirm the output format and count:

```bash
cd backend
uv run python scripts/provision_sandboxes.py \
  --count 15 \
  --dry-run \
  --base-url "$MOCK_SOR_URL"
```

No HTTP requests are made. You will see 15 participant cards printed to stdout.

### Provision for real

```bash
cd backend
uv run python scripts/provision_sandboxes.py \
  --count 15 \
  --base-url "$MOCK_SOR_URL" \
  | tee ../notes/session-cards.txt
```

The script prints one participant card per sandbox, followed by a `✓ sandbox-N reset`
confirmation line for each successful HTTP call. Pipe to `tee` to save the cards.

### Distribute credentials

Print `notes/session-cards.txt` or share it digitally. Each participant needs their
**Sandbox ID** and **API Key**. The Service URL is the same for every participant.

---

## 2. During a Session — Reset a Single Sandbox

If a participant's data gets into a bad state mid-session, reset just their sandbox:

```bash
cd backend
uv run python scripts/provision_sandboxes.py \
  --reset sandbox-05 \
  --base-url "$MOCK_SOR_URL"
```

This generates a **new** API key for that sandbox and prints a fresh participant card.
Hand the new card to the participant. Their old key stops working immediately.

> **Note:** If you want to preserve the existing API key for a participant, do a
> manual reset via curl instead:
> ```bash
> curl -sf -X POST "$MOCK_SOR_URL/admin/reset" \
>   -H "X-API-Key: <existing-key>" \
>   -H "X-Sandbox-Id: sandbox-05" | jq .
> ```
> The `provision_sandboxes.py --reset` always generates a new key.

---

## 3. Verifying a Sandbox Is Working

After provisioning, spot-check at least sandbox-01 and sandbox-N (the last one):

```bash
# Replace <key> and <sandbox-id> with values from the participant card
SANDBOX_KEY="<key>"
SANDBOX_ID="sandbox-01"

# Should return a list of items (non-empty)
curl -sf "$MOCK_SOR_URL/oracle/items" \
  -H "X-API-Key: $SANDBOX_KEY" \
  -H "X-Sandbox-Id: $SANDBOX_ID" | jq '.items | length'

# Should return the variance case data
curl -sf "$MOCK_SOR_URL/oracle/match-exceptions" \
  -H "X-API-Key: $SANDBOX_KEY" \
  -H "X-Sandbox-Id: $SANDBOX_ID" | jq '.cases | map(.caseId)'
```

Expected: item count ≥ 1, and `["VAR-1001","VAR-1002","VAR-1003","VAR-1004","VAR-1005"]`
(or subset, depending on seed data).

Verify the admin audit log is empty (clean reset):

```bash
curl -sf "$MOCK_SOR_URL/admin/audit" \
  -H "X-API-Key: $SANDBOX_KEY" \
  -H "X-Sandbox-Id: $SANDBOX_ID" | jq '.entries | length'
# Expected: 0
```

---

## 4. Troubleshooting Participant Issues

### "My API key returns 401"

1. Check that the participant is using the exact key from their card (no extra spaces).
2. Verify `MOCK_SOR_API_KEYS` on the deployed service includes the key:
   ```bash
   ibmcloud ce application get --name mock-sor | grep MOCK_SOR_API_KEYS
   ```
   If the key is not in the allowlist, the application was restarted with a different
   env file. Re-run the provisioning script and issue new cards.
3. If the key is correct but still 401, reset the sandbox with `--reset` to generate
   a fresh key.

### "My data is missing — items/contracts return empty"

The sandbox may not have been seeded correctly. Reset it:

```bash
uv run python scripts/provision_sandboxes.py \
  --reset sandbox-03 \
  --base-url "$MOCK_SOR_URL"
```

### "I accidentally wrote bad data to my sandbox"

Reset the sandbox. The reset call replaces all data with the base seed. Any writes
the participant made are gone — this is intentional.

### "Two participants have the same sandbox ID"

If two cards were printed for the same number (shouldn't happen with the script, but
can happen with manual provisioning), the second reset will have overwritten the first.
Issue a new sandbox to the affected participant using an unused ID:

```bash
# Provision one extra sandbox beyond the original count
uv run python scripts/provision_sandboxes.py \
  --reset sandbox-16 \
  --base-url "$MOCK_SOR_URL"
```

### "The script printed cards but I forgot to save them"

The keys were generated at runtime and are not stored anywhere. You must re-run the
script with `--reset` for each affected sandbox to generate new keys. The participant
will need to re-enter their key in the Orchestrate connection credentials.

---

## 5. Environment Variables Reference

| Variable | Where it comes from | Purpose |
|---|---|---|
| `MOCK_SOR_URL` | `deploy/codeengine/urls.env` after deploy | Base URL of the mock_sor service |
| `MOCK_SOR_API_KEYS` | `.env.codeengine` / shell | Comma-separated admin key(s); first is used for resets |

Both can be overridden per-invocation with `--base-url` and `--admin-key` flags.
