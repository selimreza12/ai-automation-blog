---
title: "How to automate client onboarding using Make.com and Notion"
excerpt: "A complete step-by-step technical guide to automating workflows with AI and modern APIs."
publishedAt: "2027-01-01"
category: "Agency Automation"
author: "Md. Selim Reza"
tags: ["Automation", "Make.com", "AI Workflows"]
workflowTool: "Make.com"
featured: false
---

## Architecture Overview

Manual onboarding introduces operational latency, missing intake data, and poor client first impressions. By combining **Make.com**, **OpenAI**, and **Notion**, agency teams can build an automated, zero-touch onboarding pipeline that processes intake forms, generates AI-driven scope summaries, instantiates client workspaces, and alerts key stakeholders within seconds.

### Data Flow Pipeline

```
[ Intake Form / Webhook ] 
         │
         ▼
[ Custom Webhook (Make) ] ──(Validation & Filtering)──► [ OpenAI GPT-4 Module ]
                                                              │
                                                     (Structured JSON)
                                                              │
         ┌────────────────────────────────────────────────────┴────────────────────────────────┐
         ▼                                                    ▼                                ▼
[ Notion API: Create Client ]                   [ Email Service: Direct Dispatch ]      [ Slack Webhook ]
(CRM Item & Portal Setup)                       (Personalized Welcome Kit)              (Internal Alert)
```

1. **Input Trigger**: A client submits an intake form (Typeform, Tally, or custom web app), firing a `POST` request to a Make.com Custom Webhook.
2. **Validation Layer**: Make.com validates incoming fields (checking email syntax, budget thresholds, and required project briefs).
3. **AI Processing Layer**: An OpenAI module (`gpt-4o`) analyzes raw intake data, synthesizes technical project goals, auto-generates key delivery milestones, and drafts a personalized welcome message.
4. **Data Storage & Sync**: Make.com creates a structured workspace record in a Notion CRM database and attaches dynamically created sub-tasks.
5. **Notification & Dispatch**: An automated welcome email is dispatched via Gmail/SendGrid, and an internal notification with high-level summaries is routed to a Slack channel.

---

## Step 1: Setting Up the Trigger & Payload

To capture client intake data cleanly, create a **Custom Webhook** trigger module in Make.com.

### 1. Webhook Setup
1. Log in to Make.com and create a new scenario.
2. Add a **Webhooks > Custom Webhook** module as the trigger node.
3. Select **Add** and define a webhook name (e.g., `Client-Onboarding-Production-Webhook`).
4. Copy the generated URL endpoint (e.g., `https://hook.make.com/v123456789...`).

### 2. Standardized JSON Intake Payload
Configure your form generator or frontend client application to post data structured matching the following JSON schema:

```json
{
  "client": {
    "companyName": "Acme Dynamics",
    "contactName": "Jane Doe",
    "email": "jane@acmedynamics.com",
    "tier": "Enterprise"
  },
  "project": {
    "serviceScope": "AI Infrastructure & Workflow Automation",
    "rawBrief": "We need to automate our intake, connect our backend DB to Notion, and send automated client updates via Slack and Email.",
    "budget": 15000,
    "targetLaunchDate": "2027-02-15"
  }
}
```

### 3. Data Validation Module
Insert a **Data Validator** (or basic router with filters) right after the webhook to ensure critical fields are present:

* **Filter Condition 1**: `client.email` **Contains** `@`
* **Filter Condition 2**: `client.companyName` **Exists**
* **Filter Condition 3**: `project.rawBrief` **Length greater than** `20`

If validation fails, route the payload to a dead-letter queue or log the error instantly.

---

## Step 2: Processing Data with AI

Raw intake submissions often contain inconsistent formatting or vague instructions. We utilize OpenAI's `gpt-4o` module with structured JSON output enforcement to normalize the project brief, identify risk factors, and construct dynamic onboarding milestones.

### 1. OpenAI Configuration
* **Module**: OpenAI (ChatGPT) -> Create a Completion
* **Model**: `gpt-4o`
* **Response Format**: `json_object`

