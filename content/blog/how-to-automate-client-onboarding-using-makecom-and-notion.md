---
title: "How to automate client onboarding using Make.com and Notio"
excerpt: "A complete step-by-step technical guide to automating workflows with AI and modern APIs."
publishedAt: "2026-12-17"
category: "Agency Automation"
author: "Md. Selim Reza"
tags: ["Automation", "Make.com", "AI Workflows"]
workflowTool: "Make.com"
featured: false
---

## Architecture Overview

Manual onboarding introduces operational latency, inconsistent client experiences, and unnecessary human overhead. This production-ready pipeline replaces manual data entry with an automated, AI-enriched system.

The system processes incoming intake forms, enriches project briefs using AI, provisions database entries in Notion, and alerts internal teams while emailing the client.

```
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│ Webhook Trigger │ ──> │ Data Validation  │ ──> │  OpenAI Engine  │
│ (Typeform/Tally)│     │  & Normalization │     │ (JSON Structuring)
└─────────────────┘     └──────────────────┘     └─────────────────┘
                                                          │
                                                          ▼
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│ Client Welcome  │ <── │ Internal Slack   │ <── │ Notion Database │
│ Email (Resend)  │     │ Alert & Handoff  │     │ Provisioning    │
└─────────────────┘     └──────────────────┘     └─────────────────┘
```

### Flow Breakdown:
1. **Input Trigger**: Custom HTTP Webhook listener receiving structured raw payload from client intake form submissions.
2. **Validation & Normalization**: Native Make.com data filters verifying payload completeness (email format, non-empty fields).
3. **AI Processing**: OpenAI GPT-4o module extracting core requirements, generating project milestones, assessing risk levels, and outputting clean JSON.
4. **Data Storage & Workspace Sync**: Notion API creating a target client record inside a master CRM and generating sub-tasks.
5. **Notifications & Dispatch**: Real-time Slack block-kit alert to the operations channel and an onboarding email sent to the client.

---

## Step 1: Setting Up the Trigger & Payload

To capture client intake data, configure a standard custom **Webhooks -> Custom Webhook** listener in Make.com. This acts as the API endpoint for your front-end form (Typeform, Tally, Formstack, or custom HTML form).

```json
{
  "client_name": "Sarah Connor",
  "company_name": "Cyberdyne Systems",
  "client_email": "s.connor@cyberdyne.io",
  "project_scope": "We need a complete brand identity overhaul and a high-converting Webflow landing page for our new enterprise product line.",
  "budget_tier": "$10,000 - $25,000",
  "target_deadline": "2027-02-15",
  "tech_stack_notes": "Currently using HubSpot and Segment. Need full integration with our analytics engine."
}
```

### Data Validation Filter

Add a basic filtering step right after the webhook listener to drop malformed requests before processing:

* **Condition 1**: `client_email` *Contains* `@`
* **Condition 2**: `company_name` *Exists*
* **Condition 3**: `project_scope` *Length > 20*

---

## Step 2: Processing Data with AI

Raw form responses are often unstructured or vague. Passing the raw inputs through an LLM layer normalizes the input into actionable insights and consistent schema attributes for Notion.

Use the **OpenAI -> Create a Completion (Structured Outputs / JSON Mode)** module using model `gpt-4o`.

### System Prompt
```text
You are an expert agency operations manager. Your job is to analyze incoming client intake data and structure it into a clean, actionable project brief.

Rules:
1. Extract a concise executive summary (max 3 sentences).
2. Generate 4 key initial milestone tasks required for onboarding.
3. Classify project risk (Low, Medium, High) based on technical complexity and target timeline.
4. Return ONLY a valid JSON object matching the requested schema.
```

### User Prompt Input
```text
Analyze the following client intake:

Client Name: {{1.client_name}}
Company: {{1.company_name}}
Scope: {{1.project_scope}}
Budget Tier: {{1.budget_tier}}
Target Deadline: {{1.target_deadline}}
Tech Stack: {{1.tech_stack_notes}}
```

### Structured Output JSON Schema
```json
{
  "executive_summary": "String",
  "risk_level": "Low | Medium | High",
  "onboarding_milestones": [
    "String"
  ],
  "recommended_tech_actions": [
    "String"
  ]
}
```

---

## Step 3: Dispatch & CRM Sync

Once the JSON structure is returned from OpenAI, execute the synchronized write operations.

### 1. Provision Notion Client Workspace
Add a **Notion -> Create a Database Item** module targeting your master `Clients` database.

Map the dynamic values as follows:

| Notion Database Field | Field Type | Source Mapping |
| :--- | :--- | :--- |
| **Company Name** | Title | `1.company_name` |
| **Contact Name** | Text | `1.client_name` |
| **Email** | Email | `1.client_email` |
| **Status** | Status | `Onboarding Pending` |
| **Budget Tier** | Select | `1.budget_tier` |
| **Target Launch** | Date | `1.target_deadline` |
| **Risk Level** | Select | `2.choices[].message.content.risk_level` |
| **Executive Summary** | Text | `2.choices[].message.content.executive_summary` |

