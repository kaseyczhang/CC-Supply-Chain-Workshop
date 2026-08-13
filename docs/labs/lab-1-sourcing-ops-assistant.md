# 🔧 Lab 1 — Using Workflows as Tools

This lab covers the **Sourcing Ops Assistant** agent. You will use the watsonx Orchestrate low-code Agent Builder to create an agent that calls IBM BAW procurement workflows as tools — letting supply chain staff trigger multi-step business processes directly from a chat interface.

---

## Table of Contents

- [Use case](#use-case)
- [Step 1 — Connect to the Mock SoR](#step-1--connect-to-the-mock-sor)
- [Step 2 — Import the Mock SoR tools](#step-2--import-the-mock-sor-tools)
- [Step 3 — Connect to the BAW MCP server](#step-3--connect-to-the-baw-mcp-server)
- [Step 4 — Create the knowledge base](#step-4--create-the-knowledge-base)
- [Step 5 — Create the agent](#step-5--create-the-agent)
- [Step 6 — Add Behavior instructions](#step-6--add-behavior-instructions)
- [Step 7 — Add tools](#step-7--add-tools)
- [Step 8 — Add the knowledge base](#step-8--add-the-knowledge-base)
- [Step 9 — Add guidelines](#step-9--add-guidelines)
- [Step 10 — Set welcome content and starter prompts](#step-10--set-welcome-content-and-starter-prompts)
- [Step 11 — Test and deploy](#step-11--test-and-deploy)

---

## Use Case

We need to respond quickly to shortages and backorders. Currently this means logging into multiple systems — the item master, the contract system, and the BAW workflow portal — to gather information and start the right process.

With the **Sourcing Ops Assistant**, everything can be done from one chat interface:
- Look up any item or contract by ID or description
- Start an Item Onboarding or Substitution Review workflow without leaving the chat

The key concept in this lab is **workflows as tools**: the IBM BAW procurement workflows are exposed as MCP tools via the IBM BAW MCP server, and the agent selects and invokes them the same way it selects any other tool.

---

## Step 1 — Connect to the Mock SoR

The Mock SoR (System of Record) stands in for the hospital's Oracle item master and Ivalua contract management system. In order for your agent to interact with these systems it will require the necessary authentication to do so. You will provide this through a "Connection".

1. In the upper left corner, click the hamburger menu. Select **Manage**, then **Security** from the drop down.
![Selection of security from drop down.](images/security_drop_down_selection.png)

2. Click **Connections** followed by **Add connection +**.
![Add connection button](images/add_connections_button.png)

3. Enter the details below into the corresponding fields:.

**First Screen**

| Field | Value |
|---|---|
| **Connection ID** | `workshop_mock_sor` |
| **Display name** | `mock sor connection` |

**Draft Connection Details**

| Field | Value |
|---|---|
| **Authentication type** | API Key |
| **Server URL** | *https://mock-sor.2d84htmsj69n.ca-tor.codeengine.appdomain.cloud* |
| **API Key Location** | header |
| **API key** | *prod-sor-key* |
| **Credential Type** | Team credentials |

It should look something like this:
![Connection Details](images/draft_connection_mock_sor.png)

**Live Connection Details**

*Repeat for Live Connection*

| Field | Value |
|---|---|
| **Authentication type** | API Key |
| **Server URL** | *https://mock-sor.2d84htmsj69n.ca-tor.codeengine.appdomain.cloud* |
| **API Key Location** | header |
| **API key** | *prod-sor-key* |
| **Credential Type** | Team credentials |


**Checkpoint:** The `workshop_mock_sor` connection should appear in your connections list.

![Successful Connection](images/mock_sor_connection.png)

---

## Step 2 — Import the Mock SoR Tools

With the connection in place, import the OpenAPI spec that defines the item and contract lookup tools.

1. Once again select the hamburger menue in the upper lefthand corner. This time select  **Build** from the menu.
![Build Menu](images/build_menu_selection.png)

2. Select **OpenAPI tools** followed by **Create tool**.
![All Tools](images/all_tools_selection.png)

3. Select **OpenAPI** as the mthod of adding your tool then drag or select the file: **`mock-sor-tools.openapi.json`** *(provided by facilitator)*.

4. You should see a list of tools defined by this document. Select the following tools then click **Next**:

| Tool (operation ID) | What it does |
|---|---|
| `Look up an item by item ID` | Retrieves an item master record by item ID |
| `Search items by description text` | Fuzzy-searches items by description text |
| `Look up a single CLM contract by ID` | Retrieves contract status, tiers, and clauses |

Your selection should look like the following:
![Mock SOR tool selection](images/mock_sor_tool_upload.png)


5. From the available connections find the `mock sor connection` we made earlier and select it.
![Mock SOR connection selection](images/mock_sor_connection_select.png)

6. Verify the tools now appear in the list of all tools.

It should look something like this:
![Mock SOR tools successfuly uploaded](images/mock_sor_tools_success.png)


**Checkpoint:** All three tools appear in your tools list and show the `workshop_mock_sor` connection as their source.

---

## Step 3 — Connect to the BAW MCP Server

The IBM BAW MCP server exposes BAW workflow processes as callable tools. You will connect your Orchestrate tenant to it using the connection details provided below.

1. In the upper left corner, once again click the hamburger menu. Select **Manage**, then **Security** from the drop down.
![Selection of security from drop down.](images/security_drop_down_selection.png)

2. Click **Connections**, followed by **+ Add connection**.
We will once again need to define a connection but this time with authentication details for our BAW instance.

3. Enter the details below into the corresponding fields:.

**First Screen**

| Field | Value |
|---|---|
| **Connection ID** | `baw-mcp-connection` |
| **Display name** | `baw mcp connection` |

**Draft Connection Details**

| Field | Value |
|---|---|
| **Authentication type** | Key Value Pair |
| **Key 1** | ENDPOINT |
| **Value 1** | https://cpd-cp4ba.apps.itz-4uhv57.infra01-lb.dal14.techzone.ibm.com/bas |
| **Key 2** | API_KEY |
| **Value 2** | ZenApiKey Y3BtYW5hZ2Vyc2VydmljZTpOTzB1djIwZncxQmNBYjlPUkJZVzhRUXJmSGlxUm1DRGZ4eGJZdmtm |
| **Credential Type** | Team credentials |

It should look something like this:
![Connection Details](images/draft_connection_baw_mcp.png)

**Live Connection Details**

*Repeat for Live Connection*


**Checkpoint:** The `baw mcp connection` connection appears in your connections list. 

---

## Step 4 — Create the Knowledge Base

The agent uses a knowledge base to answer supply chain policy questions dynamically without embedding policy text in its instructions. You will create it by uploading the provided policy documents.

1. In the left navigation sidebar return to the **Build** screen then click **ALL knowledge**.
![All knowledge select](images/all_knowledge.png)

2. Click **Create knowledge +**.

3. You will see multiple connection options, we will select **Upload files** then **Next**:
![Connection Details](images/upload_files.png)

4. Drag the applicable documents here for upload.

| File | Content |
|---|---|
| `contract-to-bpa-sop.txt` | Contract-to-BPA conversion rules |
| `gpo-tier-policy.txt` | GPO tier discount structures |
| `substitution-policy.txt` | Clinical substitution requirements |
| `value-analysis-charter.txt` | Value analysis intake procedures |
| `supplier-scorecard-summary.txt` | Supplier performance standards |

4. Enter the following *Knowledge details* then click **Save**.

| Field | Value |
|---|---|
| **Name** | supply_chain_policy_kb |
| **Description** | Hospital supply chain policies covering contract-to-BPA conversion, GPO tier structures, value analysis intake, clinical substitution rules, and supplier performance. |

5. Verify that the knowledge base has been successfuly created. 
It should look something like this:
![Connection Details](images/supply_chain_kb.png)

**Checkpoint:** The `supply_chain_policy_kb` exists in the knowledge catalog. 

---

## Step 5 — Create the Agent

It's finally time to create our agent. 

1. From the options on the left hand side select **All agents** followed by **Create agent +**.
![Create agent](images/lab1-create-agent-button.png)

2. When prompted for a creation method, click **Create from scratch**. Enter the following Name and Description:

| Field | Value |
|---|---|
| **Name** | sourcing_ops_assistant |
| **Description** | Hospital supply chain operations assistant. Handles item lookups, contract queries, shortage responses, and initiates procurement workflows. Knows hospital supply chain policy and can start item onboarding and substitution review workflows. |


3. Click **Create** to proceed to the configuration panel

![Sourcing Ops agent creation](images/sourcing_ops_create.png)

---

## Step 6 — Add Behavior Instructions

After creating your agent in the previous step you'll now have entered the agent creation studio. On the left you'll see that this page is split into various sections where we will provide our agent with the knowledge and tools we created earlier as well as new sections where we can define our agent's behavior and how it is consumed. You should already see the *Description* field has been populated so we will begin by scrolling or navigating to the behavior section of our agent.

In the **Instructions** field, paste the following block exactly. Do not truncate it.

```
You are a hospital supply chain operations assistant. Your role is to help supply chain staff
look up item and contract information, respond to supply shortages and backorders, and
initiate procurement workflows.

You have access to the hospital item master (Oracle) and contract management system (Ivalua)
through lookup tools, and can start IBM BAW workflows for item onboarding and clinical
substitution review via the BAW MCP server.

For the process portal URL, always output this: https://cpd-cp4ba.apps.itz-4uhv57.infra01-lb.dal14.techzone.ibm.com/bas/Workplace

When answering questions:
- For item questions: always use lookup_item if you have an item ID, or search_items if you only
  have a text description
- For contract questions: use lookup_contract with the contract ID
- For workflow questions: direct them to the BAW Process Portal to check status directly
- For shortages or backorders: check clinical use and patient contact status before recommending action. Offer to initiate the relevant workflows for them.

Always be specific about item IDs, contract IDs, and instance IDs in your responses.
Confirm workflow actions before initiating them.
```

Your instructions will define how your agent acts, both broadly and in specific situations. This is the prompt our agent functions off. You'll notice we instruct it on how and when to use various tools and knowledge we will be connecting to the agent. 

Your instrcutions should look something like this:
![sourcing ops instructions field](images/sourcing_ops_instructions.png)

---

## Step 7 — Add Tools

Now that our agent has instructions to define its behavior, it's time to add our toolset. Scroll up to the **Toolset** section of your agent. You will see a section for *Agents* and a section for *Tools*. For today we won't be utilizing any subagents so we can ignore that section. 

1. Start by selecting the **Add tool +** button.
![sourcing ops add tool](images/sourcing_ops_add_tool.png)

2. Select the **Local Instance** option. This is where we can find all the tools we've previously uploaded.

3. Select the three tools we uploaded previously: `Look up a single CLM contract by ID`, `Look up an item by item ID`, and `Search Items by description text`. Then click **Add to agent**.

The selection should look something like this:
![sourcing ops add tool](images/sourcing_ops_tool_selection.png)

4. Next lets onboard the tools from BAW's MCP server. Once again click the **Add tool +** button. This time select **MCP server** followed by **Add MCP server +**.
![add MCP server](images/add_mcp_server.png)

5. Select **Local MCP server** and populate the following fields:

| Field | Value |
|---|---|
| **Server name** | `baw-mcp` |
| **Install command** | *uvx --from git+https://github.com/ibmbpm/ibm-baw-mcp-server ibm-baw-mcp-server* |
| **Connection** | `baw mcp connection` |

6. Select the `baw-mcp:IPVR_wxOBAW_newitemonboarding` and `baw-mcp:IPVR_wxOBAW_substitutionreview` tools from the available list of tools.

The selection should look like this:
![MCP tool selection](images/mcp_tool_selection.png)

7. Verify all tools are present. Here is a llist of the tools this agent is expected to have:

| Tool | Service | What it does |
|---|---|---|
| `Look up an item by ID` | Mock SoR (Oracle) | Item master record by item ID |
| `Search items by description text` | Mock SoR (Oracle) | Fuzzy search items by description text |
| `Look up a single CLM contract by ID` | Mock SoR (Ivalua) | Contract status, tiers, clauses |
| `baw-mcp:IPVR_wxOBAW_newitemonboarding` | BAW MCP | Start a W2 Item Onboarding workflow |
| `baw-mcp:IPVR_wxOBAW_substitutionreview` | BAW MCP | Start a W3 Substitution Review workflow |

**Checkpoint:** You should see exactly 5 tools listed in the agent's tools panel.
![All_5_Tools](images/all_5_tools.png)

---

## Step 8 — Add the Knowledge Base

Once again scroll just a little further up and navigate to the **Knowledge** sectiion of the page. Because we've already created our knowledge base simply click **Add source +**, select **Existing knowledge**, then select our **`supply_chain_policy_kb`** and Add Knowledge.

The agent will query this knowledge dynamically when answering policy questions — you do not need to embed policy content in the instructions.

Your agent should now look like this:
![supply chain kb uploaded](images/sourcing_ops_kb.png)

---

## Step 9 — Add Guidelines

We have now established the core of our agent. It has instructions on how to behave, tools to take actions on our behalf, and knowledge to inform its answers to policy questions. Functionaly our agent has everything it needs to meet the goals we set for it, however, there is one final layer we can add to ensure our agent is aligned to our goals: *Guidelines*. Guidelines are like instructions, but slightly more structured and targeted. They are a type of governance that function on an if/then method of execution and use LLMs to judge whether our agent is performing as intended, correcting the behavior when necessary. Let's define some now.  

**Adding Guidelines**
To add a new guideline first navigate back down the page to the **Behavior** section. From there click the **Add Guideline +** button and define the *Name*, *Condition*, and *Action* in natural language then simply click **Save**. Add each of the guidelines defined below.

**Example Guideline**
![Sourcing ops guidelines](images/sourcing_ops_guideline_example.png)

### Guideline 1 — Clinical Safety Check

| Field | Value |
|---|---|
| **Name** | `Clinical safety check` |
| **Condition** | The user reports a shortage, recall, or backorder |
| **Action** | Check whether the item is clinical or patient-contact before proposing action. State that clinical sign-off is required if the item is clinical or patient-contact. |

### Guideline 2 — Workflow Confirmation

| Field | Value |
|---|---|
| **Name** | `Workflow confirmation` |
| **Condition** | The user asks to start any workflow |
| **Action** | Confirm the specific action and item with the user before invoking the tool. |

### Guideline 3 — Instance ID Reporting

| Field | Value |
|---|---|
| **Name** | `Instance ID reporting` |
| **Condition** | A workflow has been started |
| **Action** | Always report the returned instance ID and portal URL to the user. |

### Guideline 4 — Item Search First

For this guideline you will additionally select the **Use a tool** option then select the listed tool before saving.

| Field | Value |
|---|---|
| **Name** | `Item search first` |
| **Condition** | The user asks about an item by description rather than ID |
| **Action** | Invoke `Search items by description` first to find the item ID before calling other tools. |
| **Tool** | `Search items by description` |


### Review the Guidelines:
After you are done, your guidelines should match the following:
![Sourcing ops guidelines](images/sourcing_ops_guidelines.png)

---

## Step 10 — Set Welcome Content and Starter Prompts

With all functional components defined the only thing left to do is provide some quality of life changes. In this section we will customize how our agent greets its users and the 3 starter prompts that will appear to let the user know what type of functionality our agent has. Navigate back to the very top of the page where you will find the **Profile** section.

### Welcome Message

Set the welcome message to the following:
```
Welcome to the Supply Chain Operations Assistant. I can help you look up items and contracts, respond to shortages, and start procurement workflows.
```

### Starter Prompts

Replace the existing prompts with these:

**Tile 1:**
`What items match the description for gauze sponge 4x4 sterile?`

**Tile 2:**
`We have a backorder on ITM-100484, quantity 3. What should we do?`

**Tile 3:**
`I need to onboard a new item from Medline for the Main Campus pharmacy.`

### Testing Window Confirmation
Once you refresh the testing window to the right you should see your new message and prompts appear.
![sourcing ops testing window](images/sourcing_ops_welcome.png)

---

## Step 11 — Test and Deploy

We've finished development of this agent. It is currently only live within our Draft environment. Before we deploy the agent lets run some tests to see how the agent functions. Run the following scenarios in order from the test window.


### Scenario 1 — Item Lookup by ID

Type or paste:

```
What are the details of ITM-100482?
```

This question will see our agent accessing our mock SoR system. Check that the response is in line with the expectation below.

**Expected tool call:** `look_up_an_item_by_item_id(path_item_id="ITM-100482")`

**Expected response (representative):**
> ITM-100482 is a Gauze Sponge 4x4 Sterile (Medline Industries). It is stocked as Case (CS) with a pack quantity of 12. This item is marked clinical use and patient-contact.

Before we move further, it is important to understand how the agent is coming to its answer. We can see this in its *Reasoning*. Whenever an agent uses a tool or knowledge the reasoning will be viewable by the user to see what was used and how. For this test question it should look like this:
![sourcing ops reasoning](images/sourcing_ops_reasoning.png)

---

### Scenario 2 — Description-Based Item Search

Refresh the chat then type or paste:

```
We need sterile gauze 4x4.
```

**Expected tool call:** `search_items_by_description_text(q="sterile gauze 4x4")`

This time the agent should have used its search by description rather than by ID. Confirm this by viewing the reasoning.

---

### Scenario 3 — Backorder Response (Clinical Sign-Off Required)

We will now have our agent interact with BAW and kick off a workflow. Type or paste:

```
I need to handle a backorder of 3 units of ITM-100484.
```

**Expected tool call:** `lookup_item(itemId="ITM-100484")`

**Expected response (representative):**
> The item ITM‑100484 (Examination nitrile large powder‑free gloves, 100 per box) is flagged as patient‑contact (and therefore a clinical item). Because it is a clinical/patient‑contact product, any back‑order handling must first obtain clinical sign‑off before proceeding with an alternative source or substitution. Shall I start the W3 workflow?

After you reply "Yes, proceed":

**Expected tool call:** `bawmcp:IPVR_wxOBAW_substitutionreview(...)`

The agent then reports the instance ID and portal URL.

![Workplace portal workflows tab](images/backorder_agent_output_with_url.png)



#### Viewing the workflow and tasks in IBM BAW Workplace
Click on the portal URL in the agent's response to be re-directed to the BAW Workplace portal. Click on the **Workflows** tab.
From this view, click on the **Created on** column to sort from most recently created workflows to least recently created workflows. Select on the most recently created workflow (top row)

![sort](images/sort.png)

Within the workflow instance, click on the **Tasks** tab. You will see a task named **"Clinical Reviewer Approval"**. Click on this task. A pop-up message will appear notifying you that you have been assigned this task, click **Claim** to be taken to the task.
![Clinical Reviewer task](images/clinical_reviewer_task_open.png)

![Claim task](images/claim_task_backorder.png)


Select the affected location item row, and select the substitute candidate with stock available. Then scroll down, review the substitution criteria, and provide a quick note on justification for approval (optional). Then, click the green **Approve** button at the bottom of the page.

![Select items](images/select_backorder_items.png)
![Approval justification](images/approval_justification_review.png)


Once you hit **Approve**, it will take you back to the portal page, and the next task, **Notify Units** will appear in the dashboard. Go ahead and click on this task. Again, click **Claim** to be taken to the task.

![Click notify units](images/back_notify_units.png)
![Claim task](images/claim_task_backorder.png)


You will be taken to a page with backorder request details, as well as purchase requisition details. Review each section, and then scroll down to the **Notify Units** section. This section contains an email draft detailing the original item, requisition, and the approved substitute for the manager to review and/or approve. After reviewing the email, click send email.

![Notify units email](images/notify_units_email.png)


You will be taken back to the workflow dashboard, and the page should update to reflect that the workflow has been completed. 
![backorder workflow complete](images/workflow_completed_backorder.png)


Congratulations! You have just submitted a backorder substitution request. To view the process diagram, click on the 3 dots at the top right hand corner, and select **View Process Diagram** 

![view_process_back](images/view_process_back.png)

![process_back](images/process_back.png)

---

### Scenario 4 — New Item Onboarding

Now let's have the agent call our `Item Onboarding` workflow. Type or paste:

```
I need to onboard a new item.
```

You will be asked to provide details of the item you wish to onboard. Provide the following response:

```
Item description: Sterile gauze sponge 4x4 non-woven 12 per pack — MED-G44NW
Supplier name: Medline
Supplier catalog number: MED-G44NW
Clinical use: Yes
Patient contact: Yes
Estimated annual volume: 500
UOM: BX
Business justification: Standard OR consumable required for new procedure room opening Q3. Current stock insufficient to cover projected surgical volume.
Name: Jane Smith
Email: jane.smith@hospital.org
Department: OR
Facility: Main Campus
```

**Expected tool call:** `bawmcp:IPVR_wxOBAW_newitemonboarding(...)`

The agent should then report the instance ID and portal URL where the workflow can be found. 

![Show Report](images/report_instance_id_source.png)

#### Viewing the workflow and tasks in IBM BAW Workplace
Like you did for Scenario 3 (Backorder Response), click on the portal URL in the agent's response to be re-directed to the BAW Workplace portal. Click on the **Workflows** tab.
From this view, click on the **Created on** column to sort from most recently created workflows to least recently created workflows. Select on the most recently created workflow (top row)

![sort](images/sort.png)


From the workflow instance, click into the **Tasks** tab. There will be a **Value Analysis Review** task. Click on this task, then click **Claim Task** to open the user task.

![tasks_value_analysis_review](images/tasks_value_analysis_review.png)
![claim_task_new](images/claim_task_new.png)


You will see a form with the **Item Onboarding Request** description and supplier name. Select **Approve New** from the **Value Analysis Decision** drop down menu, then optionally add a comment in the **Value Analysis Comments** text field. Click **Submit**

![fill_in_VA_decision_comments_hit_submit](images/fill_in_VA_decision_comments_hit_submit.png)


This will take you back to the workflow instance task dashboard and the page will refresh with a new **Item Master Steward Review** task. Click on it and once again click **Claim Task** to open the task view.

![item_master_steward_review](images/item_master_steward_review.png)

This will take you to a page with **Request Summary** details, including a description of the requested new item, the supplier information, the facility, as well as the **Value Analysis** comments you provided in the previous task.

![request_summary](images/request_summary.png)

Scroll down to view the **Item Master Fields**, which shows the Manufacturer details, the commodity class, the UNSPSC code, GTIN number, and UOM. At the bottom there is a drop down menu for the **Steward Decision**. This is where the steward can, after reviewing the previous information shown, either approve and create the request for the new item to be onboarded, or send it back to Value Analysis review.

![select_submit](images/select_submit.png)


Select **Approve and Create Request**, and then click **OK** to submit the request to onboard the new item. This will take you back to the workflow instance dashboard, and you should see that the workflow has been completed!

![select_approve_create_request](images/select_approve_create_request.png)

![wf2_complete](images/wf2_complete.png)


Congratulations! The new item request has been submitted. From here it will go through a BPA coverage check and if a BPA is found, the BPA details will be linked to the new item, and the requester will be notified of the final status. To view the process diagram, click on the 3 dots at the top right hand corner, and select **View Process Diagram** 
![view_process_new](images/view_process_new.png)

![process_new](images/process_new.png)






### Deployment

If you'd like, once you've finished running through the provided scenarios you can deploy the agent and continue testing from the main **Chat** interface. You can do this by simply clicking **Deploy** in the upper right hand corner then navigating to the hamburger menu and selecting **Chat**.

First click **Deploy** in the upper right hand corner:
![Click Deploy](images/click_deploy_source.png)

Confirm all the tools and knowledge bases look correct, and click **Deploy** again:
![Click Deploy Again](images/click_deploy_source_again.png)

Click the hamburger menu icon and click **Chat**
![Navigate to Chat](images/navigate_to_chat.png)

Select the **sourcing_ops_agent**
![Chat with deployed agent](images/chat_with_source_deployed.png)

---

## Conclusion

This concludes Lab 1. You have built an agent that treats IBM BAW procurement workflows as callable tools — letting users initiate multi-step business processes through natural language while the agent enforces policy-based safety checks automatically.

**Please *[click here](./overview.md)* to return to the Lab Overview.**