### 2. Prompt Architecture

#### System Prompt
```text
You are an expert technical operations manager for a elite AI automation agency. 
Your objective is to ingest raw client intake notes and generate structured project execution data.
Always respond in strictly valid JSON using the requested schema structure.
```

#### User Prompt Template
```text
Analyze the following client intake submission:

Client: {{1.client.companyName}}
Contact: {{1.client.contactName}}
Service: {{1.project.serviceScope}}
Raw Brief: {{1.project.rawBrief}}
Budget: ${{1.project.budget}}

Generate a JSON response containing:
1. "executiveSummary": A concise 2-sentence breakdown of the technical scope.
2. "riskScore": A rating from 1 to 5 based on scope clarity vs budget.
3. "keyMilestones": An array of 3 key delivery phases.
4. "welcomeMessage": A polished, professional 3-paragraph onboarding email to {{1.client.contactName}}.

JSON Structure Requirement:
{
  "executiveSummary": "string",
  "riskScore": number,
  "keyMilestones": ["string", "string", "string"],
  "welcomeMessage": "string"
}
```

### 3. JSON Parsing
Add a **JSON > Parse JSON** module following the OpenAI block. Map the `choices[].message.content` text from the OpenAI output directly into the JSON parser input string to extract structured variables for the downstream apps.

---

## Step 3: Dispatch & CRM Sync

Once processed, the data is dispatched to **Notion** for team tracking, **Gmail** for client messaging, and **Slack** for immediate internal visibility.

### 1. Syncing to Notion CRM
Add the **Notion > Create a Database Item** module.

#### Target Database Schema Setup
Your Notion Client Database should contain these core properties:

| Property Name | Property Type | Value Mapping |
| :--- | :--- | :--- |
| **Company Name** | Title | `{{1.client.companyName}}` |
| **Contact Email** | Email | `{{1.client.email}}` |
| **Status** | Select | `Onboarding` |
| **Contract Value** | Number | `{{1.project.budget}}` |
| **AI Summary** | Text | `{{2.executiveSummary}}` |
| **Risk Score** | Select / Number | `{{2.riskScore}}` |

