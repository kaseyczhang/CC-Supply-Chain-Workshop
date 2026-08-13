# Facilitator Runbook

**Workshop:** watsonx Orchestrate + IBM BAW Supply Chain  
**Total runtime:** 3 hours 30 minutes  
**Format:** instructor-led with individual hands-on labs  

---

## 1. Session Overview and Timing

| Segment | Duration | Cumulative |
|---|---|---|
| Opening / context-setting | 15 min | 0:15 |
| Opening demo (W1 full flow) | 15 min | 0:30 |
| **Lab 1** — Sourcing Ops Assistant | 45 min | 1:15 |
| Break | 15 min | 1:30 |
| **Lab 2** — Tool Spec Quality | 45 min | 2:15 |
| Break | 15 min | 2:30 |
| **Lab 3** — Variance Diagnostician | 45 min | 3:15 |
| Debrief | 15 min | 3:30 |

**Strict rule:** hold the break schedule. Participants who fall behind during labs
should be told to skip the optional extensions and catch up during the break — never
sacrifice break time to finish a lab.

---

## 2. Opening — Context-Setting (15 min)

### What to cover

1. **The scenario:** Memorial Health System, a regional hospital network. 847 invoice
   match exceptions open this week. Finance holds payment until each exception is
   classified and resolved. Every day of delay costs the supply chain credibility with
   suppliers.

2. **The three root causes that matter today:** UoM mismatches, missed tier discounts,
   and expired contracts. Together they account for ~70% of real-world variance.

3. **Why an AI agent?** Not to replace the analyst — to do the 45-second document
   retrieval that currently takes 8 minutes per case. The analyst still approves or
   overrides every disposition.

4. **The architecture in one slide:**
   - Orchestrate agent (participants build this) ← calls → Mock SoR + BAW Facade
   - BAW calls the Agent Bridge (already deployed) which calls the same Orchestrate agent
   - The Agent Bridge is the governance layer: it logs every decision, validates the
     output shape, and falls back to INDETERMINATE rather than producing a bad answer

5. **What participants will build:** in three labs, they build two agents from scratch
   using the Orchestrate low-code builder, then point the live BAW workflow at their
   own agent.

### What to emphasise

- The data is synthetic but the shapes are real: the VAR-1001 UoM mismatch pattern
  happens in production every week.
- VAR-1005 has no right answer — by design. That is the governance point.
- The labs are checkpointed. Participants who get stuck on any step should raise their
  hand rather than guess; the facilitator cards on the wall have troubleshooting hints.

---

## 3. Opening Demo — W1 Full Flow (15 min)

See `demo-script.md` for the word-for-word script. Key facilitation notes:

- **Open both windows before participants arrive:** Orchestrate chat on the left,
  BAW process portal on the right. Pre-log in to both.
- **Do not type fast.** The value is in the reasoning trace — let participants read
  each tool call as it appears.
- **The "847 exceptions" number is your hook.** Return to it when the agent surfaces
  the first case: "That's one down. 846 to go."
- **When the portal URL appears in the chat:** click it live. Participants need to see
  that the agent handed off to BAW with a working link.

---

## 4. Lab 1 Facilitation — Sourcing Ops Assistant (45 min)

Lab guide: `docs/labs/lab-1-sourcing-ops-assistant.md`

### Timing guidance

| Step | Time |
|---|---|
| Steps 1–4 (create, description, instructions, settings) | ~8 min |
| Steps 5–7 (tools, knowledge base, guidelines) | ~15 min |
| Step 8 (welcome content and starter prompts) | ~5 min |
| Step 9 (save and test — four scenarios) | ~15 min |
| Buffer / troubleshooting | ~2 min |

### Top 3 questions participants ask

**Q1: "My agent says it doesn't have the right tool even though I added it."**  
→ The tool was added before the agent was saved. Have the participant save the agent
(Publish draft), then reload the chat panel. If the tool still doesn't fire, check
that the exact `operationId` matches — typos in the tool search show a different tool.

**Q2: "Why does my agent skip the clinical safety check?"**  
→ Guideline ordering. The guidelines are evaluated in list order and the clinical
check must be Guideline 1. Drag it to position 1 and save. Confirm the Condition
text is phrased so the word "shortage" appears.

**Q3: "The workflow started but the instance ID is in a weird format — is that normal?"**  
→ Yes. In stub mode the BAW Facade generates deterministic stub IDs (`BKO-0001`, etc.).
The format will match the live BAW instance ID format in production. The portal URL
will also be a stub URL — that is expected.

### When to intervene

