---
title: "How to automate client onboarding using Make.com and Notio"
excerpt: "A complete step-by-step technical guide to automating workflows with AI and modern APIs."
publishedAt: "2026-12-13"
category: "Agency Automation"
author: "Md. Selim Reza"
tags: ["Automation", "Make.com", "AI Workflows"]
workflowTool: "Make.com"
featured: false
---

## Architecture Overview

Manual client onboarding creates operational friction, delays time-to-value, and introduces human error during data transposition. This architecture establishes a fully automated, event-driven pipeline that ingests client intake data, enriches and structures it using LLMs, constructs a workspace inside Notion, and alerts internal account managers.

```
┌─────────────────┐     ┌──────────────────┐     ┌───────────────────┐
│ Client Intake   │───> │ Make.com Webhook │───> │ Data Sanitization │
│ (Typeform/Form) │     │ (Custom Listener)│     │ & Validation      │
└─────────────────┘     └──────────────────┘     └───────────────────┘
                                                           │
                                                           ▼
┌─────────────────┐     ┌──────────────────┐     ┌───────────────────┐
│ Slack/Email     │ <───│ Notion Database  │ <───│ OpenAI GPT-4o     │
│ Dispatch        │     │ Page Creation    │     │ JSON Extraction   │
└─────────────────┘     └──────────────────┘     └───────────────────┘
```

The data flow operates via the following pipeline:
1. **Input Trigger**: A custom webhook listener receives the raw submission payload from an onboarding form (Typeform/Tally/Custom React App).
2. **Validation Layer**: Make.com filters validate required properties (email syntax, non-empty fields) and sanitize string inputs.
3. **AI Processing Layer**: An OpenAI API call processes unstructured text fields (e.g., project scope, goals) into a deterministic JSON object containing calculated project risk, summary, and action items.
4. **Data Storage & Orchestration**: Make.com instantiates a new page in the target Notion Client Portal database, populating structured relational fields and rich-text content blocks.
5. **Notification Dispatch**: A Slack Webhook delivers a rich layout card containing direct links to the generated Notion workspace and AI analysis to the team workspace.

---

## Step 1: Setting Up the Trigger & Payload

To capture client data with high reliability, we implement a **Custom Webhook** module in Make.com rather than relying on polling triggers. This guarantees sub-second execution latency.

### 1. Configure Webhook Endpoint
In your Make.com scenario:
1. Add a **Webhooks -> Custom Webhook** module.
2. Generate a new hook address (e.g., `https://hook.us1.make.com/your-unique-hash`).
3. Send a sample payload using `curl` or Postman to establish the data schema:

```json
{
  "submission_id": "sub_8f92a11b",
  "client_name": "Acme Corp",
  "contact_person": "Sarah Connor",
  "contact_email": "sarah@acmecorp.com",
  "budget": 25000,
  "project_scope": "We need an enterprise AI integration with our existing CRM. Key features must include automated ticket routing, context-aware RAG search across knowledge bases, and multi-language support. Timeline is 6 weeks.",
  "submitted_at": "2026-12-13T10:15:30Z"
}
```

### 2. Validation and Sanitization Rules
Insert a **Data Parser / Basic Filter** immediately after the Webhook module. Set the criteria to strictly drop invalid payloads before hitting paid API endpoints:

* **Filter Condition 1**: `contact_email` Contains `@`
* **Filter Condition 2**: `client_name` Exists
* **Filter Condition 3**: `project_scope` Length > 20 characters

Use Make’s built-in string functions to sanitize the incoming text:
* Trim spaces: `{{trim(1.contact_email)}}`
* Lowercase emails: `{{lower(1.contact_email)}}`

---

## Step 2: Processing Data with AI

Raw onboarding responses are often verbose or unstructured. We route the sanitized data to an OpenAI module (`/v1/chat/completions`) using `gpt-4o` with strictly enforced **Structured Outputs** (JSON Schema mode) to ensure parsing accuracy.

### 1. OpenAI Connection Setup
Add the **OpenAI -> Create a Completion (v2)** module and configure it with the following parameters:

* **Model**: `gpt-4o`
* **Response Format**: `json_object`

### 2. System and User Prompt Design

**System Prompt:**
```text
You are an expert technical project manager analyzing a new client onboarding request.
Analyze the intake details and output a JSON object adhering strictly to the schema provided.
Do not include any conversational text or markdown formatting (such as ```json) outside the pure JSON output.

