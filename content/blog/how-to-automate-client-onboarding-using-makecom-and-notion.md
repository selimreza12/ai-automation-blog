---
title: "How to automate client onboarding using Make.com and Notion"
excerpt: "A complete step-by-step technical guide to automating workflows with AI and modern APIs."
publishedAt: "2026-12-25"
category: "Agency Automation"
author: "Md. Selim Reza"
tags: ["Automation", "Make.com", "AI Workflows"]
workflowTool: "Make.com"
featured: false
---

## Architecture Overview

Manual client onboarding is one of the biggest bottlenecks for growing agencies and service providers. Hand-copying form responses, manually drafting project scopes, creating Notion workspace pages, and pinging internal team members wastes valuable time and introduces human error.

By combining **Make.com**, **OpenAI**, and **Notion**, you can construct an autonomous end-to-end client onboarding pipeline that executes in seconds.

### Data Flow Pipeline

```
[ Form Intake ] ──> ( Custom Webhook )
                           │
                           ▼
                  [ Make.com Router ]
                           │
             ┌─────────────┴─────────────┐
             ▼                           ▼
    [ OpenAI GPT-4o ]           [ Data Validation ]
     (Scope Analysis)            (Payload Cleaning)
             │                           │
             └─────────────┬─────────────┘
                           ▼
                 [ Notion API Module ]
               (Create Client Database Entry)
                           │
                           ▼
               [ Notification Dispatch ]
              (Slack Channel + Client Email)
```

1. **Input Trigger**: A custom webhook captures intake form submissions (Typeform, Tally, or custom web apps).
2. **Validation & Filtering**: Make.com filters invalid payloads and standardizes text fields.
3. **AI Processing**: OpenAI’s API extracts high-priority deliverables, analyzes business goals, and outputs a structured JSON schema containing action items.
4. **Data Storage & Provisioning**: Make updates the core Notion "Clients" database, creates sub-pages for deliverables, and links relational metadata.
5. **Automated Notification**: Slack alerts the account management team, while a customized welcome email delivers the Notion portal link directly to the client.

---

## Step 1: Setting Up the Trigger & Payload

To capture client intake data reliably, use a dedicated **Custom Webhook** module inside Make.com rather than polling-based integrations. This ensures real-time execution with minimal operational overhead.

### Webhook Payload Schema

Configure your front-end form (e.g., Tally or Typeform) to emit a structured POST payload to your Make custom webhook endpoint:

```json
{
  "client_name": "Acme Corp",
  "contact_person": "Jane Doe",
  "contact_email": "jane@acmecorp.com",
  "service_tier": "Enterprise Tier",
  "project_goals": "Redesign our SaaS landing page to increase conversion by 25%. Need full branding guidelines and Figma UI components.",
  "budget": "$15,000",
  "target_launch_date": "2026-02-15"
}
```

### Configuring the Data Parser & Filters in Make

1. Add a **Custom Webhook** module to your Make scenario and generate a unique webhook URL.
2. Send a test request via Postman or your form software to determine the payload data structure.
3. Immediately follow the webhook module with a **Data Parser / Basic Filter** to ensure mandatory fields exist before consuming API credits downstream.

```
Rule Set:
- `contact_email` Contains `@`
- `client_name` Is NOT Empty
```

---

## Step 2: Processing Data with AI

Unstructured form text often lacks clear priority tags or actionable tasks. Adding an **OpenAI (Create a Completion / Chat)** module transforms raw client submissions into structured data for Notion.

### Prompt Engineering Configuration

* **Model**: `gpt-4o`
* **Temperature**: `0.2` (low temperature to enforce consistent operational responses)
* **Response Format**: `json_object`

#### System Prompt
```text
You are an executive project management AI for a top-tier digital agency.
Your task is to analyze raw client intake notes and extract structured onboarding data.
You MUST output valid JSON conforming strictly to the requested JSON schema. Do not include markdown code blocks or extra text.
```

#### User Prompt
```text
Analyze the following client intake submission:

Client Name: {{1.client_name}}
Service Tier: {{1.service_tier}}
Project Goals: {{1.project_goals}}
Target Launch: {{1.target_launch_date}}

Provide a JSON payload with the following key structure:
{
  "executive_summary": "A 2-sentence summary of the engagement.",
  "key_deliverables": ["Deliverable 1", "Deliverable 2", "Deliverable 3"],
  "risk_factors": ["Potential delay factor or scope risk"],
  "recommended_kickoff_agenda": ["Topic 1", "Topic 2", "Topic 3"]
}
```

---

## Step 3: Dispatch & CRM Sync

Once the payload is validated and parsed by AI, synchronize the data to Notion and notify stakeholders.

### 1. Notion Database Mapping

