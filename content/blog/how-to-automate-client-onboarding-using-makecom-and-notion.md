---
title: "How to automate client onboarding using Make.com and Notion"
excerpt: "A complete step-by-step technical guide to automating workflows with AI and modern APIs."
publishedAt: "2026-12-23"
category: "Agency Automation"
author: "Md. Selim Reza"
tags: ["Automation", "Make.com", "AI Workflows"]
workflowTool: "Make.com"
featured: false
---

## Architecture Overview

Manual client onboarding creates operational bottlenecks, delays project kickoff, and increases human error. This production-grade automation workflow seamlessly connects your client intake forms to your agency CRM and team notification channels using Make.com, OpenAI GPT-4o, Notion, and Slack.

Here is the high-level system architecture:

```
[ Form Submission / Webhook ] 
             │
             ▼
[ Step 1: Input Validation & Sanitization ]
             │
             ▼
[ Step 2: OpenAI GPT-4o Structured Extraction ]
       (Scope, Tasks, Risk Score)
             │
             ▼
[ Step 3: Data Dispatch & CRM Sync ]
       ├──> Notion API (Create Client & Sub-tasks)
       └──> Slack Webhook (Formatted Block Kit Notification)
```

### Component Breakdown
1. **Input Trigger**: A custom webhook receiving raw form submissions (e.g., Typeform, Tally, or custom web apps).
2. **Validation Layer**: Filters empty fields, validates email formats, and routes execution paths.
3. **AI Processing Layer**: An OpenAI module using JSON Mode (`response_format: { type: "json_object" }`) to generate onboarding tasks, project scope summaries, and complexity assessments.
4. **CRM Storage**: The Notion API constructs a main Client entry and creates linked task pages under the client project scope.
5. **Team Dispatch**: A Slack API request delivers a rich Block Kit notification to the ops team.

---

## Step 1: Setting Up the Trigger & Payload

We start by setting up a **Custom Webhook** module in Make.com to listen for incoming client questionnaire responses.

### Webhook Schema
Configure your form provider or frontend application to submit a POST request with the following JSON payload structure:

```json
{
  "client_name": "Acme Dynamics",
  "primary_contact": {
    "name": "Sarah Connor",
    "email": "sarah@acmedynamics.com",
    "role": "Head of Operations"
  },
  "project_details": {
    "budget_usd": 25000,
    "target_launch_date": "2026-04-15",
    "tech_stack": ["React", "Node.js", "PostgreSQL"],
    "raw_requirements": "We need to build a customer portal that allows users to query their usage analytics in real-time. Must include SSO via Okta and export reports to PDF."
  }
}
```

### Data Validation Router
Right after the Webhook module, add a **Router** or **Data Parser** filter to guarantee payload integrity:

- **Condition 1**: `primary_contact.email` **Contains** `@` AND **Exists**
- **Condition 2**: `client_name` **Exists**
- **Condition 3**: `project_details.raw_requirements` **Length >** `20`

If any validation step fails, route the payload to an error-handling module that logs the event and sends an alert email to your ops team.

---

## Step 2: Processing Data with AI

Raw onboarding form inputs are often unstructured. We use the **OpenAI (Create a Completion)** module in Make.com powered by `gpt-4o` to transform raw customer statements into structured project metadata and actionable tasks.

### OpenAI Configuration Settings
- **Model**: `gpt-4o`
- **Response Format**: `JSON Object`
- **Temperature**: `0.2` (Low temperature for deterministic, structured output)

### System Prompt
```text
You are an expert agency technical project manager. Analyze the incoming client onboarding payload and generate a structured JSON output.

Rules:
1. Provide a concise 2-sentence executive summary of the project scope.
2. Estimate project complexity on a scale of 1 to 5 (1 = simple automation, 5 = enterprise custom solution).
3. Extract 4 distinct, actionable onboarding tasks required before the kickoff call.
4. Output strict JSON matching the requested schema. Do not include markdown formatting or extra text.
```

### User Prompt Blueprint
```text
Client Name: {{1.client_name}}
Budget: ${{1.project_details.budget_usd}}
Target Launch: {{1.project_details.target_launch_date}}
Tech Stack: {{join(1.project_details.tech_stack; ", ")}}
Raw Requirements: {{1.project_details.raw_requirements}}

Produce JSON with keys:
- scope_summary (string)
- complexity_score (number)
- onboarding_tasks (array of objects with keys: "task_title", "priority")
- risk_factors (array of strings)
```

---

## Step 3: Dispatch & CRM Sync

Once the AI processes the raw data, the pipeline updates the internal database and notifies key stakeholders.

### 1. Synchronizing with Notion
Add the **Notion - Create a Database Item** module. Map your parsed AI responses and webhook fields directly into your Notion **Clients** Database:

