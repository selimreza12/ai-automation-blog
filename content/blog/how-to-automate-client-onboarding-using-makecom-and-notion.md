---
title: "How to automate client onboarding using Make.com and Notio"
excerpt: "A complete step-by-step technical guide to automating workflows with AI and modern APIs."
publishedAt: "2026-12-29"
category: "Agency Automation"
author: "Md. Selim Reza"
tags: ["Automation", "Make.com", "AI Workflows"]
workflowTool: "Make.com"
featured: false
---

Manual client onboarding is a silent productivity killer for digital agencies and B2B service providers. The friction between intake form submission, manual project setup, requirement mapping, and team notification creates delays and introduces human error. 

By unifying **Make.com**, **OpenAI**, and **Notion**, you can create an autonomous onboarding engine that transforms raw form responses into fully populated client dashboards, customized project checklists, and instant team notifications—all in under 30 seconds.

---

## Architecture Overview

The system operates on an event-driven micro-workflow pattern. Here is the high-level architecture of the automation pipeline:

```
[ Intake Form / Webhook ] 
           │
           ▼
[ Data Validation & Filtering ] ──(Invalid Payload)──► [ Error Log / Alert ]
           │
           ▼
[ OpenAI GPT-4o API Engine ] (Extracts Scope, Generates Checklist & Summary)
           │
           ▼
[ Notion Workspace API ] (Creates Client Page, Sets Database Metadata)
           │
           ▼
[ Dispatch Engine ] ──► [ Slack Internal Alert ]
                    └──► [ Dynamic Client Welcome Email ]
```

1. **Input Trigger**: A custom webhook receives a JSON payload from an intake form (e.g., Tally, Typeform, or a custom frontend).
2. **Validation Layer**: Make.com filters validate payload integrity, formatting email addresses, and asserting required values.
3. **AI Processing Layer**: An OpenAI module analyzes unstructured client goals, generates an executive summary, and builds a customized onboarding task list.
4. **Data Storage & Sync Layer**: The Notion API dynamically creates a new client portal page inside a master database with auto-assigned properties.
5. **Notification Layer**: The engine alerts the team via Slack with direct links to the Notion portal and emails the client their onboarding welcome packet.

---

## Step 1: Setting Up the Trigger & Payload

To keep our automation decoupled from specific form builders, we start with a native **Custom Webhook** trigger in Make.com.

### 1. Create the Webhook Node
Add a **Webhooks -> Custom Webhook** module in Make.com. Set the webhook name to `Client Onboarding Intake` and copy the generated endpoint URL.

### 2. Sample Inbound JSON Payload
Configure your client form to send a POST request with the following JSON structure upon submission:

```json
{
  "client_name": "Acme Innovations",
  "contact_name": "Jane Doe",
  "contact_email": "jane@acmeinnovations.com",
  "contract_value": 15000,
  "project_scope": "We need a full rebrand, enterprise web application build, and modern design system setup for our SaaS product line.",
  "tech_stack": ["React", "Node.js", "Tailwind CSS"],
  "target_launch_date": "2027-03-31"
}
```

### 3. Payload Validation Setup
Add a Make.com **Filter** right after the Webhook module with the following conditions:

* `contact_email` **Contains** `@`
* `client_name` **Exists**
* `project_scope` **Length greater than** `20`

This prevents malformed requests or incomplete submissions from running downstream AI operations.

---

## Step 2: Processing Data with AI

Raw client inputs are often unstructured and disorganized. We use OpenAI’s **GPT-4o API** to structure the project scope into actionable tasks and an executive summary.

### OpenAI Module Configuration
* **Module**: OpenAI -> Create a Completion (Prompt System)
* **Model**: `gpt-4o`
* **Response Format**: `json_object`

### System & User Prompt Chains

#### System Prompt:
```text
You are an expert agency operations architect. Your job is to process raw client intake responses and transform them into structured JSON output containing an executive summary, key risks, and a 4-step actionable onboarding checklist.
Return strictly valid JSON with key structures: "summary", "risks", and "checklist".
```

