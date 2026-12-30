---
title: "How to automate client onboarding using Make.com and Notion"
excerpt: "A complete step-by-step technical guide to automating workflows with AI and modern APIs."
publishedAt: "2026-12-30"
category: "Agency Automation"
author: "Md. Selim Reza"
tags: ["Automation", "Make.com", "AI Workflows"]
workflowTool: "Make.com"
featured: false
---

## Architecture Overview

Manual client onboarding creates operational bottlenecks, delays project kickoff times, and introduces human error into critical CRM data. This production-grade architecture automates the entire intake lifecycle—transforming raw intake form submissions into structured, enriched client workspaces inside Notion while notifying internal teams via Slack.

Here is the high-level system flow:

```
[ Ingest ]           [ Enrichment ]                  [ Data Sync ]                [ Dispatch ]
+------------+       +-------------------+           +------------------+         +------------------+
| Typeform / | ----> | Make.com Webhook  | --------> | OpenAI (GPT-4o)  | -------> | Notion API       |
| Webhook    |       | Payload Validator |           | JSON Parsing &   |          | Create Client    |
+------------+       +-------------------+           | Summarization    |          | Page & Database  |
                                                     +------------------+          +------------------+
                                                                                            |
                                                                                            v
                                                                                   +------------------+
                                                                                   | Slack & Email    |
                                                                                   | Alert Dispatch   |
                                                                                   +------------------+
```

### Key Components

1. **Input Trigger**: Custom Webhook receiving real-time intake payloads from client forms (e.g., Typeform, Tally, or custom web apps).
2. **Data Validation & Parsing**: Make.com filters ensuring required payload fields (email formats, non-empty company names) before execution.
3. **AI Processing Layer**: OpenAI `gpt-4o` module executing structured JSON output to extract key project goals, risk factors, tech stack requirements, and onboarding action items.
4. **CRM Sync**: Notion API creating a centralized **Client Hub** page, updating properties in the primary CRM database, and generating a standard onboarding checklist.
5. **Notification Dispatch**: Dynamic Slack message dispatched to `#agency-onboarding` and a personalized confirmation email sent to the client.

---

## Step 1: Setting Up the Trigger & Payload

To capture client intake data, construct a custom webhook in Make.com. Avoid polling triggers like "Watch Entries" where possible to minimize latency and unit consumption.

### 1. Webhook Setup in Make.com
1. Add a **Custom Webhook** trigger module in Make.com.
2. Generate a dedicated URL (e.g., `https://hook.us1.make.com/your-unique-token`).
3. Send a sample `POST` request to register the data structure.

### Sample Payload Schema (`application/json`)
```json
{
  "client_name": "Acme Corp",
  "contact_person": "Jane Doe",
  "contact_email": "jane@acmecorp.com",
  "service_tier": "Enterprise Retainer",
  "budget_range": "$10,000 - $25,000",
  "raw_project_brief": "We need to rebrand our SaaS platform and rebuild our marketing site on Next.js. Key requirements include integration with HubSpot and automated lead routing. Launch deadline is Q3."
}
```

### Payload Validation Rules
Place a **Filter** immediately following the Webhook module to prevent malformed data from executing downstream API calls:

* **Rule 1**: `contact_email` *Contains* `@` AND `contact_email` *Is not empty*
* **Rule 2**: `client_name` *Exists*
* **Rule 3**: `raw_project_brief` *Length: Text operators: Greater than* `20`

---

## Step 2: Processing Data with AI

Unstructured client briefs are difficult to map cleanly into CRM databases. We use OpenAI’s `gpt-4o` model inside Make.com to convert raw text into a deterministic JSON object.

### OpenAI Module Configuration
* **Module**: OpenAI (ChatGPT) -> *Create a Completion (Prompt System)*
* **Model**: `gpt-4o`
* **Response Format**: `JSON Object`

### System Prompt
```text
You are an expert agency operations strategist. Your task is to analyze raw client intake submissions and transform them into a structured JSON payload for CRM integration.

You must respond ONLY with valid JSON matching this schema:
{
  "project_summary": "string (max 3 sentences)",
  "primary_goals": ["string"],
  "detected_tech_stack": ["string"],
  "risk_assessment": "Low" | "Medium" | "High",
  "recommended_checklist": ["string"]
}
```

### User Prompt Mapping
```text
Client Name: {{1.client_name}}
Service Tier: {{1.service_tier}}
Raw Project Brief: {{1.raw_project_brief}}
```

