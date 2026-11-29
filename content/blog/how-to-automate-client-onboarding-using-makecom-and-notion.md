---
title: "How to automate client onboarding using Make.com and Notio"
excerpt: "A complete step-by-step technical guide to automating workflows with AI and modern APIs."
publishedAt: "2026-11-29"
category: "Agency Automation"
author: "Md. Selim Reza"
tags: ["Automation", "Make.com", "AI Workflows"]
workflowTool: "Make.com"
featured: false
---

## Architecture Overview

Manual client onboarding is prone to delay, inconsistency, and human error. A robust, automated onboarding pipeline transforms raw intake data into actionable agency assets in seconds.

This tutorial covers how to build an enterprise-grade onboarding workflow using **Make.com**, **OpenAI**, **Notion**, and **Slack/SendGrid**.

```
[ Form Submission / Webhook ]
            │
            ▼
[ Custom Webhook (Make.com) ]
            │
            ▼
[ Data Validation & Filtering ]
            │
            ▼
[ OpenAI (GPT-4o Structured Output) ] ──► (Generates Scope, Deliverables & Kickoff Brief)
            │
            ▼
[ Notion API Integration ] ──────────► (Creates Client Portal Database Record & Sub-pages)
            │
            ▼
[ Router: Notifications & Email ]
     ├──► [ Slack Team Channel ] ─────► (Notifies account manager with links)
     └──► [ SendGrid / Email ] ────────► (Sends tailored welcome package to client)
```

### Flow Breakdown
1. **Input Trigger**: A custom webhook captures raw client intake submissions (e.g., Typeform, Tally, or custom web forms).
2. **Validation Layer**: Filters malformed payloads, verifies signature tokens, and sanitizes input data.
3. **AI Processing Layer**: An OpenAI API call enriches raw form responses, generating structured project scope documents, executive summaries, and milestone timelines.
4. **Data Persistence**: Make creates a master CRM record in Notion, populating relational properties and auto-generating standard operational sub-pages.
5. **Dispatch & Notification**: Multi-channel routing alerts the internal team via Slack while dispatching an automated welcome portal email to the client.

---

## Step 1: Setting Up the Trigger & Payload

To ensure low latency and high reliability, we bypass native form app polling by utilizing Make’s **Custom Webhook** module.

### 1. Webhook Setup
1. In Make.com, create a new Scenario and add a **Custom Webhook** module as the trigger.
2. Name the webhook `Client Onboarding Intake Receiver`.
3. Copy the generated Webhook URL and configure your frontend form (e.g., Tally, Typeform, or a custom Next.js server route) to POST submissions to this endpoint.

### 2. Sample Inbound Payload
Ensure your intake form sends a JSON structure similar to the following:

```json
{
  "event": "form_submission",
  "timestamp": 1795948800,
  "client": {
    "company_name": "Apex Digital Labs",
    "contact_name": "Sarah Jenkins",
    "contact_email": "sarah@apexdigital.io",
    "industry": "FinTech",
    "budget_tier": "$10,000 - $25,000"
  },
  "project": {
    "service_type": "AI Workflow Automation",
    "goals": "Automate customer support ticket tagging and synchronize leads into HubSpot.",
    "timeline_weeks": 4
  }
}
```

### 3. Payload Validation (Filter setup)
Immediately after the Webhook module, add a **Basic Filter** in Make to validate the payload:

* **Condition 1**: `client.contact_email` **Contains** `@`
* **Condition 2**: `client.company_name` **Exists**
* **Condition 3**: `project.goals` **Is not empty**

If any required field is missing, the workflow halts before consuming downstream API credits.

---

## Step 2: Processing Data with AI

Raw intake forms often lack the structure needed for immediate project execution. We use OpenAI's **Create a Completion (Structured Outputs)** module to turn unstructured client input into a structured project brief.

### 1. Model Configuration
* **Module**: OpenAI (ChatGPT, Whisper, DALL-E) -> *Create a Completion*
* **Model**: `gpt-4o`
* **Response Format**: `JSON Object`

### 2. System & User Prompt Setup

#### System Prompt
```text
You are an elite technical project manager for an AI automation agency. 
Your task is to analyze raw client intake data and output a structured JSON project kickoff brief.
You must return ONLY valid JSON adhering strictly to the requested schema.
```

#### User Prompt
```text
Analyze the following client intake response and return a structured JSON object:

Company Name: {{1.client.company_name}}
Industry: {{1.client.industry}}
Service Type: {{1.project.service_type}}
Client Goals: {{1.project.goals}}
Target Timeline: {{1.project.timeline_weeks}} weeks

Return JSON matching this exact structure:
{
  "executive_summary": "Concise 2-sentence summary of the project scope.",
  "recommended_tech_stack": ["Array of software/APIs to use"],
  "milestones": [
    {
      "phase": "Phase 1: Discovery & Architecture",
      "description": "Short explanation of phase deliverables"
    },
    {
      "phase": "Phase 2: Implementation & Testing",
      "description": "Short explanation of phase deliverables"
    }
  ],
  "risk_factors": ["Potential technical or operational bottlenecks"]
}
```

### 3. Parsing AI Output
Add a **JSON -> Parse JSON** module immediately following the OpenAI step. Set the input string to the text output returned by OpenAI. This exposes parsed attributes (`executive_summary`, `milestones`, `recommended_tech_stack`) for mapping into Notion.

---

## Step 3: Dispatch & CRM Sync

With structured data ready, the scenario writes records to Notion and triggers team/client notifications.

```
                  ┌──► [ Module: Notion - Create Database Item ]
                  │
[ JSON Parse ] ───┤
                  │
                  └──► [ Router ] ───┬──► [ Module: Slack - Send Message ]
                                     │
                                     └──► [ Module: Gmail/SendGrid - Send Email ]
```

