---
title: "How to automate client onboarding using Make.com and Notion"
excerpt: "A complete step-by-step technical guide to automating workflows with AI and modern APIs."
publishedAt: "2026-12-06"
category: "Agency Automation"
author: "Md. Selim Reza"
tags: ["Automation", "Make.com", "AI Workflows"]
workflowTool: "Make.com"
featured: false
---

## Architecture Overview

Manual client onboarding creates operational bottlenecks, delays project kickoffs, and introduces data entry errors. This guide covers how to build an enterprise-grade, AI-augmented onboarding engine using **Make.com**, **OpenAI**, and **Notion**.

The workflow converts unstructured intake form submissions into structured database records, tailored project roadmaps, and instant communications.

```
+-------------------+      +-------------------+      +--------------------+
|  Intake Trigger   | ---> |   AI Processing   | ---> |  CRM & Workspace   |
| (Tally/Webhook)   |      | (OpenAI GPT-4o)   |      | (Notion API)       |
+-------------------+      +-------------------+      +--------------------+
                                                                |
                                                                v
                                                      +--------------------+
                                                      | Dispatch System    |
                                                      | (Slack & Email)    |
                                                      +--------------------+
```

### Data & Execution Flow
1. **Input Trigger**: A custom webhook or intake form submission (e.g., Tally/Typeform) captures raw client parameters.
2. **Data Validation & Sanitization**: Make.com filters invalid payloads and standardizes incoming email/text fields.
3. **AI Processing Engine**: An OpenAI module runs a structured JSON prompt chain to extract key requirements, assess project risk, generate custom onboarding tasks, and write a personalized welcome message.
4. **Data Persistence (Notion CRM)**:
   - Creates a master **Client Record** inside Notion.
   - Iterates over the AI-generated task list to create linked sub-tasks in the **Project Management** database.
5. **Notification Dispatch**: Sends a structured summary to an internal Slack channel and dispatches an onboarding email to the client.

---

## Step 1: Setting Up the Trigger & Payload

We start by capturing incoming client intake data via a custom webhook in Make.com. Using raw webhooks ensures platform-agnostic flexibility, allowing you to trigger this flow from Typeform, Tally, Webflow, or a custom application.

```json
{
  "client_info": {
    "full_name": "Sarah Jenkins",
    "company_name": "Acme Dynamics",
    "email": "sarah@acmedynamics.com",
    "plan_tier": "Enterprise Retainer"
  },
  "project_details": {
    "primary_goal": "Migrate core infrastructure to serverless architecture.",
    "timeline_weeks": 6,
    "raw_notes": "We need complete coverage, minimal downtime, and fully documented CI/CD pipelines."
  }
}
```

### Make.com Scenario Setup
1. Add a **Custom Webhook** module to your Make.com scenario.
2. Copy the generated Webhook URL and send a POST request with the sample JSON body above to establish the data structure.
3. Add a **Custom Response** module immediately following the webhook if you require synchronous form confirmations (Response Status: `200`, Body: `{"status": "accepted"}`).

---

## Step 2: Processing Data with AI

To turn raw form responses into actionable onboarding steps, send the payload to an OpenAI **Create a Completion** module (`gpt-4o`). We will enforce **JSON Mode** to ensure predictable downstream parsing.

### System Prompt
```text
You are an executive project manager at a high-growth tech consultancy. Analyze incoming client data and respond ONLY with a strict JSON object matching the requested schema.

Extract key objectives, estimate risk profile, write a high-touch personalized onboarding email, and break down project deliverables into concrete, actionable tasks.
```

### User Prompt Payload
```text
Client Name: {{1.client_info.full_name}}
Company: {{1.client_info.company_name}}
Tier: {{1.client_info.plan_tier}}
Primary Goal: {{1.project_details.primary_goal}}
Raw Notes: {{1.project_details.raw_notes}}

Respond strictly in this JSON structure:
{
  "summary": "Concise executive overview",
  "risk_level": "LOW | MEDIUM | HIGH",
  "welcome_email_body": "Full text of email markdown allowed",
  "onboarding_tasks": [
    {"task_name": "Task title", "priority": "High | Medium | Low", "category": "Setup | Discovery | Technical"}
  ]
}
```

### Parsing the Output
Follow the OpenAI module with Make's native **JSON Parser**. Map the `choices[].message.content` from the AI output into the JSON Parser's `JSON String` input.

```
[Incoming Payload] ---> [OpenAI GPT-4o] ---> [JSON Parser] ---> [Structured Data]
```

---

## Step 3: Dispatch & CRM Sync

