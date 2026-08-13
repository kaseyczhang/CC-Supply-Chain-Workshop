# Opening Demo Script — W1 Full Flow

**Duration:** 10 minutes  
**Format:** Facilitated screen-share with live Orchestrate chat and BAW portal  
**Pre-requisite:** Completed `setup-checklist.md`; both browser windows open and logged in

---

## Before You Begin

Arrange your screen:
- **Left half:** Orchestrate chat UI, `sourcing_ops_assistant` active
- **Right half:** IBM BAW process portal, logged in

Set the reasoning panel to **visible** — participants should see each tool call as it
fires. Do not minimize it.

Confirm stub mode is active unless you have verified a live BAW + Orchestrate instance.
The demo is identical in stub mode; the only difference is that instance IDs and portal
URLs use stub formatting.

---

## Scene Setting (spoken — 90 seconds)

> "It's Monday morning at Memorial Health System. The finance operations team has 847
> open invoice match exceptions. An exception is raised any time a supplier's invoice
> price doesn't match the contract price in the system — something that happens every
> day in hospital supply chains because agreements change, UoM conventions differ across
> suppliers, and volume-based tier pricing is tracked manually.
>
> Each exception has to be reviewed, classified, and either approved for payment,
> sent back for a credit memo, or escalated to the contract owner. Today, a trained
> analyst takes roughly 8 to 12 minutes per case: pull the invoice, pull the BPA line,
> check the contract, look up the tier, write a summary, record the disposition.
>
> 847 cases. At 10 minutes each, that's 140 hours of analyst time. Per week.
>
> What we're going to see in the next few minutes is the same workflow — but with an
> AI agent handling the evidence retrieval and initial classification, while the analyst
> retains the final disposition authority."

---

## Act 1 — Chat with the Sourcing Ops Assistant (3 minutes)

### Turn 1: Ask about outstanding variances

**Type in the chat (or paste):**

```
How many open match exceptions do we have this week, and what's the highest-value one?
```

**What happens:** The agent calls `list_match_exceptions` and surfaces the summary.
Let the tool-call trace render fully before reading the response.

**Speak while the agent responds:**

> "Watch the reasoning panel on the left — you can see the agent choosing which tool
> to call. It didn't have to be told to use `list_match_exceptions`. It inferred that
> from the question."

**Read the response aloud and then add:**

> "That's VAR-1001. Let's look at it."

---

### Turn 2: Request the VAR-1001 details

**Type:**

```
Tell me about VAR-1001 — what's the variance and what do we know about it?
```

**What happens:** The agent calls `lookup_match_exception("VAR-1001")`, then likely
`lookup_item` or `lookup_agreement` based on the case data.

**Speak while tool calls fire:**

> "The agent is pulling the invoice line, the BPA line price, and the agreement
> reference. Three separate data sources. In the manual flow, an analyst opens three
> different browser tabs to get this data."

**When the response appears:**

> "The invoice is $142.80 per unit. The BPA says $11.90 per unit. That's a 1,100%
> variance — sounds alarming, but look at the pack quantity. The BPA line price is
> per-item in a 12-pack. The invoice price is per-case. Classic UoM mismatch.
>
> The agent found this without being told to look for it. It's following the taxonomy
> it was given in its instructions."

---

### Turn 3: Start a variance case workflow

**Type:**

```
Start a variance case for VAR-1001.
```

**What happens:**
1. Agent asks for confirmation (Guideline 2 — Workflow Confirmation)
2. You reply "Yes, proceed"
3. Agent calls `start_variance_case(caseId="VAR-1001")`
4. Response includes `instanceId` and `portalUrl`

**Speak at confirmation step:**

> "The agent is asking me to confirm before it acts. That's a guideline we set — any
> workflow start requires explicit confirmation. In production this is the hand-off
> point: the agent has done the evidence gathering; the human says go."

**After you reply "Yes, proceed":**

> "Now watch the tool call. It's posting to the BAW Facade, which starts a real IBM
> BAW process instance."

**When the instance ID and portal URL appear:**

> "Instance ID, and a clickable portal URL. Let me open that."

**Click the portal URL.** The BAW process portal opens on the right half of the screen.

---

## Act 2 — BAW Process Portal (3 minutes)

### Show the case in the portal

**Speak:**

> "This is the IBM Business Automation Workflow process portal. You can see the
> variance case that was just started — VAR-1001, currently in the AI Diagnosis step.
> The process is waiting for the AI diagnosis to come back from the agent bridge before
> it routes to the analyst."

**Point to the case status — should show RUNNING or equivalent.**

