---
title: "How to automate client onboarding using Make.com and Notion"
excerpt: "A complete step-by-step technical guide to automating workflows with AI and modern APIs."
publishedAt: "2026-12-24"
category: "Agency Automation"
author: "Md. Selim Reza"
tags: ["Automation", "Make.com", "AI Workflows"]
workflowTool: "Make.com"
featured: false
---

## Architecture Overview

Manual onboarding creates friction, increases time-to-value, and introduces human error during data entry. This guide walks through an end-to-end, production-ready AI onboarding pipeline that captures raw client intake submissions, processes unformatted scope descriptions using LLMs, creates a fully populated client portal inside Notion, and dispatches real-time team notifications.

### Data Flow Pipeline

```
[ Form / Webhook Input ]
           │
           ▼
[ Data Validation & Filtering ]
           │
           ▼
[ OpenAI Module (JSON Mode) ]
   ├── Executive Summary
   ├── Risk Analysis
   └── Actionable Milestones
           │
           ▼
[ Notion API Integration ]
   ├── Search Existing Clients
   ├── Create Master CRM Record
   └── Generate Structured Workspace
           │
           ▼
[ Slack / Email Notification ]
```

### Infrastructure Components

1. **Trigger Component**: Native Custom Webhook (captures JSON payloads from Typeform, Tally, or custom web apps).
2. **AI Processing Layer**: OpenAI API (`gpt-4o`) with Structured Outputs / JSON schema validation.
3. **Storage & Workspace Layer**: Notion API (Database Items + Block Children appending).
4. **Notification Engine**: Slack API / SMTP Webhook for internal alerts.

---

## Step 1: Setting Up the Trigger & Payload

The automation begins with a raw webhook listener configured in Make.com (`Custom Webhook` module). This ensures low latency and compatibility with any frontend form provider.

### Webhook Data Schema

Set up your form tool or API client to send a `POST` request with the following JSON schema:

```json
{
  "submissionId": "sub_98427501",
  "clientInfo": {
    "companyName": "Acme Dynamics",
    "contactName": "Jane Doe",
    "contactEmail": "jane@acmedynamics.com",
    "tier": "Enterprise"
  },
  "projectDetails": {
    "rawScope": "We need to migrate our legacy PostgreSQL database to a serverless architecture, build a real-time dashboard for inventory, and integrate our ERP with Shopify. Target launch is Q3.",
    "estimatedBudget": "$45,000",
    "targetLaunchDate": "2026-09-30"
  }
}
```

### Input Validation & Router Logic

Add a **Filter** immediately following the Webhook module to prevent malformed data from executing downstream tasks:

* **Condition 1**: `clientInfo.contactEmail` **Contains** `@`
* **Condition 2**: `clientInfo.companyName` **Exists**
* **Condition 3**: `projectDetails.rawScope` **Length >** `20`

If the payload fails validation, route execution to a fallback path that logs an incident in your monitoring dashboard or returns an HTTP `400 Bad Request` response.

---

## Step 2: Processing Data with AI

Unstructured client responses often contain vague descriptions that require normalization. We deploy an OpenAI module (`Create a Completion`) using `gpt-4o` with strictly controlled JSON outputs.

### System Prompt Engineering

Set the **System Prompt** to strictly enforce JSON output structure:

```text
You are an expert agency operations manager and technical program lead. 
Your task is to analyze raw client intake notes and return a clean, structured JSON payload.

Rules:
1. Extract a concise 2-sentence executive summary.
2. Break down the project into 3-5 high-level sequential milestones.
3. Identify potential technical or timeline risks.
4. Output MUST conform strictly to the specified JSON schema without conversational text or markdown code blocks.
```

### OpenAI Structured Output Schema Configuration

Configure the OpenAI module setting `Response Format` to `JSON Object`. Pass the following user prompt:

```text
Analyze the following client intake submission:
Company Name: {{1.clientInfo.companyName}}
Raw Scope: {{1.projectDetails.rawScope}}
Target Date: {{1.projectDetails.targetLaunchDate}}

Return the output in this strict JSON format:
{
  "executiveSummary": "string",
  "technicalComplexity": "Low" | "Medium" | "High",
  "milestones": [
    {
      "phase": "string",
      "description": "string",
      "estimatedWeeks": number
    }
  ],
  "riskFactors": ["string"]
}
```

---

## Step 3: Dispatch & CRM Sync

Once the unstructured text is formatted by OpenAI, pass the synthesized object to Notion to create the client directory item and workspace.

### Notion Database Schema Setup

Ensure your target Notion Database ("Clients") includes the following properties:

| Property Name | Property Type | Value Source |
| :--- | :--- | :--- |
| **Company Name** | Title | `{{1.clientInfo.companyName}}` |
| **Primary Contact** | Email | `{{1.clientInfo.contactEmail}}` |
| **Status** | Select | `Onboarding` |
| **Account Tier** | Select | `{{1.clientInfo.tier}}` |
| **Complexity** | Select | `{{3.technicalComplexity}}` |
| **Executive Summary** | Text | `{{3.executiveSummary}}` |
| **Created Date** | Date | `{{now}}` |

### Dynamic Notion Block Generation

Use the **Notion: Append Page Children** module to automatically construct the page body inside the newly created database item:

