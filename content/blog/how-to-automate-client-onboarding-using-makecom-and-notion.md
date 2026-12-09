---
title: "How to automate client onboarding using Make.com and Notio"
excerpt: "A complete step-by-step technical guide to automating workflows with AI and modern APIs."
publishedAt: "2026-12-09"
category: "Agency Automation"
author: "Md. Selim Reza"
tags: ["Automation", "Make.com", "AI Workflows"]
workflowTool: "Make.com"
featured: false
---

## Architecture Overview

Manual client onboarding is expensive, slow, and error-prone. Converting raw intake data into actionable CRM records requires parsing unstructured text, assessing project requirements, and updating internal communication channels.

This production-ready architecture leverages **Make.com** as an orchestration engine, **OpenAI** for data parsing and enrichment, **Notion** as a centralized CRM, and **Slack** for real-time team dispatch.

```
[ Intake Form (Typeform/Tally) ]
               │
               ▼ (HTTPS POST Webhook Payload)
[ Module 1: Make.com Custom Webhook ]
               │
               ▼ (Validate Payload & Data Hygiene)
[ Module 2: OpenAI (GPT-4o JSON Extraction) ]
               │
               ▼ (Structured Data & Action Items)
[ Module 3: Notion API (Create Database Item) ]
               │
               ▼ (Success Signal)
[ Module 4: Slack API (Dispatch Team Alert) ]
```

### Flow Breakdown
1. **Trigger & Validation**: Raw payload received via webhooks, validated against required field schemas.
2. **AI Enrichment**: Unstructured text parsed into clean, deterministic JSON containing project scopes, complexity scores, and recommended tech stacks.
3. **CRM Synchronization**: Normalized payload written to Notion via database block attributes.
4. **Team Notification**: Structured summary dispatched to dedicated Slack operational channels.

---

## Step 1: Setting Up the Trigger & Payload

We initiate the scenario using Make’s **Custom Webhook** module to listen for inbound HTTP POST requests from client intake forms (e.g., Tally, Typeform, or custom frontend forms).

```
Module Type: Webhooks -> Custom Webhook
Webhook Name: Client Intake Webhook (Production)
Data Structure: Strict Payload Parsing Enabled
```

### Raw Input Payload Sample
Below is the standard JSON structure received from the client intake form submission:

```json
{
  "submission_id": "sub_99A8F21D",
  "submitted_at": "2026-12-09T08:30:00Z",
  "client_info": {
    "company_name": "Acme Dynamics",
    "contact_name": "Jane Doe",
    "contact_email": "jane@acmedynamics.io",
    "budget_range": "$10k - $25k"
  },
  "raw_brief": "We need an enterprise automated reporting pipeline connecting Snowflake to Notion and Slack. The solution must support backoff retries and process up to 50k events daily. Timeline is tight—need completion in 3 weeks."
}
```

### Data Hygiene Filter
Immediately following the Webhook trigger, insert a **Filter** module to discard invalid payloads before invoking downstream API resources:

* **Condition 1**: `client_info.contact_email` **Contains** `@`
* **Condition 2**: `raw_brief` **Length** **Greater than** `20`

---

## Step 2: Processing Data with AI

Unstructured form answers vary significantly in formatting and length. We pass the raw brief to the **OpenAI Module (`gpt-4o`)** utilizing Structured Outputs (`response_format: { type: "json_object" }`) to generate clean schema-bound attributes.

### System Prompt
```text
You are an executive systems architect. Analyze incoming agency client intake briefs and extract structured operational metadata.

Output strictly valid JSON matching this schema:
{
  "project_summary": "string (max 3 sentences)",
  "technical_stack": ["array", "of", "strings"],
  "complexity_rating": "Low" | "Medium" | "High",
  "key_deliverables": ["array", "of", "strings"],
  "estimated_weeks": number
}
```

### User Prompt Mapping
```text
Company: {{1.client_info.company_name}}
Budget: {{1.client_info.budget_range}}
Brief: {{1.raw_brief}}
```

### OpenAI Response Payload
```json
{
  "project_summary": "Build a scalable, automated reporting pipeline integrating Snowflake with Notion and Slack for high-volume data events.",
  "technical_stack": ["Snowflake", "Notion API", "Slack API", "Make.com"],
  "complexity_rating": "High",
  "key_deliverables": [
    "Snowflake webhook integration",
    "Data aggregation engine",
    "Notion report generator",
    "Real-time Slack error alert system"
  ],
  "estimated_weeks": 3
}
```