> "In this workshop environment, the AI Diagnosis step has already completed — the
> bridge called our `price_variance_diagnostician` agent and got back a structured
> JSON diagnosis. Now the case is sitting in the Analyst Review step, waiting for a
> human."

**Open the Analyst Review task:**

> "Let me click into the task. This is the Coach interface — what the analyst sees."

---

### Show the Analyst Review Coach

**Speak as each section becomes visible:**

> "At the top: the variance summary — item, supplier, invoice amount, BPA amount,
> variance percent.
>
> Below that: the AI diagnosis. Category: UOM_MISMATCH. Recommended disposition:
> AUTO_CORRECT_PO. Confidence: 0.92."

**Point to the evidence bullets:**

> "The agent has provided three evidence bullets — the specific figures it used to
> reach this conclusion. These are the contract clauses and item specs it retrieved.
> The analyst can read these and validate the reasoning before making a decision.
>
> The agent isn't making the decision. It's doing the evidence retrieval and the
> initial classification. The analyst has full visibility into how that classification
> was reached."

**Point to the disposition dropdown:**

> "The disposition dropdown has four options: Accept and Pay, Request Credit Memo,
> Escalate to Contract Owner, and Override. The agent's recommended disposition is
> pre-filled — but it's a dropdown, not a checkbox. The analyst can change it.
>
> That's the governance model: AI assistance, human authority."

---

### Accept the case

**Select "Accept" (or the equivalent disposition for AUTO_CORRECT_PO):**

> "I'll accept the AI's recommendation here — AUTO_CORRECT_PO means the system
> will submit a price correction to Oracle and mark the exception as resolved."

**Click Submit.**

**Speak:**

> "Case resolved. One down, 846 to go.
>
> That took us — what, three minutes in the chat? The analyst's remaining job was
> twenty seconds: read the evidence, confirm the disposition, click Submit. That's
> the productivity model.
>
> Now — what you just watched was the `sourcing_ops_assistant` starting the case.
> The diagnosis came from a separate agent: the `price_variance_diagnostician`. In the
> labs, you're going to build both of those agents from scratch."

---

## Act 3 — Transition to Labs (1 minute)

**Return to the Orchestrate chat window and close the portal.**

> "A few things to notice before we start:
>
> First — the agent used three tools in that conversation: list_match_exceptions,
> lookup_match_exception, and start_variance_case. Those tool calls were defined by
> an OpenAPI spec. The description text on each operation is what told the agent when
> to use it. In Lab 2 you'll see what happens when those descriptions are bad.
>
> Second — VAR-1001 was the easy one. By design. In Lab 3 you'll hit VAR-1005, which
> has no clean answer. Your agent will return INDETERMINATE with confidence below 0.60.
> We'll talk about why that's the right answer.
>
> Third — the participant cards on your desk have your Sandbox ID and API key. Those
> are your credentials for the entire session. Your data is isolated from everyone
> else's. If something goes wrong, the facilitator can reset your sandbox in about
> five seconds without affecting anyone else.
>
> Participant cards, Lab 1 guide, and your browser — that's all you need.
> Let's start."

---

## Timing Reference

| Section | Target time |
|---|---|
| Scene setting | 1:30 |
| Turn 1 — list exceptions | 1:00 |
| Turn 2 — VAR-1001 details | 1:30 |
| Turn 3 — start variance case | 1:30 |
| BAW portal — case overview | 1:00 |
| BAW portal — Coach UI | 1:30 |
| Accept + transition | 1:00 |
| **Total** | **10:00** |

If you fall behind:
- Cut Turn 1 (the "how many exceptions" question) and start at Turn 2.
- Cut the portal overview and go straight to the Coach UI.
- Never cut the disposition step or the VAR-1005 preview — those are the pedagogical
  pivots for Labs 2 and 3.

---

## Recovery Lines

**If the tool call hangs for more than 15 seconds:**

> "The agent is still thinking — let me refresh while I explain what we'd expect to
> see here." Reload the tab. If it doesn't recover in 30 more seconds, switch to
> screen-sharing a pre-recorded walkthrough (save one in `notes/demo-screenshots/`).

**If the BAW portal URL doesn't open:**

> "In this environment, the portal URL is a stub — I'll show you the Coach UI directly."
> Open `notes/demo-screenshots/coach-ui.png` and show it fullscreen.

**If the Orchestrate chat returns an error:**

> "The agent is timing out on the live service — we'll continue in demonstration mode."
> Switch to fallback per `fallback.md`, then continue the demo using stub mode.