- If a participant has not reached Step 5 at the 20-minute mark, sit with them and
  walk Steps 1–4 together. They are likely stuck on the Instructions paste step.
- If `search_items` never fires during Scenario 2, the guideline either has the wrong
  **Tool** field value or is in the wrong position. Fix it together.
- At 40 minutes, call out "5 minutes left — if you are on Scenario 4, you're on track".

---

## 5. Lab 2 Facilitation — Tool Spec Quality (45 min)

Lab guide: `docs/labs/lab-2-tool-spec-quality.md`

### The degraded-spec exercise

This is the highest-value pedagogical moment of the workshop. Do it explicitly:

1. Before participants open the lab, tell them: "You're going to swap in a deliberately
   broken tool spec. I want you to predict, before you test it, which tool call will
   fail and why."
2. Let them test with the degraded spec first — do not shortcut to the good spec.
3. Ask 2–3 participants to name which tool misfired. Common answer: the agent called
   `start_item_onboarding` when the intent was `start_substitution_review`.
4. **Show the side-by-side diff of the two operation descriptions.** The degraded spec
   has one-line descriptions; the good spec has 120+ character descriptions with
   disambiguation language. That diff is the lesson.
5. Then swap back to the good spec and re-run the same prompt. When it works, the
   lesson lands without a lecture.

### Top 3 questions

**Q1: "Why does description length matter? Doesn't the model just read the function name?"**  
→ It reads both, but the operation ID becomes a terse function name after import.
The description is the full context the model has for tool selection. A 12-word
description and a 3-word description look the same to the model — it can't infer
from the name that `start_substitution_review` is for clinical substitution only.

**Q2: "Where does the description text show up in Orchestrate?"**  
→ In the tool detail panel when you hover or click the tool name in the tools list.
Open it live and show them.

**Q3: "Can I just add disambiguation to the agent instructions instead?"**  
→ You can partially mitigate it, but the correct fix is in the spec. If a future
agent is built by someone who doesn't know about the ambiguity, the spec saves them.
Instructions are agent-specific; the spec is shared infrastructure.

### When to intervene

- If a participant can't reproduce the degraded-spec failure, have them clear the
  conversation history (`New chat`) before re-testing — memory from the previous
  session may be anchoring the correct tool.

---

## 6. Lab 3 Facilitation — Variance Diagnostician (45 min)

Lab guide: `docs/labs/lab-3-variance-diagnostician.md`

### VAR-1005 — feature, not bug

At the end of the lab, when participants have run all five cases, most will notice
that VAR-1005 returns `INDETERMINATE` with confidence < 0.60. Some will think their
agent is broken. **This requires active facilitation:**

1. Ask the group: "Did everyone get INDETERMINATE for VAR-1005?"
2. Ask: "Is that a failure?"
3. Give them 30 seconds to discuss.
4. Reveal: VAR-1005 was deliberately constructed so that a 9.29% variance is
   mathematically consistent with both a lapsed tier-3 discount and a price
   transposition of `$70.00` → `$76.50`. There is no field in the data that can
   uniquely determine which cause is correct.
5. The right answer for a well-built agent is **"I don't know with enough confidence
   to recommend an automated action."** INDETERMINATE is the honest answer.
6. The bridge routes INDETERMINATE to human review automatically — ESCALATE_TO_CONTRACT_OWNER.
   The automation admits its own limit; the analyst handles it.

### Top 3 questions

**Q1: "My agent returns UOM_MISMATCH for VAR-1001 but the confidence is only 0.72."**  
→ Check that the instructions contain the full UOM_MISMATCH taxonomy entry, including
the pack-quantity disambiguation rule. A partial paste is the most common cause. Have
them paste the whole instructions block again from the lab guide.

**Q2: "Why does the bridge return HTTP 200 even when the agent output is garbage?"**  
→ By design. HTTP 500 from the bridge would crash the BAW workflow. The bridge's job
is to always return a usable `VarianceDiagnosis` — either a valid one or a FALLBACK
INDETERMINATE — so the process can continue. The `bridgeStatus` field tells you what
happened internally.

**Q3: "How do I point W1 at my agent instead of the default?"**  
→ The `start_variance_case` call accepts an optional `agentConfig` parameter: endpoint,
agent ID, and API key. These map to the W1 start-form variables. The lab guide has the
exact values to paste. The BAW workflow uses them to override the default bridge target.

### When to intervene

- If a participant gets HTTP 400 on `start_variance_case`, they likely omitted the
  `agentConfig.agentEndpoint` field or used the wrong key name. Show the exact request
  body from the lab guide.