Once the data is structured, sync the results into Notion and issue notifications.

### 1. Create Parent Notion Client Record
Add the **Notion: Create a Database Item** module configured to your **Clients Database**.

Map the following properties:
* **Client Name** (Title): `1.client_info.company_name`
* **Contact Email** (Email): `1.client_info.email`
* **Tier** (Select): `1.client_info.plan_tier`
* **Risk Score** (Select): `3.risk_level`
* **Executive Brief** (Rich Text): `3.summary`

### 2. Batch-Create Child Tasks via Iterator
To create individual task items linked to the client record:
1. Add an **Iterator** module. Pass the `3.onboarding_tasks` array into the Iterator field.
2. Add a **Notion: Create a Database Item** module targeting your **Tasks Database**.
3. Map fields inside the module:
   * **Task Title**: `value.task_name`
   * **Priority**: `value.priority`
   * **Category**: `value.category`
   * **Client Relation**: Map the ID generated from the **Create Parent Notion Client Record** step.

```
                 +---> [Notion: Create Client Record] 
                 |
[JSON Parser] ---+
                 |
                 +---> [Iterator] ---> [Notion: Create Task Item]
                 |
                 +---> [Email / Slack Dispatch]
```

### 3. Client & Internal Dispatch
* **Client Delivery**: Add an **Email (SMTP/Resend/Gmail)** module. Route to `1.client_info.email`, with the body mapped to `3.welcome_email_body`.
* **Internal Alert**: Add a **Slack: Create a Message** module targeted to `#client-onboarding`.

```text
🚀 *New Client Onboarded: {{1.client_info.company_name}}*
• *Tier:* {{1.client_info.plan_tier}}
• *Risk Level:* {{3.risk_level}}
• *Notion URL:* https://notion.so/{{parent_record_id}}

*Executive Summary:*
{{3.summary}}
```

---

## JSON Blueprint Configuration

Below is a structural blueprint of the Make.com scenario pipeline. You can use this schema reference to build or validate module parameters across your workflow.

```json
{
  "name": "Production Client Onboarding Workflow",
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
      "module": "openai-gpt:createChatCompletion",
      "version": 1,
      "parameters": {
        "model": "gpt-4o",
        "response_format": { "type": "json_object" },
        "temperature": 0.2
      }
    },
    {
      "id": 3,
      "module": "json:ParseJSON",
      "version": 1,
      "parameters": {
        "type": "strict"
      }
    },
    {
      "id": 4,
      "module": "notion:createDatabaseItem",
      "version": 2,
      "parameters": {
        "database_id": "env_notion_clients_db_id"
      }
    },
    {
      "id": 5,
      "module": "builtin:Iterator",
      "version": 1
    },
    {
      "id": 6,
      "module": "notion:createDatabaseItem",
      "version": 2,
      "parameters": {
        "database_id": "env_notion_tasks_db_id"
      }
    }
  ],
  "connections": [
    { "from": 1, "to": 2 },
    { "from": 2, "to": 3 },
    { "from": 3, "to": 4 },
    { "from": 3, "to": 5 },
    { "from": 5, "to": 6 }
  ]
}
```

---

## Error Handling & Production Guidelines

Deploying automated pipelines into production requires accounting for API limits, structural failures, and execution retries.

### 1. Managing Notion API Rate Limits
Notion enforces an average rate limit of **3 requests per second**. Rapidly writing multiple database records inside a high-speed Make.com iterator can cause `429 Too Many Requests` errors.
* **Solution**: Insert a **Tools: Sleep** module set to `1` second inside the task iterator loop, or configure rate-limiting queue controls on your workflow runs.

### 2. OpenAI Schema Validation & Error Directives
Even with `response_format: {"type": "json_object"}`, raw output can occasionally break expected data types (e.g., returning a string instead of an array).
* Right-click the **JSON Parser** module and add an **Error Handler Directive**:
  * Attach a **Break** directive to automatically retry failed requests at set intervals (e.g., 3 retries spaced 5 minutes apart).
  * Route fatal parsing errors to a **Fallback Route** that notifies your engineering team on Slack and writes the unparsed payload to a fallback error datastore.

### 3. Data Sanitization Rules
* Always strip leading/trailing whitespace and sanitize email addresses before sending payloads to API modules using standard string operations:
  ```text
  lower(trim(1.client_info.email))
  ```

### 4. Direct Datastore Backups
Always write raw intake payloads directly to a native **Make.com Data Store** prior to processing. If downstream services fail, you can replay the workflow without requesting the client to resubmit their details.