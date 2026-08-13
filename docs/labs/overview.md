# 🏥 Supply Chain Workshop — Hands-On Labs

## Table of Contents

**Introduction** 
[💡 Use case description](#-use-case-description)

**Lab 1**
[🔧 Using workflows as tools](#-lab-1-using-workflows-as-tools)

**Lab 2**
[🤖 Embedding agents in workflows](#-lab-2-embedding-agents-in-workflows)

---

## 💡 Use Case Description

Today you will be acting as a member of a supply chain operations team at a large hospital network responsible for keeping clinical supplies flowing and contracts compliant. Your challenge is two-fold:

1. **Responding to supply disruptions** — shortages, backorders, and recalls require fast, policy-compliant action across dozens of items and suppliers.
2. **Resolving invoice price variances** — every week a batch of price discrepancies arrives from the ERP. Diagnosing each one manually is slow, inconsistent, and error-prone.

Our goal is to make both processes faster, more consistent, and auditable.

---

# Lab 1
## 🔧 Using Workflows as Tools

In this lab you will build the **Sourcing Ops Assistant** — a conversational agent that helps supply chain staff look up items and contracts, respond to shortages, and kick off IBM BAW procurement workflows directly from chat. You will connect the agent to live tool servers via OpenAPI, attach a policy knowledge base, and define ordered guidelines that enforce clinical safety checks.

**Please *[click here](./lab-1-sourcing-ops-assistant.md)* to proceed to Lab 1.**

---

# Lab 2
## 🤖 Embedding Agents in Workflows

In this lab you will build the **Price Variance Diagnostician** — a specialist agent embedded inside an IBM BAW agentic workflow as a native agent node (BAW ≥ 25.0.0). Unlike the sourcing assistant, this agent does not converse with a human. It receives a structured variance case from the workflow, calls a contract lookup tool, and returns a structured JSON diagnosis that the workflow uses to route the case automatically.

**Please *[click here](./lab-2-price-variance-agent.md)* to proceed to Lab 2.**