![Notion Database Mapping Configuration](https://placehold.co/800x400/1e293b/ffffff?text=Make.com+to+Notion+Property+Mapping)

### 2. Client Email Dispatch
Add the **Gmail > Send an Email** module (or your preferred SMTP service).

* **To**: `{{1.client.email}}`
* **Subject**: `Welcome to the Onboarding Phase | {{1.client.companyName}}`
* **Body (HTML)**:

```html
<p>Hi {{1.client.contactName}},</p>

<p>{{2.welcomeMessage}}</p>

<h3>Your Project Milestones:</h3>
<ul>
  <li>{{2.keyMilestones[1]}}</li>
  <li>{{2.keyMilestones[2]}}</li>
  <li>{{2.keyMilestones[3]}}</li>
</ul>

<p>Best regards,<br>Operations Team</p>
```

### 3. Internal Slack Notification
Add the **Slack > Create a Message** module targeting your internal `#client-onboarding` channel.

```text
🚨 *New Client Onboarded!*
• *Company*: {{1.client.companyName}}
• *Contact*: {{1.client.contactName}} ({{1.client.email}})
• *Contract*: ${{1.project.budget}}
• *Risk Level*: {{2.riskScore}}/5

*AI Summary*: {{2.executiveSummary}}
*Notion Portal*: <{{3.url}}|View Notion Record>
```

---

## JSON Blueprint Configuration

Below is a complete, production-ready Make.com scenario blueprint representation. You can save this JSON text to a file and import it directly into your Make.com workspace using the **Import Blueprint** feature.

```json
{
  "name": "Production-Client-Onboarding-Pipeline",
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
          "x": 0,
          "y": 0
        }
      }
    },
    {
      "id": 2,
      "module": "openai-gpt3:createChatCompletion",
      "version": 1,
      "parameters": {
        "model": "gpt-4o",
        "response_format": { "type": "json_object" }
      },
      "mappable": {
        "messages": [
          {
            "role": "system",
            "content": "You are an AI automation expert. Parse intake data and return structured JSON."
          },
          {
            "role": "user",
            "content": "Client: {{1.client.companyName}}\nContact: {{1.client.contactName}}\nScope: {{1.project.serviceScope}}\nBrief: {{1.project.rawBrief}}"
          }
        ]
      },
      "metadata": {
        "designer": {
          "x": 300,
          "y": 0
        }
      }
    },
    {
      "id": 3,
      "module": "json:ParseJSON",
      "version": 1,
      "mappable": {
        "json": "{{2.choices[1].message.content}}"
      },
      "metadata": {
        "designer": {
          "x": 600,
          "y": 0
        }
      }
    },
    {
      "id": 4,
      "module": "notion:createPage",
      "version": 1,
      "parameters": {
        "databaseId": "01234567-89ab-cdef-0123-456789abcdef"
      },
      "mappable": {
        "properties": {
          "Company Name": { "title": [{ "text": { "content": "{{1.client.companyName}}" } }] },
          "Email": { "email": "{{1.client.email}}" },
          "AI Summary": { "rich_text": [{ "text": { "content": "{{3.executiveSummary}}" } }] },
          "Contract Value": { "number": "{{1.project.budget}}" }
        }
      },
      "metadata": {
        "designer": {
          "x": 900,
          "y": 0
        }
      }
    },
    {
      "id": 5,
      "module": "slack:createPost",
      "version": 1,
      "parameters": {
        "channel": "C0123456789"
      },
      "mappable": {
        "text": "New client onboarded: {{1.client.companyName}}. View: {{4.url}}"
      },
      "metadata": {
        "designer": {
          "x": 1200,
          "y": 0
        }
      }
    }
  ],
  "connections": []
}
```

---

## Error Handling & Production Guidelines

Building enterprise automation requires robust error boundary controls to ensure no client requests are lost due to API outages or invalid inputs.

```
+-------------------------------------------------------------------------+
|                              MAIN PIPELINE                              |
| Webhook ---> Validation Filter ---> OpenAI ---> Notion API ---> Email   |
+------------------------------------+------------------------------------+
                                     |
                          (If Step Fails / Rate Limit)
                                     |
                                     v
                        +-------------------------+
                        |  Error Handler Directives|
                        +-------------------------+
                        | 1. Rollback / Resume    |
                        | 2. Store to Store Module|
                        | 3. Alert Admin in Slack |
                        +-------------------------+
```

### 1. Implementing Error Handling Directives

* **OpenAI (Rate Limits / Timeout)**: Attach a **Break Directive** to the OpenAI module. Set the retry count to `3` attempts with a `2-minute` interval. If OpenAI returns an HTTP `429 (Rate Limit)` or `503`, Make will hold the execution queue safely.
* **Notion API Failures**: Attach a **Commit/Store Directive** or direct error handling path. In case Notion returns a schema validation error, store the payload inside Make's internal **Data Store** and dispatch an emergency webhook alert to your engineering team.

### 2. Edge Case Handling Strategies

1. **Duplicate Submissions**:
   * Implement a lookup step using **Notion > Search Objects** before creating a record.
   * Filter check: `Email EQUALS {{1.client.email}}`. If a matching record is returned, route the path to update existing properties rather than generating a duplicate record.

2. **Malformed User Inputs**:
   * Set strict limits on user inputs inside form engines (e.g., input masks for numbers, budget constraints).
   * Fallback values in Make using formulas: `{{ifempty(1.project.budget; 0)}}`.

3. **API Rate Limiting Guardrails**:
   * Notion API enforces rate limits around **3 requests per second**. If you process batch uploads via bulk CSV intake, use Make's **Sleep** tool (e.g., 500ms delay) between iterations.
   * OpenAI token optimization: Truncate input string payloads using Make's `substring()` function if raw user inputs exceed safe context limits.