### 1. Notion CRM Synchronization
Add a **Notion -> Create a Database Item** module configured to your **Clients & Projects** database.

#### Field Mapping Matrix
| Notion Database Field | Field Type | Mapped Data Source |
| :--- | :--- | :--- |
| **Client Name** | Title | `{{1.client.company_name}}` |
| **Contact Email** | Email | `{{1.client.contact_email}}` |
| **Status** | Select | `Onboarding` |
| **Budget Tier** | Select | `{{1.client.budget_tier}}` |
| **Executive Summary** | Text | `{{3.executive_summary}}` |
| **Tech Stack** | Multi-select | `{{3.recommended_tech_stack}}` |

#### Auto-Generating Portal Sub-Pages
Add a **Notion -> Append Block Children** module pointing to the newly created Database Page ID (`{{4.id}}`). Map your standardized project template components (e.g., Scope of Work, Communication Protocols, Weekly Reporting blocks) dynamically populated with the AI-generated milestones.

### 2. Team Slack Notification
Add a **Slack -> Create a Message** module targeted at `#agency-onboarding`.

**Message Body**:
```text
🚨 *New Client Onboarded: {{1.client.company_name}}*

• *Primary Contact:* {{1.client.contact_name}} ({{1.client.contact_email}})
• *Service Line:* {{1.project.service_type}}
• *Budget:* {{1.client.budget_tier}}

📝 *Executive Summary:*
{{3.executive_summary}}

🔗 <{{4.url}}|Open Notion Client Portal>
```

### 3. Client Welcome Email Dispatch
Add a **SendGrid / Gmail -> Send an Email** module to deliver the initial client message.

* **To**: `{{1.client.contact_email}}`
* **Subject**: `Welcome to your onboarding portal | {{1.client.company_name}}`
* **HTML Content**:
```html
<p>Hi {{1.client.contact_name}},</p>
<p>Thank you for submitting your project details. We have provisioned your dedicated project workspace.</p>
<p><strong>Project Overview:</strong><br>{{3.executive_summary}}</p>
<p>You can access your dynamic client portal here: <a href="{{4.url}}">Access Project Portal</a></p>
<p>Best regards,<br>The Engineering Team</p>
```

---

## JSON Blueprint Configuration

Below is a production-compatible structural blueprint representation of this Make.com scenario pipeline. You can import this architecture mapping into your scenario structure.

```json
{
  "name": "Production Client Onboarding Pipeline",
  "modules": [
    {
      "id": 1,
      "module": "gateway:CustomWebhook",
      "version": 1,
      "parameters": {
        "hook": "client_intake_endpoint",
        "maxResults": 1
      }
    },
    {
      "id": 2,
      "module": "openai-gpt3:createCompletion",
      "version": 1,
      "parameters": {
        "model": "gpt-4o",
        "temperature": 0.2,
        "max_tokens": 1000
      },
      "filter": {
        "name": "Validate Email Presence",
        "conditions": [
          [
            {
              "a": "{{1.client.contact_email}}",
              "o": "text:contains",
              "b": "@"
            }
          ]
        ]
      }
    },
    {
      "id": 3,
      "module": "json:ParseJSON",
      "version": 1,
      "parameters": {
        "type": "string",
        "json": "{{2.choices[1].message.content}}"
      }
    },
    {
      "id": 4,
      "module": "notion:createDatabaseItem",
      "version": 2,
      "parameters": {
        "databaseId": "env_notion_master_crm_id"
      }
    },
    {
      "id": 5,
      "module": "slack:createMessage",
      "version": 1,
      "parameters": {
        "channelType": "public",
        "channelId": "env_slack_channel_id"
      }
    }
  ],
  "connections": [
    { "from": 1, "to": 2 },
    { "from": 2, "to": 3 },
    { "from": 3, "to": 4 },
    { "from": 4, "to": 5 }
  ]
}
```

---

## Error Handling & Production Guidelines

Running mission-critical client workflows in production requires handling rate limits, API failures, and input variance gracefully.

### 1. API Rate Limiting & Quotas
* **OpenAI Limits**: GPT-4o endpoints may hit **Tokens Per Minute (TPM)** thresholds under sudden spikes. Configure the OpenAI module in Make to use exponential backoff, setting *Max Retries* to `5`.
* **Notion API Limits**: Notion enforces a strict limit of **3 requests per second**. Enable Make’s **Sequential Processing** setting in Scenario Settings to prevent concurrent webhook runs from tripping rate limit HTTP 429 status codes.

### 2. Breakpoints & Rollback Directives
Attach explicit error handling handlers to key modules:

```
[ Notion API Module ]
         │
         ▼ (On Error)
  [ Router Handler ]
         ├──► [ Data Store: Commit Unprocessed Queue ]
         └──► [ Slack: Alert Admin Team ]
```

* **Data Store Backup**: If the Notion API fails, catch the error with a **Commit Directive** error handler and save the parsed JSON state to Make’s built-in **Data Store**. This preserves client state for manual standard replay.
* **Alert Escalation**: Wire an email or direct Slack pinger to the engineering team whenever an execution fails downstream of the Webhook trigger.

### 3. Payload Sanitization & Security
* **PII Protection**: Ensure strict access controls over Make scenario logs. Turn on **Data Confidentiality** in Make scenario settings so executed payloads (containing client emails and names) are not saved in historical execution logs longer than necessary.
* **Webhook Auth Token**: Validate an authorization header (e.g., `X-Intake-Secret`) in your Make filter rules to prevent unauthenticated third parties from calling your trigger endpoint.