Target JSON Schema:
{
  "executive_summary": "string (max 3 sentences)",
  "risk_score": "number (1-5, where 5 is high risk/complexity)",
  "tech_stack_requirements": ["string"],
  "suggested_milestones": [
    {
      "phase": "string",
      "deliverables": "string"
    }
  ]
}
```

**User Prompt:**
```text
Client Name: {{1.client_name}}
Budget: ${{1.budget}}
Project Scope: {{1.project_scope}}
```

### 3. Parse JSON Output
Add a **JSON -> Parse JSON** module directly after the OpenAI step. Pass the `choices[].message.content` string from the OpenAI response into the `JSON String` field. This converts the LLM text output into native Make.com collection variables for downstream mapping.

---

## Step 3: Dispatch & CRM Sync

With structured output available, the scenario synchronizes the pipeline with Notion and notifies the team via Slack.

### 1. Notion Database Mapping
Add the **Notion -> Create a Database Item** module. Select your target **Clients Database**.

Map the incoming payload and AI output fields into Notion's property structure:

| Notion Property | Type | Mapping Value |
| :--- | :--- | :--- |
| **Client Name** | Title | `{{1.client_name}}` |
| **Status** | Select | `Onboarding` |
| **Contact Email** | Email | `{{1.contact_email}}` |
| **Budget** | Number | `{{1.budget}}` |
| **Risk Rating** | Number | `{{3.risk_score}}` |
| **Tech Stack** | Multi-select | `{{3.tech_stack_requirements}}` |

#### Creating Rich Page Content
In the **Page Content** section of the Notion module, render the executive summary and milestones dynamically using Markdown syntax blocks:

```markdown
## Executive Summary
{{3.executive_summary}}

## Recommended Milestones
{{#each 3.suggested_milestones}}
- **{{this.phase}}**: {{this.deliverables}}
{{/each}}
```

### 2. Team Notification (Slack Dispatch)
Add a **Slack -> Create a Message** module targeting your `#client-onboarding` channel. Use Slack Block Kit syntax for cleanly formatted output:

```json
{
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
          "text": "*Contact:*\n{{1.contact_person}} ({{1.contact_email}})"
        },
        {
          "type": "mrkdwn",
          "text": "*Budget:*\n${{1.budget}}"
        }
      ]
    },
    {
      "type": "section",
      "text": {
        "type": "mrkdwn",
        "text": "*AI Summary:*\n{{3.executive_summary}}\n\n*Risk Score:* {{3.risk_score}}/5"
      }
    },
    {
      "type": "actions",
      "elements": [
        {
          "type": "button",
          "text": {
            "type": "plain_text",
            "text": "Open Notion Page"
          },
          "url": "{{4.url}}",
          "style": "primary"
        }
      ]
    }
  ]
}
```

---

## JSON Blueprint Configuration

Below is a reference representation of the Make.com scenario topology. Import or mirror this configuration pattern directly into your Make scenario editor.

```json
{
  "name": "Automated Client Onboarding Pipeline",
  "modules": [
    {
      "id": 1,
      "module": "gateway:CustomWebhook",
      "version": 1,
      "parameters": {
        "hook": "client_onboarding_intake"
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
      "module": "json:ParseJSON",
      "version": 1,
      "parameters": {
        "jsonString": "{{2.choices[1].message.content}}"
      }
    },
    {
      "id": 4,
      "module": "notion:createADatabaseItem",
      "version": 1,
      "parameters": {
        "database_id": "notion_client_db_id"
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
    { "source": 1, "target": 2 },
    { "source": 2, "target": 3 },
    { "source": 3, "target": 4 },
    { "source": 4, "target": 5 }
  ]
}
```

---

## Error Handling & Production Guidelines

Production workflows must gracefully handle API limits, downtime, and malformed inputs.

```
       [Main Pipeline Execution]
                  │
                  ▼
         ( API Fail / Rate Limit? )
                 / \
               YES  NO
               /     \
              ▼       ▼
    [ Error Directive ]  [ Complete Execution ]
            │
      ┌─────┴───────────────┐
      │                     │
      ▼                     ▼
[ Break Directive ]  [ Commit Directive ]
 (Retry with Exponential   (Store to Dead Letter
       Backoff)             Queue Database)
```

### 1. Handling API Rate Limits & Transient Failures
* **OpenAI 429 / 503 Errors**: Right-click the OpenAI module and attach an **Error Handlerdirective -> Break**. Set retry attempts to `3` with an interval of `1` minute using exponential backoff.
* **Notion Rate Limits (3 requests/sec)**: Enable **Sequential Execution** in Scenario Settings to prevent parallel instances from exceeding Notion's API limits.

### 2. Fallback Mechanisms & Dead-Letter Queues (DLQ)
* Attach a **Commit / Ignore** handler to the primary flow. If an unexpected JSON schema failure occurs during LLM execution, route the raw input payload to a **Notion DLQ Database** or alert the team via a Slack `#alerts` channel with the raw JSON for manual review.

### 3. Data Privacy and Idempotency
* **Idempotency Check**: To prevent double-onboarding from repeated form submissions, query the Notion database for an existing `submission_id` before invoking the OpenAI module. Add a filter to terminate execution if a record already exists.
* **PII Compliance**: Ensure data retention policies in OpenAI match compliance requirements (zero data retention for API callers where applicable). Mask sensitive payment details or PII prior to passing text into LLM prompts.