### Parsing the Output
Use Make.com’s built-in `Parse JSON` module to convert the string output from OpenAI into usable variables for Notion mapping:

```json
{
  "jsonString": "{{2.choices[1].message.content}}"
}
```

---

## Step 3: Dispatch & CRM Sync

Once enriched data is available, populate Notion and alert team members.

### 1. Notion API Setup: Database Mapping
Use the **Notion -> Create a Database Item** module. Target your **Clients CRM** database ID.

| Notion Database Property | Type | Mapping Source |
| :--- | :--- | :--- |
| **Client Name** | Title | `{{1.client_name}}` |
| **Contact Email** | Email | `{{1.contact_email}}` |
| **Service Tier** | Select | `{{1.service_tier}}` |
| **Risk Level** | Select | `{{3.risk_assessment}}` |
| **AI Summary** | Rich Text | `{{3.project_summary}}` |
| **Status** | Status | `Onboarding` |

### 2. Append Dynamic Onboarding Blocks
Use **Notion -> Append a Page Child Block** to auto-populate the client workspace with actionable checklist items parsed from the AI step:

```json
[
  {
    "object": "block",
    "type": "heading_2",
    "heading_2": {
      "rich_text": [{ "type": "text", "text": { "content": "Project Overview & Strategy" } }]
    }
  },
  {
    "object": "block",
    "type": "callout",
    "callout": {
      "rich_text": [{ "type": "text", "text": { "content": "{{3.project_summary}}" } }],
      "icon": { "emoji": "💡" }
    }
  },
  {
    "object": "block",
    "type": "heading_3",
    "heading_3": {
      "rich_text": [{ "type": "text", "text": { "content": "Initial Onboarding Tasks" } }]
    }
  }
]
```

Use an **Iterator** on `{{3.recommended_checklist}}` paired with the Notion module to create dynamic `to_do` blocks inside the newly generated Client Page.

### 3. Dispatch Team Alerts (Slack)
Connect the **Slack -> Create a Message** module targeting `#client-onboarding`.

```text
🚨 *New Client Onboarding Initialized* 🚨

*Client:* {{1.client_name}} ({{1.service_tier}})
*Contact:* {{1.contact_person}} <{{1.contact_email}}>
*Risk Assessment:* {{3.risk_assessment}}

*AI Summary:*
> {{3.project_summary}}

*Tech Stack Detected:* {{join(3.detected_tech_stack; ", ")}}
🔗 *Notion Client Page:* {{4.url}}
```

---

## JSON Blueprint Configuration

Below is a reference JSON blueprint that mirrors this scenario structure. You can import this definition structure directly into your Make.com scenario builder.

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
        "response_format": { "type": "json_object" }
      }
    },
    {
      "id": 3,
      "module": "json:ParseJSON",
      "version": 1
    },
    {
      "id": 4,
      "module": "notion:createADatabaseItem",
      "version": 1
    },
    {
      "id": 5,
      "module": "slack:createAMessage",
      "version": 1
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

Executing automated pipelines in production requires robust guardrails against network failures, rate limits, and schema variations.

```
       [ Core Execution ]
              |
      (API Call Fails?)
       /             \
    [Yes]            [No]
      |               |
[Rate Limit (429)]    [Continue Flow]
      |
[Break Directive: ]
[Exponential Backoff]
```

### 1. Managing Rate Limits
* **Notion API**: Standard limits allow ~3 requests per second. When appending multiple child blocks in a loop using an Iterator, place a **Tools -> Sleep** module set to `300ms` inside the loop to avoid `HTTP 429 Too Many Requests`.
* **OpenAI API**: Monitor Tier limits. Ensure your Make.com organization has sufficient token limits configured for `gpt-4o`.

### 2. Error Handling Directives
Right-click on key modules (Notion & OpenAI) to attach error handlers:

* **Break Directive**: Use on HTTP/Notion API network failures. Configure `3 attempts` with an interval of `1 minute` (Exponential Backoff).
* **Resume/Fallback Route**: If OpenAI returns malformed JSON, direct the workflow to a secondary branch that creates the Notion page using raw submission data, tagging the page with `[Manual Review Needed]`.

### 3. PII & Data Privacy Compliance
* Sanitise sensitive PII (e.g., direct phone numbers, credit card references) via standard regex replacement before sending data to third-party LLM endpoints.
* Ensure data processing agreements (DPAs) with OpenAI and Notion match your agency's regional regulatory requirements (e.g., GDPR, CCPA).