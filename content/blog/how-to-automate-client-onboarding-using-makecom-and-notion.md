---
title: "How to automate client onboarding using Make.com and Notion"
excerpt: "A complete step-by-step technical guide to automating workflows with AI and modern APIs."
publishedAt: "2026-12-17"
category: "Agency Automation"
author: "Md. Selim Reza"
tags: ["Automation", "Make.com", "AI Workflows"]
workflowTool: "Make.com"
featured: false
---

Manual client onboarding is one of the biggest friction points for growing agencies and B2B service teams. Hand-keying client data into a CRM, creating workspace pages, drafting personalized welcome emails, and setting up task boards consumes billable hours and introduces human error.

By combining **Make.com**, **OpenAI**, and **Notion**, you can construct a zero-touch onboarding pipeline. When a client submits an intake form, the system automatically analyzes the project scope using an LLM, provisions structured records in Notion, populates custom task sub-items, and alerts your team on Slack—all within seconds.

---

## Architecture Overview

The following diagram represents the core data flow of this automated pipeline:

```
[ Form Intake (Webhook) ]
          │
          ▼
[ Make.com Custom Webhook Listener ]
          │
          ▼
[ Data Validation & Sanitization ]
          │
          ▼
[ OpenAI Module (Structured JSON Output) ]
          │
          ├───────────────────────────────┐
          ▼                               ▼
[ Notion CRM: Create Client ]   [ Task Iterator Module ]
          │                               │
          ▼                               ▼
[ Slack Internal Alert ]       [ Notion: Create Child Tasks ]
          │
          ▼
[ Dispatch Client Welcome Email ]
```

### Components Breakdown
1. **Input Trigger**: Custom HTTP Webhook listening for POST requests from form builders (Typeform, Tally, or custom web apps).
2. **Validation & Enrichment Layer**: Data parsing and schema enforcement inside Make.com, followed by an OpenAI API request generating structured project tasks and a drafted welcome email.
3. **Storage & CRM Layer**: Notion API integration via standard Make.com modules to create a parent page in the **Clients Database** and linked child items in the **Tasks Database**.
4. **Dispatch Layer**: Multi-channel notification via Slack for internal strategy visibility and Gmail/Resend for immediate client communication.

---

## Step 1: Setting Up the Trigger & Payload

To capture client intake data, start with a **Custom Webhook** trigger module in Make.com. Avoid using native form polling modules to minimize scenario execution latency and maintain lower operations consumption.

### 1. Configure the Webhook Listener
1. Open your Make.com scenario builder and add the **Webhooks -> Custom Webhook** module.
2. Click **Add**, name your webhook `Client Intake Receiver`, and copy the generated endpoint URL.
3. Route your intake form (e.g., Tally or Typeform) to send a POST payload to this endpoint upon submission.

### 2. Payload Schema
Ensure your incoming form transmits a clean JSON payload. Below is the production schema standard used for this integration:

```json
{
  "client_name": "Sarah Connor",
  "company_name": "Cyberdyne Systems",
  "contact_email": "s.connor@cyberdyne.io",
  "service_tier": "Enterprise Retainer",
  "project_scope": "Full stack brand redesign, API integration, and performance optimization.",
  "target_launch_date": "2027-03-31",
  "budget": 25000
}
```

### 3. Data Validation Router
Immediately following the Webhook module, insert a **Router** with a filter to validate mandatory fields.

* **Filter Rule Name**: `Valid Intake Payload`
* **Condition**: 
  * `contact_email` **Text operator: Contains** `@`
  * `client_name` **Basic operator: Exists**
  * `company_name` **Basic operator: Exists**

If validation fails, route the bundle to a fallback module that logs the malformed entry to an error stream or alerts an operator via Slack.

---

## Step 2: Processing Data with AI

Raw intake forms rarely map neatly into actionable onboarding items. We use OpenAI’s structured response capabilities to extract intent, generate onboarding sub-tasks, and draft a hyper-personalized welcome email.

### 1. Configuring the OpenAI Module
Add the **OpenAI (ChatGPT) -> Create a Completion** module. Use the `gpt-4o` model for fast, high-reasoning output capabilities. Set the **Response Format** to `json_object` to guarantee valid JSON formatting.

### 2. System and User Prompt Design

**System Prompt:**
```text
You are an operations executive for a premier digital agency. 
Your task is to analyze client intake payloads and generate structured onboarding assets.
You MUST output valid JSON conforming strictly to the requested schema. No conversational preamble.
```

**User Prompt Payload Configuration:**
```text
Analyze the following client intake data:
- Client Name: {{1.client_name}}
- Company: {{1.company_name}}
- Scope: {{1.project_scope}}
- Tier: {{1.service_tier}}
- Launch Target: {{1.target_launch_date}}

Provide a response in the following JSON schema:
{
  "executive_summary": "string (2-3 sentences summarising goals)",
  "risk_assessment": "string (potential risks or missing requirements)",
  "tailored_welcome_email": "string (professional Markdown-formatted email text)",
  "onboarding_tasks": [
    {
      "task_name": "string",
      "priority": "High" | "Medium" | "Low",
      "days_from_onboarding": number
    }
  ]
}
```