| Notion Database Field | Field Type | Data Source |
| :--- | :--- | :--- |
| **Client Name** | Title | `{{1.client_name}}` |
| **Contact Person** | Text | `{{1.primary_contact.name}}` |
| **Email** | Email | `{{1.primary_contact.email}}` |
| **Budget** | Number | `{{1.project_details.budget_usd}}` |
| **Scope Summary** | Text | `{{2.choices[].message.content.scope_summary}}` |
| **Complexity Score** | Select | `{{2.choices[].message.content.complexity_score}}` |
| **Status** | Status | `Onboarding Pending` |

#### Creating Action Items (Sub-tasks)
Attach an **Iterator** module to iterate over `2.choices[].message.content.onboarding_tasks`. 

For each item, add a **Notion - Create a Database Item** step linked to your **Tasks** database, connecting the target relation field to the newly created Client Page ID.

### 2. Team Slack Notification
Add a **Slack - Create a Message (Advanced / API)** module using Slack Block Kit JSON:

```json
{
  "channel": "#client-onboarding",
  "blocks": [
    {
      "type": "header",
      "text": {
        "type": "plain_text",
        "text": "🚀 New Client Onboarded: {{1.client_name}}"
      }
    },
    {
      "type": "section",
      "fields": [
        {
          "type": "mrkdwn",
          "text": "*Contact:* {{1.primary_contact.name}} ({{1.primary_contact.email}})"
        },
        {
          "type": "mrkdwn",
          "text": "*Budget:* ${{1.project_details.budget_usd}}"
        }
      ]
    },
    {
      "type": "section",
      "text": {
        "type": "mrkdwn",
        "text": "*AI Executive Summary:*\n{{2.choices[].message.content.scope_summary}}"
      }
    }
  ]
}
```

---

## JSON Blueprint Configuration

Below is a sanitized Make.com JSON scenario structure representing this architecture. You can adapt this payload structure directly into Make's blueprint builder or custom automation tools:

```json
{
  "name": "Production Client Onboarding Pipeline",
  "modules": [
    {
      "id": 1,
      "module": "gateway:CustomWebhook",
      "version": 1,
      "parameters": {
        "hook": 789123,
        "maxResults": 1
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
      "module": "notion:createADatabaseItem",
      "version": 1,
      "parameters": {
        "database_id": "notion-client-db-uuid",
        "parent_type": "database_id"
      }
    },
    {
      "id": 4,
      "module": "builtin:Iterator",
      "version": 1,
      "parameters": {
        "array": "{{2.choices[].message.content.onboarding_tasks}}"
      }
    },
    {
      "id": 5,
      "module": "slack:createMessage",
      "version": 1,
      "parameters": {
        "channel_id": "C0123456789"
      }
    }
  ],
  "routes": [
    {
      "source": 1,
      "target": 2,
      "filter": {
        "name": "Validate Email Presence",
        "conditions": [[{"field": "1.primary_contact.email", "operator": "exists"}]]
      }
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
      "source": 3,
      "target": 5
    }
  ]
}
```

---

## Error Handling & Production Guidelines

Building automated workflows for production requires bulletproof fallback strategies. If external APIs drop offline or submit unexpected formats, your architecture must gracefully degrade without data loss.

### 1. Handling API Rate Limits
- **Notion API**: Notion enforces an average rate limit of **3 requests per second**. When creating multiple client tasks in a loop via an Iterator, attach a **Tools - Sleep** module (e.g., set to 350-500ms) inside the loop to avoid HTTP `429 Too Many Requests` status codes.
- **OpenAI API**: Rate limits vary by usage tier. For high-volume onboarding forms, ensure your account is at Tier 2+ or implement automatic retries.

### 2. Standardizing Error Handlers in Make.com
Right-click your Notion and OpenAI modules to set up explicit Make error-handling directives:

```
[ Module Executed ] 
        │
        └── (Error Triggered: 429/500) ──> [ Break Directive ]
                                                │
                                                └── Retries 3x at 1-min intervals
```

- **Break Handler**: Attach to Notion and OpenAI modules. If an API call fails due to temporary standard network outages, `Break` automatically stores the payload in the **Incomplete Executions** queue and retries up to 3-5 times with exponential backoff.
- **Ignore Directive**: Attach to non-critical auxiliary calls (such as secondary metadata tags or non-vital log webhooks) so minor missing metadata doesn't halt the pipeline.

### 3. Data Sanitization & Edge Cases
- **HTML/Markdown Escaping**: If raw client input contains quotes, unescaped newlines, or code snippets, OpenAI JSON parsing can break if non-JSON Mode is used. Always explicitly mandate `json_object` enforcement in API parameters.
- **Missing Fields**: Set default fallback values inside Make using variable functions:
  ```text
  {{ifempty(1.project_details.budget_usd; 0)}}
  ```
- **Secret Management**: Never hardcode API keys or webhook secrets directly into custom script payloads. Store all authorization tokens securely inside dedicated Make Connections or environment variables.