Next, add an iterator loop over `2.choices[].message.content.onboarding_milestones` paired with a **Notion -> Create a Database Item** module for the `Tasks` database, linking each task to the parent Client database page ID.

### 2. Internal Slack Notification
Dispatch a formatted Slack message to `#ops-onboarding` via **Slack -> Create a Message**:

```text
🚨 *New Client Onboarded!*
• *Company:* {{1.company_name}}
• *Contact:* {{1.client_name}} ({{1.client_email}})
• *Budget:* {{1.budget_tier}}
• *Risk Level:* {{2.choices[].message.content.risk_level}}

📝 *Executive Summary:*
>{{2.choices[].message.content.executive_summary}}

🔗 <{{3.url}}|Open Client Page in Notion>
```

### 3. Automated Client Welcome Dispatch
Send a personalized onboarding email to the client using **Gmail** or an API provider like **Resend**.

```text
Subject: Welcome to the Agency, {{1.client_name}}! Next steps for {{1.company_name}}

Hi {{1.client_name}},

Thank you for providing your project details! We have received your scope request for {{1.company_name}} and our technical team has already initiated project setup.

Our team is currently preparing for our kickoff call. In the meantime, here are our immediate onboarding milestones:

{{join(2.choices[].message.content.onboarding_milestones, "\n• ")}}

If you have any questions before our kickoff call, reply directly to this email.

Best regards,
Operations Team
```

---

## JSON Blueprint Configuration

Below is the clean JSON scenario setup for Make.com. You can save this block into a `.json` file and import it directly into your Make scenario dashboard using **Import Blueprint**.

```json
{
  "name": "Automated Client Onboarding Pipeline",
  "modules": [
    {
      "id": 1,
      "module": "gateway:CustomWebhook",
      "version": 1,
      "parameters": {
        "hook": 123456,
        "maxResults": 1
      },
      "metadata": {
        "designer": {
          "x": 100,
          "y": 200
        }
      }
    },
    {
      "id": 2,
      "module": "openai-gpt3:createCompletion",
      "version": 1,
      "parameters": {
        "model": "gpt-4o",
        "temperature": 0.2
      },
      "metadata": {
        "designer": {
          "x": 350,
          "y": 200
        }
      }
    },
    {
      "id": 3,
      "module": "notion:createADatabaseItem",
      "version": 1,
      "parameters": {
        "databaseId": "0e54f9a0-6213-4b6e-8212-32a76f272ab3"
      },
      "metadata": {
        "designer": {
          "x": 600,
          "y": 200
        }
      }
    },
    {
      "id": 4,
      "module": "slack:createAMessage",
      "version": 1,
      "parameters": {
        "channelId": "C0123456789"
      },
      "metadata": {
        "designer": {
          "x": 850,
          "y": 200
        }
      }
    }
  ],
  "connections": [
    {
      "id": 1,
      "from": 1,
      "to": 2
    },
    {
      "id": 2,
      "from": 2,
      "to": 3
    },
    {
      "id": 3,
      "from": 3,
      "to": 4
    }
  ]
}
```

---

## Error Handling & Production Guidelines

Building reliable automated pipelines requires robust exception paths for third-party API limits, timeouts, and malformed inputs.

### 1. Managing Rate Limits & API Quotas
* **Notion API Rate Limits**: Notion limits requests to **3 requests per second** on average. If creating multiple onboarding sub-tasks rapidly, attach a **Tools -> Sleep** module (delay of 1000ms) inside iterator loops to avoid HTTP `429 Too Many Requests`.
* **OpenAI Rate Limits**: Ensure your account holds standard Tier 2+ access to avoid `429 RateLimitError` when processing simultaneous client submissions.

### 2. Error Routing Modules in Make.com
Always attach dedicated Error Handling directives to API-facing modules:

```
[ Notion Module ] ──(Error: 429 / 5xx)──> [ Break Directive ]
                                             ├── Limit: 3 attempts
                                             └── Interval: 1 min
```

* **Break Directive**: If the Notion API or OpenAI API drops offline or throws a 500 server error, the **Break** directive automatically pauses execution, stores the state in the Data Store, and retries using exponential backoff (e.g., 1 minute, 5 minutes, 15 minutes).
* **Catch Routing**: Attach a **Router** to catch `Data Error` exceptions (e.g., malformed email input) and redirect execution to a `#dev-alerts` Slack channel rather than silently failing.

### 3. Edge Cases & Mitigation Strategies
* **Missing Optional Fields**: Ensure optional form elements (such as `tech_stack_notes`) use default values within Make mapping using the `ifempty()` function:
  `{{ifempty(1.tech_stack_notes, "None provided")}}`
* **JSON Parsing Safeguards**: Even when instructing an LLM to output pure JSON, wrapping the prompt output inside Make's built-in **Parse JSON** module inside a `Try/Catch` block guarantees that broken output won't corrupt downstream API payloads.