---
title: "How to automate client onboarding using Make.com and Notion"
excerpt: "A complete step-by-step technical guide to automating workflows with AI and modern APIs."
publishedAt: "2026-12-08"
category: "Agency Automation"
author: "Md. Selim Reza"
tags: ["Automation", "Make.com", "AI Workflows"]
workflowTool: "Make.com"
featured: false
---

Manual client onboarding is one of the biggest operational bottlenecks for modern digital agencies and service businesses. Collecting client intake details, organizing workspace databases, creating initial deliverables, and notifying internal teams often consumes hours of administrative time per client.

This technical guide demonstrates how to build an enterprise-grade, AI-powered client onboarding pipeline using **Make.com**, **OpenAI GPT-4o**, and **Notion**. 

---

## Architecture Overview

The system captures intake responses, structures unstructured client requests via an LLM, generates project roadmaps, initializes client workspace environments in Notion, and dispatches automated alerts to team channels.

```
┌─────────────────┐     ┌──────────────────┐     ┌──────────────────┐
│ Client Intake   │     │  Make.com Router │     │  OpenAI GPT-4o   │
│ (Typeform/Hook) │ ──> │  & Data Parser   │ ──> │ (JSON Structuring│
└─────────────────┘     └──────────────────┘     │ & Scope Extraction│
                                                 └─────────┬────────┘
                                                           │
┌─────────────────┐     ┌──────────────────┐               │
│ Team Slack &    │     │ Notion CRM &     │ <─────────────┘
│ Client Email    │ <── │ Project Workspace│
└─────────────────┘     └──────────────────┘
```

### Flow Components
1. **Input Trigger**: Custom Webhook / Typeform submission receiving payload data.
2. **Validation Layer**: Filter modules checking required fields and formatting emails/URLs.
3. **AI Processing Node**: OpenAI structured output request generating project scopes, deliverables, and task lists.
4. **Data Storage & Workspace Sync**: Notion API creating a master Client record and dynamically injecting generated sub-tasks.
5. **Notification Dispatch**: Slack block-kit alert for the operations team and a formatted welcome email sent to the client.

---

## Step 1: Setting Up the Trigger & Payload

The onboarding workflow begins with a standardized intake trigger. We utilize Make's custom **Custom Webhook** module to accept direct HTTP POST requests from intake providers (Typeform, Tally, or custom web apps).

### 1. Webhook Payload Structure
Configure your intake form to transmit a clean POST JSON body:

```json
{
  "submission_id": "sub_987654321",
  "client_name": "Sarah Connor",
  "company_name": "Cyberdyne Systems",
  "client_email": "s.connor@cyberdyne.io",
  "project_budget": "$15,000 - $25,000",
  "raw_project_scope": "We need an enterprise AI search interface built over our internal Knowledge Base in Notion. Timeline is 4 weeks. Key integration point is our existing custom API.",
  "target_launch_date": "2027-01-15"
}
```

### 2. Validation & Filtering Logic
Add a **Filter Module** directly after the Webhook module in Make.com to prevent corrupt payloads from consuming downstream API operations:

* **Condition 1**: `client_email` *Contains* `@`
* **Condition 2**: `company_name` *Exists*
* **Condition 3**: `raw_project_scope` *Length > 20 characters*

```
If Validation Fails: Route to Error Alert Module (Skip Processing)
```

---

## Step 2: Processing Data with AI

Unstructured client descriptions require transformation before entering Notion databases. We send the raw scope through an **OpenAI Create a Completion (GPT-4o)** module configured for **Structured JSON Outputs**.

### System Prompt Template

```text
You are an expert technical project manager. Your goal is to analyze raw client onboarding requests and decompose them into actionable, structured project specifications.

Output strict JSON containing:
1. Executive Summary (2-3 sentences)
2. Strategic Objectives (Array of strings)
3. Recommended Tech Stack (Array of strings)
4. Initial Action Items (Array of objects containing 'task_name', 'priority' [High/Medium/Low], and 'estimated_hours')
```

### User Prompt Mapping

```text
Client Name: {{1.client_name}}
Company: {{1.company_name}}
Raw Scope: {{1.raw_project_scope}}
Target Launch: {{1.target_launch_date}}
```

### Model Configuration Settings
* **Model**: `gpt-4o`
* **Response Format**: `{ "type": "json_object" }`
* **Temperature**: `0.2` (Low temperature for precise, deterministic extraction)

### Sample Output Schema
```json
{
  "executive_summary": "Cyberdyne Systems requires an enterprise-grade AI search interface integrated with their Notion Knowledge Base within a 4-week delivery window.",
  "strategic_objectives": [
    "Establish vector index over existing Notion KB",
    "Develop custom search UI with real-time API bindings"
  ],
  "recommended_tech_stack": ["Make.com", "Pinecone", "OpenAI API", "Notion API"],
  "initial_action_items": [
    {
      "task_name": "Audit existing Notion KB database schemas",
      "priority": "High",
      "estimated_hours": 4
    },
    {
      "task_name": "Provision vector database and setup API keys",
      "priority": "High",
      "estimated_hours": 2
    }
  ]
}
```