Add a **Notion (Create a Page)** module. Map the output properties from both the Webhook and OpenAI modules into your central Notion CRM database.

| Notion Field | Field Type | Data Source Mapping |
| :--- | :--- | :--- |
| **Client Name** | Title | `1.client_name` |
| **Status** | Select | `"Onboarding"` |
| **Contact Email** | Email | `1.contact_email` |
| **Service Tier** | Select | `1.service_tier` |
| **Executive Summary** | Text | `2.executive_summary` |
| **Target Launch** | Date | `1.target_launch_date` |

#### Notion Page Body Content Layout
Using Notion’s block children interface, append structured sub-elements directly to the newly created page:

```json
[
  {
    "object": "block",
    "type": "heading_2",
    "heading_2": {
      "rich_text": [{ "type": "text", "text": { "content": "Key Deliverables" } }]
    }
  },
  {
    "object": "block",
    "type": "bulleted_list_item",
    "bulleted_list_item": {
      "rich_text": [{ "type": "text", "text": { "content": "{{2.key_deliverables[1]}}" } }]
    }
  }
]
```

### 2. Team Slack Notification

Add a **Slack (Create a Message)** module mapped to your internal `#client-onboarding` channel:

```text
🚨 *New Client Onboarded!*
• *Client:* {{1.client_name}}
• *Tier:* {{1.service_tier}}
• *Contact:* {{1.contact_person}} ({{1.contact_email}})
• *Notion Record:* {{3.url}}

*Executive Summary:*
>{{2.executive_summary}}
```

---

## JSON Blueprint Configuration

Below is the Make.com scenario JSON configuration blueprint. You can import this template directly into your Make.com dashboard.

```json
{
  "name": "Automated Client Onboarding Pipeline",
  "modules": [
    {
      "id": 1,
      "module": "gateway:CustomWebhook",
      "version": 1,
      "parameters": {
        "hook": 123456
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
      },
      "mapper": {
        "messages": [
          {
            "role": "system",
            "content": "You are an AI assistant. Extract executive summary and deliverables in JSON."
          },
          {
            "role": "user",
            "content": "Analyze intake: Client={{1.client_name}}, Goals={{1.project_goals}}"
          }
        ]
      }
    },
    {
      "id": 3,
      "module": "notion:createAPage",
      "version": 1,
      "parameters": {
        "database_id": "notion_database_guid_here"
      },
      "mapper": {
        "parent": { "database_id": "notion_database_guid_here" },
        "properties": {
          "Name": { "title": [{ "text": { "content": "{{1.client_name}}" } }] },
          "Email": { "email": "{{1.contact_email}}" },
          "Summary": { "rich_text": [{ "text": { "content": "{{2.executive_summary}}" } }] }
        }
      }
    },
    {
      "id": 4,
      "module": "slack:createAMessage",
      "version": 1,
      "parameters": {
        "channelType": "public",
        "channelId": "C0123456789"
      },
      "mapper": {
        "text": "New Client Onboarded: {{1.client_name}} - {{3.url}}"
      }
    }
  ],
  "routes": [
    {
      "source": 1,
      "targets": [2]
    },
    {
      "source": 2,
      "targets": [3]
    },
    {
      "source": 3,
      "targets": [4]
    }
  ]
}
```

---

## Error Handling & Production Guidelines

Building production-ready Make scenarios requires resilient error-handling logic to prevent flow interruptions during traffic spikes or external API downtime.

```
       [ Core Module ]
              │
              ▼ (On Error)
      [ Router / Handler ]
     ┌────────┴────────┐
     ▼                 ▼
[ Break Module ]  [ Slack Alert ]
 (Retry Attempt)   (Dev On-Call)
```

### 1. Handling API Rate Limits & Backoff Strategies
* **OpenAI API Rate Limits (429 HTTP Code)**: Right-click the OpenAI module and attach a **Retry Direct Directive**. Set retry attempts to `3` with a time interval of `2` minutes using exponential backoff.
* **Notion API Limits**: The Notion API allows up to 3 requests per second. When running bulk operations, insert a **Sleep Module** (configured to `1000ms`) inside your iteration loops.

### 2. Managing JSON Parsing & Hallucination Failures
* AI outputs can occasionally return malformed JSON. Wrap the OpenAI execution within a **Parse JSON** tool combined with an **Error Handler Directive (Ignore / Fallback)**.
* **Fallback Strategy**: If OpenAI fails, use standard input strings directly for the Notion record properties so the workflow completes successfully without losing the client's information.

### 3. Data Sanitization & Webhook Security
* Set up a **Data Pass-Through Validation Filter** immediately after the webhook trigger to reject malformed payload data.
* Implement a shared secret header (e.g., `X-Signature-Token`) between your intake form system and the webhook listener to reject unauthorized requests.