### 3. Parsing the AI Output
Follow the OpenAI module with a **JSON -> Parse JSON** module. Map the output string `choices[].message.content` into the Parse JSON module to transform the raw text into fully queryable Make.com objects and arrays.

---

## Step 3: Dispatch & CRM Sync

With structured data ready, write the details to Notion and execute team alerts.

### 1. Notion Database Setup
Set up two linked databases in Notion:
* **Clients Database**: Properties include `Name` (Title), `Company` (Text), `Status` (Select: "Onboarding", "Active"), `Executive Summary` (Text), `Email` (Email), `Budget` (Number).
* **Tasks Database**: Properties include `Task Name` (Title), `Priority` (Select), `Due Date` (Date), `Client Relation` (Relation to Clients Database).

### 2. Creating the Parent Client Page
Add the **Notion -> Create a Database Item** module.

* **Database ID**: Select your *Clients Database*.
* **Field Mapping**:
  * `Name` ➔ `{{1.client_name}} ({{1.company_name}})`
  * `Company` ➔ `{{1.company_name}}`
  * `Email` ➔ `{{1.contact_email}}`
  * `Status` ➔ `Onboarding`
  * `Executive Summary` ➔ `{{3.executive_summary}}`
  * `Budget` ➔ `{{1.budget}}`

Save the output ID of this newly created Notion page (referred to as `Database Item ID`).

### 3. Creating Dynamic Tasks via Iterator
To create individual task items from the AI-generated array:

1. Add an **Iterator** module.
2. Map the array field: `{{3.onboarding_tasks}}`.
3. Follow the Iterator with a **Notion -> Create a Database Item** module configured for your *Tasks Database*:
   * `Task Name` ➔ `{{4.value.task_name}}`
   * `Priority` ➔ `{{4.value.priority}}`
   * `Client Relation` ➔ `[{{5.Database Item ID}}]`
   * `Due Date` ➔ `{{addDays(now; 4.value.days_from_onboarding)}}`

```
[Parse JSON] ──> [Notion: Create Client Page] ──> [Iterator] ──> [Notion: Create Task Item]
```

### 4. Dispatching Communications
After the task creation loop completes, route the workflow to final notifications:

1. **Slack Integration**: Send a message to `#agency-alerts` using rich blocks containing the `client_name`, `risk_assessment`, and a link to the new Notion Client Page.
2. **Email Integration**: Send the `tailored_welcome_email` body directly to `{{1.contact_email}}` via the **Gmail** or **Resend** module.

---

## JSON Blueprint Configuration

Below is a partial structural JSON representation of the complete scenario layout. You can use this schema as a structural reference when constructing custom API templates inside Make.com.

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
      "module": "json:ParseJSON",
      "version": 1,
      "parameters": {
        "type": "json"
      }
    },
    {
      "id": 4,
      "module": "notion:createADatabaseItem",
      "version": 1,
      "parameters": {
        "databaseId": "notion_clients_db_id"
      }
    },
    {
      "id": 5,
      "module": "builtin:Iterator",
      "version": 1,
      "parameters": {
        "array": "{{3.onboarding_tasks}}"
      }
    },
    {
      "id": 6,
      "module": "notion:createADatabaseItem",
      "version": 1,
      "parameters": {
        "databaseId": "notion_tasks_db_id"
      }
    }
  ],
  "connections": [
    { "from": 1, "to": 2 },
    { "from": 2, "to": 3 },
    { "from": 3, "to": 4 },
    { "from": 4, "to": 5 },
    { "from": 5, "to": 6 }
  ]
}
```

---

## Error Handling & Production Guidelines

Building reliable automated pipelines requires preparing for third-party API rate limits, transient network errors, and data mismatches.

### 1. Rate Limit & Backoff Strategies
* **OpenAI Rate Limits (429)**: OpenAI enforces strict request-per-minute (RPM) limits. Enable **Auto-commit** and set the scenario execution strategy to **Sequential processing** under Scenario Settings to avoid concurrent request spikes.
* **Notion API Throttling**: The Notion API limits requests to an average of 3 requests per second. When iterating over task arrays, use Make.com's **Sleep** module inside the iteration loop set to `350ms` to stay safely below rate boundaries.

### 2. Fault Tolerance Logic
Attach **Error Handler Directives** to external API endpoints:

```
[Notion Module] ──(On Error)──> [Break Directive (3 Retries, 5 Min Interval)]
```

* **Break Directive**: Attach a `Break` directive to both the OpenAI and Notion modules. Configure it to retry execution `3` times at `5-minute` intervals if downstream endpoints return `502 Bad Gateway` or `503 Service Unavailable`.
* **Data Rollback Strategy**: If task creation fails midway, log the error payload to a backup Data Store module within Make.com to prevent orphan client records in Notion.

### 3. Data Sanitization & Security
* **PII Redaction**: Avoid routing sensitive payment credentials through LLM prompts. Strip sensitive keys prior to firing the OpenAI request block.
* **Webhook Authentication**: Append a secret security token parameter to your incoming webhook endpoint URL (`https://hook.make.com/xxxx?token=YOUR_SECURE_HASH`) and enforce authorization filtering before executing any AI actions.