- If VAR-1005 returns a confident category (not INDETERMINATE), the participant's
  instructions may be missing the "overlapping evidence → INDETERMINATE below 0.60"
  rule. Have them paste that specific paragraph from the lab guide and re-run.

---

## 7. Common Technical Issues

### Issue: Orchestrate UI is slow or unresponsive

**Symptom:** Agent saves take > 30 seconds; tool calls time out in the chat.  
**Resolution:** This is usually a tenant cold-start. Reload the browser tab and wait
60 seconds before retrying. If the issue persists for more than 5 minutes, check
tenant status at the IBM Cloud dashboard and consider switching to fallback mode
(see `fallback.md`).

### Issue: Tool returns 401 after participant adds their API key

**Symptom:** Agent calls a tool and the response is `"UNAUTHORIZED"`.  
**Resolution:** The connection credentials are tenant-wide and must be updated by the
facilitator, not the participant. Run:
```bash
cd adk
uv run orchestrate connections set-credentials workshop_mock_sor \
  --api-key "<sandbox-key>" \
  --server-url "$MOCK_SOR_URL"
```
Note: if different participants need different API keys, use the `X-Sandbox-Id` header
mechanism, not separate credentials.

### Issue: BAW portal is unreachable

**Symptom:** Portal URL 404s or times out.  
**Resolution:** In stub mode, portal URLs are synthetic and will 404 — this is expected.
If the intent was live BAW, verify `BAW_PORTAL_URL` is set correctly in Code Engine:
```bash
ibmcloud ce application get --name baw-facade | grep BAW_PORTAL_URL
```

### Issue: Bridge returns FALLBACK for all cases

**Symptom:** Every variance diagnosis comes back INDETERMINATE with confidence 0.  
**Resolution:** The bridge is in `ORCH_MODE=stub` and is likely missing the stub fixture
file, or `ORCH_MODE` was accidentally set to `live` with a bad endpoint. Check:
```bash
ibmcloud ce application get --name agent-bridge | grep ORCH_MODE
```
Expected: `ORCH_MODE=stub` (workshop default). If `live`, either fix the Orchestrate
credentials or revert:
```bash
ibmcloud ce application update --name agent-bridge --env ORCH_MODE=stub
```

### Issue: Participant sandbox data is corrupted mid-session

**Symptom:** API calls return unexpected data or 404 for items that should exist.  
**Resolution:** Reset that participant's sandbox individually:
```bash
cd backend
uv run python scripts/provision_sandboxes.py --reset sandbox-05 \
  --base-url "$MOCK_SOR_URL"
```
Takes < 5 seconds. The participant can continue immediately.

---

## 8. Debrief Talking Points (15 min)

### Production governance (7 min)

Open the bridge decision log in a browser (if T-804 scoreboard is deployed):
```bash
curl -s "$BRIDGE_PUBLIC_URL/scoreboard" | jq .
```

Walk through:
- **Agreement rate:** what percentage of agent diagnoses did analysts accept?
- **Fallback rate:** how often did the bridge fall back to INDETERMINATE?
- **Per-category accuracy:** UOM_MISMATCH tends to be highest because it's arithmetic;
  CONTRACTUAL_ESCALATION is lowest because it requires reading clause text.

Key points to land:
1. The scoreboard is the governance artifact. Before this agent goes to production,
   you would run it against 100 historical cases with known outcomes and set an
   acceptance threshold — e.g., "≥90% agreement before we allow AUTO_CORRECT_PO
   dispositions to execute without review."
2. VAR-1005's INDETERMINATE result is valuable data, not noise. An agent that says
   "I don't know" when it genuinely doesn't know is more trustworthy than one that
   guesses confidently.
3. The bridge is the seam between AI and governance. It enforces the output contract
   regardless of which agent is on the other end — participants could have built five
   different agents today and they would all produce the same structured output.

### Accuracy scoreboard interpretation (5 min)

| Metric | What it means in production |
|---|---|
| Agreement rate ≥ 0.90 | Agent ready for assisted-review mode |
| Agreement rate ≥ 0.98 | Agent may qualify for auto-disposition on low-risk categories |
| Fallback rate > 0.10 | Agent instructions need refinement; too many edge cases |
| Confidence calibration | High confidence that's wrong is worse than low confidence that's right |

### Closing (3 min)

"What you built today is the scaffold for a production governance loop. The agent, the
bridge, the analyst disposition, and the scoreboard are the four components. The most
important one is the disposition feedback — that's the data that makes the agent better
over time. In production, that feedback loop runs continuously."