#### User Prompt:
```text
Client Name: {{1.client_name}}
Scope Description: {{1.project_scope}}
Tech Stack: {{join(1.tech_stack; ", ")}}
Target Launch: {{1.target_launch_date}}

Analyze the data above and return the response in this structure:
{
  "summary": "Concise 2-sentence executive summary.",
  "risks": ["Risk 1", "Risk 2"],
  "checklist": [
    "Task 1: Detailed action item",
    "Task 2: Detailed action item",
    "Task 3: Detailed action item",
    "Task 4: Detailed action item"
  ]
}
```

### Parse the JSON Output
Add a **JSON -> Parse JSON** module directly after the OpenAI module, mapping the output text string from OpenAI into structured variables (`summary`, `risks`, `checklist`).

---

## Step 3: Dispatch & CRM Sync

With structured data ready, we sync to our single source of truth: **Notion**.

### 1. Notion Database Schema
Ensure your target Notion database has the following properties configured:

| Property Name | Property Type | Description |
| :--- | :--- | :--- |
| `Client Name` | Title | Primary page name |
| `Status` | Select | Values: `Onboarding`, `Active`, `Offboarding` |
| `Contact Email` | Email | Direct client email |
| `Contract Value`| Number | Dollar amount |
| `AI Summary` | Text | Executive summary block |
| `Launch Target` | Date | Target deployment date |

### 2. Configure the Notion Module in Make.com
Add a **Notion -> Create a Database Item** module:

* **Database ID**: Select your target Clients database.
* **Client Name**: `{{1.client_name}}`
* **Status**: `Onboarding`
* **Contact Email**: `{{1.contact_email}}`
* **Contract Value**: `{{1.contract_value}}`
* **AI Summary**: `{{3.summary}}`

To add the AI-generated checklist into the Notion page body, map the parsed array items into the **Content** parameter using Notion block structures (e.g., To-do blocks).

```text
## Executive Summary
{{3.summary}}

## Identified Technical Risks
- {{join(3.risks; "\n- ")}}

## Automated Onboarding Checklist
- [ ] {{3.checklist[1]}}
- [ ] {{3.checklist[2]}}
- [ ] {{3.checklist[3]}}
- [ ] {{3.checklist[4]}}
```

### 3. Notification Dispatch

#### Internal Slack Notification
Add a **Slack -> Create a Message** module targeting your `#agency-alerts` channel:

```text
🚀 *New Client Onboarded!*
*Client:* {{1.client_name}}
*Value:* ${{1.contract_value}}
*Notion Portal:* {{4.url}}

*Executive Summary:*
>{{3.summary}}
```

#### Client Welcome Email (SendGrid / Email Module)
Send an automated confirmation email to `{{1.contact_email}}` containing next steps, standard timeline expectations, and a link to schedule their kick-off meeting.

---

## JSON Blueprint Configuration

Below is a simplified Make.com scenario blueprint configuration representing this workflow engine:

```json
{
  "name": "Production Client Onboarding Pipeline",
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
      "module": "openai:createChatCompletion",
      "version": 1,
      "parameters": {
        "model": "gpt-4o",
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
      "module": "notion:createDatabaseItem",
      "version": 1,
      "parameters": {
        "databaseId": "db_notion_client_hub"
      }
    },
    {
      "id": 5,
      "module": "slack:createPostMessage",
      "version": 1,
      "parameters": {
        "channel": "C012345678"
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

To run this pipeline in a production environment, implement these stability practices:

### 1. Retry Logic & Rate Limits
* **OpenAI Rate Limits**: Configure a **Break Directive** on the OpenAI module with an exponential backoff (e.g., 3 retries spaced 1, 5, and 15 minutes apart) to handle temporary HTTP `429` (Too Many Requests) errors.
* **Notion API Constraints**: Notion limits requests to roughly 3 requests per second per integration token. Avoid running batch iterations concurrently without a **Sleep** module set to 350ms.

### 2. Edge Case Mitigation
* **Missing Fields**: Set up **Fallback Values** using Make’s `ifEmpty()` function. Example: `{{ifEmpty(1.contact_name; "Valued Client")}}`.
* **Malformed AI JSON**: OpenAI occasionally returns unparsed Markdown fences (e.g., ```json). Use string replacement expressions `replace(text; "/```json|```/"; "")` before passing to the JSON parser module.

### 3. Webhook Security
* Enable **HMAC Signature Verification** on your Webhook payload to ensure requests originate exclusively from your verified form provider.
* Secure all sensitive credentials using Make's built-in OAuth connections instead of embedding raw API keys inside module fields.