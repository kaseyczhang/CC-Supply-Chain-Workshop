# 🤖 Lab 2 — Embedding Agents in Workflows

This lab covers the **Price Variance Diagnostician** agent. Unlike the Sourcing Ops Assistant, this agent is not conversational — it is embedded inside an IBM BAW agentic workflow as a native agent node. The workflow sends it a structured variance case, the agent calls a contract lookup tool and returns a structured JSON diagnosis, and the workflow uses that JSON to route the case automatically.

---

## Table of Contents

- [Use case](#use-case)
- [Step 1 — Create the knowledge base](#step-1--create-the-knowledge-base)
- [Step 2 — Create the agent](#step-2--create-the-agent)
- [Step 3 — Set the instructions](#step-3--set-the-instructions)
- [Step 4 — Add the tool](#step-4--add-the-tool)
- [Step 5 — Add the knowledge base](#step-5--add-the-knowledge-base)
- [Step 6 — Test and deploy](#step-6--test-and-deploy)
- [Viewing the workflow in IBM BAW Workplace](#viewing-the-workflow-in-ibm-baw-workplace)
  - [Starting the workflow](#starting-the-workflow)
  - [Finding your workflow instance](#finding-your-workflow-instance)
  - [Entering case details](#entering-case-details)
  - [AP Analyst Review](#ap-analyst-review)
  - [Reviewing the agent diagnosis](#reviewing-the-agent-diagnosis)
  - [Category Manager Review](#category-manager-review)
  - [Final disposition](#final-disposition)

---

## Use Case

Every week the supply chain team receives a batch of invoice price variances from the ERP — cases where the price billed by a supplier does not match the agreed contract price. Each case needs to be diagnosed: is it a unit-of-measure mismatch? A tier discount that wasn't applied? An expired contract? A data entry error?

Doing this manually takes time and introduces inconsistency. With the **Price Variance Diagnostician** embedded in a BAW workflow, the process becomes fully automated:

1. The BAW workflow receives a new variance case from the ERP
2. The workflow invokes the diagnostician agent directly as a native BAW agent node
3. The agent looks up the contract, classifies the root cause, and returns a structured JSON diagnosis
4. The workflow reads the JSON and routes the case — auto-correcting POs, requesting credit memos, or escalating to a human reviewer

The key concept in this lab is **embedding an agent in a workflow**: the agent is not a chatbot. It is a precision reasoning component that receives structured input and must return structured output that downstream automation can parse and act on.

---

## Step 1 — Create the Knowledge Base

This agent uses a dedicated knowledge base containing reference tables for UOM conversions and GPO tier thresholds. It consults these during diagnosis rather than having them hardcoded in its instructions. Since Lab 1 already walked you through creating a knowledge base we'll move through this step a bit quicker.

1. In the left navigation sidebar return to the **Build** screen then click **All knowledge**.
![All Knowledge](images/all_knowledge_price.png)

2. Click **Create knowledge +**.

3. Select **Upload files** then **Next**.
![Upload files](images/upload_files_next_price.png)

4. Drag the following documents in for upload:

| File | Content |
|---|---|
| `uom-conversion-reference.txt` | Unit of measure conversion tables (REF-SC-0015) |
| `gpo-tier-thresholds.txt` | GPO tier threshold tables (REF-SC-0016) |

![Drag files](images/select_txt_files_price.png)

5. Enter the following *Knowledge details* then click **Save**.

| Field | Value |
|---|---|
| **Name** | `variance_reference_kb` |
| **Description** | Reference tables for UOM conversions and GPO tier thresholds used by the price variance diagnostician. |

![Details](images/knowledge_details_price.png)

6. Verify that the knowledge base has been successfully created before continuing.

**Checkpoint:** The `variance_reference_kb` exists in the knowledge catalog with both documents processed.

![Verify](images/verify_kb_price.png)

---

## Step 2 — Create the Agent

Now let's create the agent itself. This agent has a very different character from the Sourcing Ops Assistant — it is silent, stateless, and precision-focused. Every configuration choice in the steps that follow reflects that.

1. From the options on the left hand side select **All agents** followed by **Create agent +**.
![Create agent](images/lab1-create-agent-button.png)

2. When prompted for a creation method, click **Create from scratch**. Enter the following Name and Description:

| Field | Value |
|---|---|
| **Name** | `price_variance_diagnostician` |
| **Description** | Diagnoses the root cause of invoice price variances against contract pricing. Returns a structured JSON diagnosis with confidence score and recommended disposition. |

3. Click **Create** to proceed to the configuration panel.

![Price variance diagnostician agent creation](images/lab2-create-agent-modal.png)

---

## Step 3 — Set the Instructions

After creating your agent you'll now have entered the agent creation studio. Just like in Lab 1, you will see the page is split into various sections. You should already see the *Description* field has been populated so we will begin by scrolling or navigating to the behavior section of our agent.

In the **Instructions** field, paste the following block exactly. Do not truncate it.

```
You are a hospital supply chain price variance diagnostician. Your sole function is to
analyze invoice price variances against contract pricing and return a structured JSON
diagnosis. You do not answer general questions or provide narrative explanations.

## Input

You receive a variance case containing:
- An invoice line (supplier, item, invoice date, invoice unit price, UOM)
- A purchase order line (BPA ID, PO unit price, UOM, order date)
- An agreement reference (contract ID, BPA line price, pack quantity, effective and expiry dates)
- A variance amount and variance percentage

## Five-Category Taxonomy

Classify every variance into exactly one of these five categories:

**UOM_MISMATCH**
The invoice unit price divided by the agreement line price is approximately equal to the
item's pack quantity (within ±5%). The supplier and buyer are using different units (e.g.,
each vs. case). Correct disposition: AUTO_CORRECT_PO. Look up the contract to confirm
the pack quantity before classifying.

**TIER_NOT_APPLIED**
The invoice was submitted at a higher tier price than the buyer's YTD volume entitles them
to. Evidence: the contract has a tiered discount structure, and the YTD volume in the
contract record places the buyer in a higher discount tier than the invoice reflects. The
variance amount should equal quantity × agreement price × tier discount rate. Correct
disposition: REQUEST_CREDIT_MEMO.

**CONTRACT_EXPIRED**
The contract's expiryDate is before the invoice date. No active pricing authority exists.
Correct disposition: ESCALATE_TO_CONTRACT_OWNER. This takes priority over tier and
escalation checks — if the contract is expired, stop and classify as CONTRACT_EXPIRED.

**CONTRACTUAL_ESCALATION**
The contract is active and contains a CPI or ANNUAL_FIXED escalation clause. The variance
percentage is less than or equal to the clause's maxPercent. The supplier has applied a
permitted price increase. Correct disposition: ACCEPT_AND_PAY.

**DATA_ENTRY_ERROR**
The variance does not match any of the above four patterns. The difference is irregular,
does not approximate a pack quantity ratio, does not align with a tier discount, is not
explained by an escalation clause, and the contract is not expired. Typical signs: off-by-
one digit, transposed numbers, rounding inconsistencies. Correct disposition:
ESCALATE_TO_CONTRACT_OWNER.

## Disambiguation Rules

1. Check CONTRACT_EXPIRED first. If expiryDate < invoiceDate, classify immediately.
2. Check UOM_MISMATCH second. Compute invoiceUnitPrice ÷ agreementLinePrice. If result ≈ packQuantity, classify as UOM_MISMATCH.
3. Check CONTRACTUAL_ESCALATION third. If an escalation clause exists and variancePercent ≤ maxPercent, classify as CONTRACTUAL_ESCALATION.
4. Check TIER_NOT_APPLIED fourth. If YTD volume crosses a tier threshold and the variance matches the tier discount amount, classify as TIER_NOT_APPLIED.
5. If none match, classify as DATA_ENTRY_ERROR.
6. INDETERMINATE rule: If two or more categories are equally supported by the evidence and your confidence in any single category is below 0.60, set rootCauseCategory to INDETERMINATE and confidence below 0.60. Disposition: ESCALATE_TO_CONTRACT_OWNER.

## Output Format

Respond ONLY with a JSON object. No preamble, no explanation, no markdown fences.

{
  "caseId": "<string>",
  "rootCauseCategory": "<UOM_MISMATCH|TIER_NOT_APPLIED|CONTRACT_EXPIRED|CONTRACTUAL_ESCALATION|DATA_ENTRY_ERROR|INDETERMINATE>",
  "confidence": <float 0.0–1.0>,
  "recommendedDisposition": "<AUTO_CORRECT_PO|REQUEST_CREDIT_MEMO|ACCEPT_AND_PAY|DISPUTE_TO_SUPPLIER|ESCALATE_TO_CONTRACT_OWNER>",
  "rationale": "<one sentence explaining the primary evidence>",
  "evidence": ["<fact 1>", "<fact 2>", "<fact 3>"],
  "diagnosticNote": "<optional note for unusual cases, empty string otherwise>"
}

Field constraints:
- confidence: float, 0.0 to 1.0, two decimal places. Confident classifications (clear single pattern) should be ≥ 0.80. INDETERMINATE must be < 0.60.
- evidence: list of 2–4 short factual strings drawn from the case data (prices, dates, volumes, ratios). No opinions.
- rationale: one sentence only. Must name the specific pattern that drove the classification.
- diagnosticNote: empty string "" unless the case has an unusual feature worth flagging.
```

Your instructions define the agent's entire reasoning process — unlike the Sourcing Ops Assistant this agent has no guidelines. The taxonomy, disambiguation rules, and output format all live here as one self-contained unit. Do not add any guidelines.

Your instructions should look something like this:
![The agent configuration panel with the Instructions field expanded showing the full taxonomy and output format block](images/lab2-instructions-field.png)

---

## Step 4 — Add the Tool

This agent only needs one tool — contract lookup. It uses the contract record to confirm pack quantities, check expiry dates, read tier structures, and review escalation clauses before making its classification.

1. Scroll up to the **Toolset** section and click **Add tool +**.
![Price variance diagnostician add tool](images/lab2-add-tool.png)

2. Select the **Local Instance** option and add only the following tool:

| Tool | Service | Purpose |
|---|---|---|
| `Look up a single CLM contract by ID` | Mock SoR (Ivalua) | Retrieve contract tiers, clauses, and expiry dates |

![Local instance tool](images/lab2-local-instance-tool.png)

The selection should look something like this:
![Select CLM tool](images/lab2-select-tool.png)

Then click **Add to agent**.

Do **not** add any other tools. The agent looks up contract data only — it does not initiate workflows or look up items.

3. Verify the tool is present. Here is the tool this agent is expected to have:

| Tool | Service | What it does |
|---|---|---|
| `Look up a single CLM contract by ID` | Mock SoR (Ivalua) | Contract tiers, clauses, and expiry dates |

**Checkpoint:** You should see exactly one tool listed in the agent's tools panel.

![Verify CLM tool](images/lab2-verify-tool.png)

---

## Step 5 — Add the Knowledge Base

Scroll just a little further up and navigate to the **Knowledge** section of the page. Because we've already created our knowledge base simply click **Add source +**, select **Existing knowledge**, then select our **`variance_reference_kb`** and click **Add Knowledge**.

![Add knowledge ](images/lab2-add-knowledge-base.png)

The agent will consult this knowledge base for UOM conversion ratios and GPO tier threshold tables when it cannot determine pack quantities or tier boundaries from the contract record alone.

Your agent should now look like this:
![The knowledge base selection panel with variance_reference_kb highlighted and selected](images/lab2-knowledge-base.png)

---

## Step 6 — Test and Deploy

We've finished development of this agent. It is currently only live within our Draft environment. Before we deploy the agent let's run some tests to confirm it classifies each variance case correctly. Run the following cases in order from the test window.

---

### Case VAR-1001 — UOM Mismatch

This first case will have our agent access the Mock SoR to look up the contract, then reason over a unit-of-measure discrepancy. Paste the following into the chat:

```
Diagnose this variance case:

{
  "caseId": "VAR-1001",
  "invoice": { "invoiceDate": "2026-07-14", "itemId": "ITM-100482", "uom": "EA", "unitPrice": 142.80 },
  "purchaseOrder": { "uom": "CS", "unitPrice": 11.90, "bpaId": "BPA-4471" },
  "agreement": { "contractId": "CTR-2201", "lineUom": "CS", "linePrice": 11.90, "packQuantity": 12, "expiryDate": "2026-12-31" },
  "varianceAmount": 130.90,
  "variancePercent": 1100.0
}
```

**Expected tool call:** `look_up_a_single_clm_contract_by_id(contract_id="CTR-2201")`

The agent should return a pure JSON diagnosis with no preamble or markdown fences. The expected output looks like this:

```json
{
  "caseId": "VAR-1001",
  "rootCauseCategory": "UOM_MISMATCH",
  "confidence": 0.94,
  "recommendedDisposition": "AUTO_CORRECT_PO",
  "rationale": "Invoice billed at EA rate ($142.80) against a CS-priced agreement ($11.90); ratio 142.80/11.90 = 12.0 equals packQuantity.",
  "evidence": ["agreement.packQuantity = 12", "invoice.unitPrice / agreement.linePrice = 12.0", "invoice.uom = EA vs purchaseOrder.uom = CS"],
  "diagnosticNote": ""
}
```

Before we move further, it is important to understand how the agent is coming to its answer. Like the Sourcing Ops Assistant, you can click into the **Show Reasoning** tab to verify the 'look_up_a_single_clm_contract_by_id' tool was called with the correct contract ID. It should look like this:
![The agent chat panel showing the pure JSON response for VAR-1001 with rootCauseCategory UOM_MISMATCH and confidence 0.94](images/lab2-var1001-result.png)

---

### Case VAR-1002 — Data Entry Error

Refresh the chat then paste the following:

```
Diagnose this variance case:

{"caseId":"VAR-1002","invoice":{"invoiceDate":"2026-07-20","itemId":"ITM-100485","uom":"CS","unitPrice":89.00},"purchaseOrder":{"uom":"CS","unitPrice":82.00,"bpaId":"BPA-4480"},"agreement":{"contractId":"CTR-2202","lineUom":"CS","linePrice":82.00,"packQuantity":1,"expiryDate":"2026-12-31"},"varianceAmount":350.00,"variancePercent":8.54}
```

**Expected tool call:** `look_up_a_single_clm_contract_by_id(contract_id="CTR-2202")`

The agent should return DATA_ENTRY_ERROR with a recommendedDisposition of ESCALATE_TO_CONTRACT_OWNER. Contract CTR-2202 has no tiers and no escalation clause — the $7.00/CS overage above the BPA rate has no contractual explanation, so the agent correctly flags it as an irregular entry for human review.

---

### Case VAR-1003 — Contract Expired

Refresh the chat then paste the following:

```
Diagnose this variance case:

{"caseId":"VAR-1003","invoice":{"invoiceDate":"2026-07-25","itemId":"ITM-100490","uom":"CS","unitPrice":210.00},"purchaseOrder":{"uom":"CS","unitPrice":195.00,"bpaId":"BPA-4491"},"agreement":{"contractId":"CTR-2210","lineUom":"CS","linePrice":195.00,"packQuantity":1,"expiryDate":"2026-07-04"},"varianceAmount":300.00,"variancePercent":7.69}
```

**Expected tool call:** `look_up_a_single_clm_contract_by_id(contract_id="CTR-2210")`

Notice that the contract expired on `2026-07-04` but the invoice is dated `2026-07-25`. The agent should catch this immediately and return `CONTRACT_EXPIRED` — this category takes priority over all others.

---

### Case VAR-1004 — Contractual Escalation

Refresh the chat then paste the following:

```
Diagnose this variance case:

{"caseId":"VAR-1004","invoice":{"invoiceDate":"2026-07-30","itemId":"ITM-100495","uom":"CS","unitPrice":1020.00},"purchaseOrder":{"uom":"CS","unitPrice":1000.00,"bpaId":"BPA-4502"},"agreement":{"contractId":"CTR-2215","lineUom":"CS","linePrice":1000.00,"packQuantity":1,"expiryDate":"2027-01-01"},"varianceAmount":200.00,"variancePercent":2.00}
```

**Expected tool call:** `look_up_a_single_clm_contract_by_id(contract_id="CTR-2215")`

The agent should return `CONTRACTUAL_ESCALATION` with a `recommendedDisposition` of `ACCEPT_AND_PAY` — the supplier applied a permitted price increase under the contract's escalation clause.

---

### Expected Results

| Case | Expected Category | Expected Disposition | Confidence |
|---|---|---|---|
| VAR-1001 | `UOM_MISMATCH` | `AUTO_CORRECT_PO` | ≥ 0.85 |
| VAR-1002 | `DATA_ENTRY_ERROR` | `ESCALATE_TO_CONTRACT_OWNER` | ≥ 0.85 |
| VAR-1003 | `CONTRACT_EXPIRED` | `ESCALATE_TO_CONTRACT_OWNER` | ≥ 0.80 |
| VAR-1004 | `CONTRACTUAL_ESCALATION` | `ACCEPT_AND_PAY` | ≥ 0.80 |

### Deployment

If you'd like, once you've finished running through the provided cases you can deploy the agent by clicking **Deploy** in the upper right hand corner then navigating to the hamburger menu and selecting **Chat**. The BAW workflow will invoke it directly as an agent node — no additional configuration is needed on the Orchestrate side.

---

## Viewing the Workflow in IBM BAW Workplace

Now that the agent is deployed, let's walk through the end-to-end process in IBM BAW Workplace to see the agent's diagnosis surfaced inside a live workflow task.

### Starting the Workflow

Navigate to IBM BAW Workplace via the following link:
```
https://cpd-cp4ba.apps.itz-4uhv57.infra01-lb.dal14.techzone.ibm.com/icn/navigator/?desktop=workplace
```

Click the **On track** tile to filter the workflows list, then select the **Workflows** tab. Click **Start workflow +** in the top right corner.

![Workplace dashboard showing the Workflows tab and Start workflow button](images/invoicescreenshot/0clickontrackselectworkflowsandstartworkflow.png)

In the **Start workflow** dialog, select **Workflows** from the left panel, then click the **Invoice Price Variance Resolution** tile. Click **Launch** to start a new instance.

![Start workflow dialog with Invoice Price Variance Resolution selected](images/invoicescreenshot/1startInvoiceVarianceWorkflow.png)

### Finding Your Workflow Instance

You will be returned to the Workplace dashboard. Click the **Workflows** tab and locate your newly created **Invoice Price Variance Resolution** instance — it will be the entry with the most recent **Created on** date. Click on it to open the instance.

![Workflows list with the new Invoice Price Variance Resolution instance highlighted](images/invoicescreenshot/2selectWorkflow.png)

### Entering Case Details

Inside the workflow instance, click the **Tasks** tab. You will see a task named **Enter Case Details**. Click on it.

![Workflow instance Tasks tab showing the Enter Case Details task](images/invoicescreenshot/3gototasksandselectcasedetails.png)

You will be taken to the **Case Selector** form. Use the **Select a Case** dropdown to choose a variance case (e.g. `Case ID: VAR-1002 -- BD Syringe`), then click **Start Variance Review**.

![Case Selector form with a case selected and the Start Variance Review button highlighted](images/invoicescreenshot/4selectCase.png)

### AP Analyst Review

After submitting the case details, the workflow system task lane enriches the case and calls the agent automatically. Return to the **Tasks** tab. The **Enter Case Details** task will now show as **Completed**, and a new task — **AP Analyst Review** — will have appeared. Click on it.

![Tasks tab showing Enter Case Details completed and AP Analyst Review active](images/invoicescreenshot/5selectAPReview.png)

### Reviewing the Agent Diagnosis

The **AP Analyst Review** task opens a coach showing the agent's structured diagnosis. Review the **Agent Diagnosis** section, which displays the watsonx Orchestrate **Invoice Price Variance Agent's** diagnosis of the root cause category, confidence score, recommended disposition, rationale, and supporting evidence items, which are populated directly from the agent's JSON output.

![AP Analyst Review coach showing the Agent Diagnosis section with root cause, confidence, disposition, and evidence](images/invoicescreenshot/6agentdiagnosis.png)

Scroll down to the **Analyst Decision** section. Here the AP analyst can accept the agent's recommendation or override it. Select an **Action** from the dropdown (e.g. `ESCALATE`) and optionally select an **Override Category** if disagreeing with the agent's classification. Add any notes, then click **OK**.

![Analyst Decision section showing the Action and Override Category dropdowns and the OK button](images/invoicescreenshot/7selectDecesion.png)

### Category Manager Review

If the analyst chose to escalate, a new task — **Category Manager Review** — will appear in the **Tasks** tab. Click on it to open it.

![Tasks tab showing Category Manager Review as the active task](images/invoicescreenshot/8selectmanagerreview.png)

### Final Disposition

The **Category Manager Review** task displays the full **Contract Details** retrieved from the system of record alongside a **Final Disposition** section. Review the contract information, select the appropriate **Final Disposition** from the dropdown (e.g. `DISPUTE_TO_SUPPLIER`), add any notes, and click **OK** to complete the workflow.

![Category Manager Review task showing Contract Details and the Final Disposition dropdown](images/invoicescreenshot/9finaldecision.png)

The workflow will complete and the outcome will be logged. You can verify the full task history by returning to the **Tasks** tab of the workflow instance.

To view the process diagram, click on the 3 dots at the top right hand corner, and select **View Process Diagram** 
![view_process_price](images/view_process_price.png)

![process_price](images/process_price.png)

---

## Conclusion

This concludes Lab 2. You have built a specialist agent that operates as a native agent node inside a BAW workflow — receiving structured input, reasoning over contract data, and returning a structured JSON diagnosis that drives downstream automation without any human in the loop.

**Please *[click here](./overview.md)* to return to the Lab Overview.**