1. **Heading 2 Block**: `Executive Overview`
2. **Paragraph Block**: `{{3.executiveSummary}}`
3. **Heading 2 Block**: `Onboarding Milestones`
4. **Bullet List Items**: Iterate over the `{{3.milestones}}` array using Make's `map()` or nested iterator to append each phase:
   * `{{item.phase}}: {{item.description}} (Est: {{item.estimatedWeeks}} wks)`
5. **Callout Block (Warning style)**: `Risk Factors: {{join(3.riskFactors; ", ")}}`

### Real-Time Slack Dispatch

Send an internal notification to `#ops-onboarding` with action buttons linking directly to the new Notion page URL.

```json
{
  "channel": "#ops-onboarding",
  "text": "🚀 *New Client Onboarding Initiated: {{1.clientInfo.companyName}}*",
  "blocks": [
    {
      "type": "section",
      "text": {
        "type": "mrkdwn",
        "text": "*New Client Onboarded*\n*Client:* {{1.clientInfo.companyName}}\n*Tier:* {{1.clientInfo.tier}}\n*Complexity:* {{3.technicalComplexity}}"
      }
    },
    {
      "type": "section",
      "text": {
        "type": "mrkdwn",
        "text": "*Summary:* {{3.executiveSummary}}"
      }
    },
    {
      "type": "actions",
      "elements": [
        {
          "type": "button",
          "text": {
            "type": "plain_text",
            "text": "Open Notion Workspace"
          },
          "url": "{{4.url}}"
        }
      ]
    }
  ]
}
```

---

## JSON Blueprint Configuration

Below is the standard Make.com scenario blueprint structure for this pipeline. Copy and import this standard schema directly into your Make scenario workspace.

```json
{
  "name": "Production AI Client Onboarding Pipeline",
  "modules": [
    {
      "id": 1,
      "module": "gateway:CustomWebhook",
      "version": 1,
      "parameters": {
        "hook": 12345,
        "maxResults": 1
      },
      "mapper": {}
    },
    {
      "id": 2,
      "module": "json:ParseJSON",
      "version": 1,
      "parameters": {},
      "mapper": {
        "json": "{{1.data}}"
      }
    },
    {
      "id": 3,
      "module": "openai-gpt3:createChatCompletion",
      "version": 1,
      "parameters": {
        "model": "gpt-4o",
        "response_format": { "type": "json_object" }
      },
      "mapper": {
        "messages": [
          {
            "role": "system",
            "content": "You are an AI assistant parsing client intake forms into valid JSON structure with keys: executiveSummary, technicalComplexity, milestones, riskFactors."
          },
          {
            "role": "user",
            "content": "Company: {{2.clientInfo.companyName}}\nScope: {{2.projectDetails.rawScope}}"
          }
        ]
      }
    },
    {
      "id": 4,
      "module": "notion:createDatabaseItem",
      "version": 1,
      "parameters": {
        "databaseId": "01234567-89ab-cdef-0123-456789abcdef"
      },
      "mapper": {
        "properties": {
          "Company Name": { "title": [{ "text": { "content": "{{2.clientInfo.companyName}}" } }] },
          "Primary Contact": { "email": "{{2.clientInfo.contactEmail}}" },
          "Status": { "select": { "name": "Onboarding" } },
          "Complexity": { "select": { "name": "{{3.technicalComplexity}}" } }
        }
      }
    },
    {
      "id": 5,
      "module": "slack:createMessage",
      "version": 1,
      "parameters": {
        "channel": "C0123456789"
      },
      "mapper": {
        "text": "New client onboarded: {{2.clientInfo.companyName}} - Link: {{4.url}}"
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

Deploying automated agency systems requires strict safeguards to handle API outages, rate limits, and non-deterministic AI behavior.

### 1. Handling API Rate Limits & Backoff

* **OpenAI API**: Subject to Tier Rate Limits (TPM/RPM). Attach a **Break Error Handler** to the OpenAI module. Set execution parameters to **3 retries** at an **interval of 5 minutes**.
* **Notion API**: Standard request limits are roughly 3 requests per second. Use Make's **Rate Limiter** or place a **Sleep (Delay)** module set to `1000ms` if iterating over multiple task items.

### 2. Guarding Against Malformed AI Output

Even in JSON Mode, LLM structural drift can occur. Prevent pipeline breaks with a dedicated validation step:

* Add a **Parse JSON** module immediately following OpenAI output.
* If JSON parsing throws an error, direct the execution to a **Fallback Route** using a static template instead of halting execution:

```
[ OpenAI Module ] ──( Error: Malformed JSON )──> [ Direct Fallback Route ]
                                                        │
                                                        ▼
                                           [ Write Raw Scope to Notion ]
```

### 3. Idempotency and Duplication Prevention

To avoid creating duplicate Notion client workspaces if webhooks fire twice (e.g., user multi-clicks submit):

1. Place a **Notion: Search Objects** module *before* creation.
2. Query the Notion Database for `Primary Contact Equals {{1.clientInfo.contactEmail}}`.
3. Add a filter: **Only process creation path if returned array length Equals 0**.
4. If length > 0, direct execution to an **Update Record** module instead of **Create Record**.