---

## Step 3: Dispatch & CRM Sync

Once the output is generated, we map the processed payload directly into Notion databases via the **Notion API Module** in Make.com.

### 1. Master Client CRM Record Creation
Using the **Notion: Create a Page** module, map properties into your target Notion database:

* **Database ID**: `[Select: CRM Clients Database]`
* **Title (Name)**: `{{1.company_name}}`
* **Email**: `{{1.client_email}}`
* **Status**: `Onboarding`
* **Project Budget**: `{{1.project_budget}}`
* **Executive Summary**: `{{2.json.executive_summary}}`
* **Target Launch**: `{{parseDate(1.target_launch_date; "YYYY-MM-DD")}}`

### 2. Automated Task List Generation (Iterator Pipeline)
To populate the target Notion Project Management database with action items:

1. Add an **Iterator** module connected to `{{2.json.initial_action_items}}`.
2. Connect a **Notion: Create a Page** module targeting your *Tasks Database*.
3. Map properties per iteration:
   * **Task Title**: `{{3.task_name}}`
   * **Priority**: `{{3.priority}}`
   * **Est. Hours**: `{{3.estimated_hours}}`
   * **Related Client**: `[ID of Page created in Step 3.1]`

```
[Iterator] ──> Loop through items ──> [Notion: Create Task Page]
```

### 3. Team & Client Notifications
After Notion CRM synchronization completes, dispatch automated confirmations:

* **Slack Module**: Post a block-kit formatted message to `#client-onboarding`:
  > 🚀 **New Client Onboarded:** {{1.company_name}}  
  > 👤 **Contact:** {{1.client_name}} ({{1.client_email}})  
  > 📄 **Notion Page:** [View Workspace]({{3.page_url}})
* **Email/Gmail Module**: Transmit a structured welcome email to the client containing next steps and timeline outlines.

---

## JSON Blueprint Configuration

Below is a reference Make.com blueprint framework mapping the scenario execution graph:

```json
{
  "name": "Production Client Onboarding Pipeline",
  "modules": [
    {
      "id": 1,
      "module": "gateway:CustomWebhook",
      "version": 1,
      "parameters": {
        "hook": "client_intake_endpoint"
      }
    },
    {
      "id": 2,
      "module": "openai-gpt3:createChatCompletion",
      "version": 1,
      "parameters": {
        "model": "gpt-4o",
        "temperature": 0.2,
        "response_format": { "type": "json_object" }
      }
    },
    {
      "id": 3,
      "module": "notion:createAPage",
      "version": 1,
      "parameters": {
        "database_id": "notion_crm_db_id"
      }
    },
    {
      "id": 4,
      "module": "builtin:Iterator",
      "version": 1,
      "parameters": {
        "array": "{{2.json.initial_action_items}}"
      }
    },
    {
      "id": 5,
      "module": "notion:createAPage",
      "version": 1,
      "parameters": {
        "database_id": "notion_tasks_db_id"
      }
    },
    {
      "id": 6,
      "module": "slack:createMessage",
      "version": 1,
      "parameters": {
        "channel": "C0123456789"
      }
    }
  ],
  "routes": [
    {
      "source": 1,
      "target": 2
    },
    {
      "source": 2,
      "target": 3
    },
    {
      "source": 3,
      "target": 4
    },
    {
      "source": 4,
      "target": 5
    },
    {
      "source": 5,
      "target": 6
    }
  ]
}
```

---

## Error Handling & Production Guidelines

Production workflows require robust defensive logic to prevent duplicate operations and recover from external service interruptions.

### 1. Notion API Rate Limiting
Notion enforces an average rate limit of **3 requests per second per integration**. 
* **Mitigation**: When executing the Iterator module for sub-tasks, configure a **Tools: Sleep** module set to `350ms` between iterations to prevent `429 Too Many Requests` status codes.

### 2. Handling OpenAI API Timeouts
LLM endpoint latency can fluctuate depending on load:
* Set custom execution timeouts inside the OpenAI module settings (Minimum `30 seconds`).
* Attach a **Break Error Handler Directive** to the OpenAI module:
  * **Attempts**: 3
  * **Interval**: 1 minute
  * **Behavior**: Automatically pauses execution, retries on exponential backoff, and alerts admins if failures persist.

### 3. Idempotency Guardrails
To prevent duplicate records from re-submissions:
1. Store incoming `submission_id` values in a lightweight **Data Store** module within Make.com.
2. Place a lookup check before processing downstream modules:
   ```
   If submission_id exists in Data Store -> Stop Execution Immediately
   ```

### 4. Input Sanitization
Always validate strings passed to dynamic JSON parameters. Strip unescaped newline quotes from input client text using standard regex:
```text
{{replace(1.raw_project_scope; "/[\"\\]/g"; "")}}
```