---

## Step 3: Dispatch & CRM Sync

With structured JSON data available, we perform multi-destination synchronization across Notion and Slack.

### 1. Notion API Integration
Insert the **Notion -> Create a Database Item** module and bind database properties directly to the AI output and intake metadata.

| Notion Field Name | Field Type | Mapped Value |
| :--- | :--- | :--- |
| **Client Name** | Title | `{{1.client_info.company_name}}` |
| **Contact Email** | Email | `{{1.client_info.contact_email}}` |
| **Complexity** | Select | `{{2.complexity_rating}}` |
| **Tech Stack** | Multi-select | `{{2.technical_stack}}` |
| **Project Summary** | Text | `{{2.project_summary}}` |
| **Est. Timeline** | Number | `{{2.estimated_weeks}}` |
| **Status** | Status | `Onboarding Needed` |

### 2. Team Slack Notification
Insert the **Slack -> Create a Message** module targeted at `#client-onboarding`. Use formatted Block Kit blocks for high readability:

```json
{
  "text": "🚀 *New Client Onboarded: {{1.client_info.company_name}}*",
  "blocks": [
    {
      "type": "header",
      "text": {
        "type": "plain_text",
        "text": "🚀 New Client Intake Received"
      }
    },
    {
      "type": "section",
      "fields": [
        {
          "type": "mrkdwn",
          "text": "*Client:*\n{{1.client_info.company_name}}"
        },
        {
          "type": "mrkdwn",
          "text": "*Complexity:*\n{{2.complexity_rating}}"
        }
      ]
    },
    {
      "type": "section",
      "text": {
        "type": "mrkdwn",
        "text": "*Summary:*\n{{2.project_summary}}"
      }
    }
  ]
}
```

---

## JSON Blueprint Configuration

Below is a core configuration slice representing the scenario flow logic for Make.com imports.

```json
{
  "name": "Production Client Onboarding Pipeline",
  "modules": [
    {
      "id": 1,
      "module": "gateway:CustomWebhook",
      "version": 1,
      "parameters": {
        "hook": 123456,
        "maxResults": 1
      }
    },
    {
      "id": 2,
      "module": "openai-gpt3:createChatCompletion",
      "version": 1,
      "parameters": {
        "model": "gpt-4o",
        "response_format": { "type": "json_object" },
        "temperature": 0.2
      }
    },
    {
      "id": 3,
      "module": "notion:createADatabaseItem",
      "version": 2,
      "parameters": {
        "databaseId": "db_notion_crm_intake_2026"
      }
    },
    {
      "id": 4,
      "module": "slack:createAMessage",
      "version": 1,
      "parameters": {
        "channelType": "public",
        "channelId": "C0123456789"
      }
    }
  ],
  "routes": [
    {
      "source": 1,
      "target": 2,
      "filter": {
        "name": "Valid Intake Payload",
        "conditions": [
          [
            {
              "a": "{{1.client_info.contact_email}}",
              "o": "text:contains",
              "b": "@"
            }
          ]
        ]
      }
    },
    {
      "source": 2,
      "target": 3
    },
    {
      "source": 3,
      "target": 4
    }
  ]
}
```

---

## Error Handling & Production Guidelines

Production workflows require strict resilience mechanisms to handle third-party API downtimes, rate limits, and malformed inputs.

### 1. API Rate Limiting & Backoff Strategies
* **OpenAI (HTTP 429)**: Attach an **Error Handler Routine** using the **Break** directive to the OpenAI module. Set execution parameters to **5 retries** with an **exponential backoff interval** (e.g., initial delay of 1 minute).
* **Notion Rate Limits**: Notion limits request spikes to 3 requests per second. Ensure Make.com scenario settings enable **Sequential Execution** rather than parallel batch processing when consuming high-frequency input queues.

### 2. Module Fallback Directives

```
[ Module 2: OpenAI ] ── (Error: Timeout / 500) ──► [ Fallback Module: Parse Raw Brief ]
                                                              │
                                                              ▼
                                                   [ Resume Main Route ]
```

* **Data Validation Exceptions**: Attach an **Ignore** directive or route unparseable messages to a dedicated Slack channel (`#automation-errors`) via an error-handling path. Include the `submission_id` and raw stack trace for rapid debugging.
* **Database Deadlocks**: Use fallback property values in Notion mapping (`{{2.complexity_rating; "Medium"}}`) to guarantee that missing fields do not block primary row creation.