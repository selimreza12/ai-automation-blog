---
title: "How to automate client onboarding using Make.com and Notio"
excerpt: "A complete step-by-step technical guide to automating workflows with AI and modern APIs."
publishedAt: "2026-12-27"
category: "Agency Automation"
author: "Md. Selim Reza"
tags: ["Automation", "Make.com", "AI Workflows"]
workflowTool: "Make.com"
featured: false
---

Manual client onboarding is one of the highest points of friction for scaling agencies. Delaying access, missing requirements, or failing to summarize kickoff details leads to churn before the project even begins.

This guide details how to build a production-grade, event-driven client onboarding pipeline using **Make.com**, **OpenAI**, and **Notion**. The system ingests intake submissions via webhooks, processes unstructured inputs using LLM JSON extraction, constructs dynamic workspace entries in Notion, and alerts key stakeholders via Slack and email.

---

## Architecture Overview

The system is architected as an asynchronous processing engine designed to handle raw form inputs, transform unstructured business context into actionable metadata, and synchronize downstream operations.

```
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│ Webhook / Form  │ ──> │  Validation &    │ ──> │  OpenAI GPT-4o  │
│ Submission      │     │  Payload Parser  │     │ (JSON Extractor)│
└─────────────────┘     └──────────────────┘     └─────────────────┘
                                                          │
                                                          ▼
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│ Client Welcome  │ <── │ Internal Alert   │ <── │ Notion Database │
│ Email Notification│    │ (Slack Channel)  │     │ Entry & Tasks   │
└─────────────────┘     └──────────────────┘     └─────────────────┘
```

### Flow Breakdown

1. **Input Trigger**: A custom HTTPS POST Webhook captures data from modern form builders (Typeform, Tally, or custom web forms).
2. **Data Processing & AI Analysis**: An OpenAI module (`gpt-4o`) receives the raw payload. It performs sentiment validation, extracts key scope deliverables, and generates a structured JSON executive brief.
3. **Data Storage & Sync**: A Notion module creates a record in the primary **Clients Database**, sets relation links, and populates dynamically generated task items in the **Projects Database**.
4. **Dispatch**: 
   * **Slack**: Sends a rich Block Kit notification to the `#client-onboarding` channel containing key metadata and direct Notion URLs.
   * **Email (SendGrid/Gmail)**: Transmits a personalized welcome packet and client portal access link.

---

## Step 1: Setting Up the Trigger & Payload

We start by setting up an explicit API payload contract via a Make.com **Custom Webhook** module. Avoid standard form app modules if you want strict control over request schemas and header security.

### 1. Configure Webhook Endpoint
1. Add a **Webhooks -> Custom Webhook** module in Make.com.
2. Set the Webhook Name: `Client Onboarding Intake - Prod`.
3. Copy the target URL (`https://hook.us1.make.com/your-unique-hash`).
4. Enable **IP Filtering** in production settings if sending from static source IPs.

### 2. Payload Schema Contract
Configure your form engine or backend to POST JSON directly to the webhook. Below is the JSON schema contract:

```json
{
  "client_name": "Acme Dynamics",
  "primary_contact": {
    "full_name": "Jane Doe",
    "email": "jane@acmedynamics.com",
    "role": "Head of Growth"
  },
  "project_details": {
    "tier": "Enterprise",
    "budget": 25000,
    "target_launch_date": "2027-02-15",
    "raw_requirements": "We need a complete rebrand, dynamic Notion dashboard integration, and a automated content pipeline. Our main objective is reducing time-to-market for campaign assets by 40%."
  },
  "submitted_at": "2026-12-27T08:30:00Z"
}
```

### 3. Basic Input Validation (Filter Step)
Insert a **Data Parser / Filter** between the Webhook and the AI module.

* **Filter Name**: `Validate Payload Integrity`
* **Condition**:
  * `primary_contact.email` **Contains** `@`
  * `client_name` **Exists**
  * `project_details.raw_requirements` **Length >** `20`

---

## Step 2: Processing Data with AI

Raw intake responses are often unstructured. We route `raw_requirements` to OpenAI using strict Structured Outputs (JSON Mode) to transform narrative strings into validated metadata fields.

### 1. OpenAI Module Setup
Add the **OpenAI (ChatGPT) -> Create a Completion** module.

* **Model**: `gpt-4o`
* **Response Format**: `JSON Object`
* **Temperature**: `0.2` (Low temperature ensures deterministic structural output)

### 2. System and User Prompt Design

#### System Prompt
```text
You are an expert agency operations architect. Your job is to take raw client intake notes and parse them into a strict JSON object. 

You must output standard JSON matching this exact structure:
{
  "executive_summary": "string (max 3 sentences)",
  "risk_factors": ["array of strings"],
  "recommended_milestones": [
    {
      "title": "string",
      "priority": "High" | "Medium" | "Low"
    }
  ],
  "technical_tags": ["array of strings"]
}
```

#### User Prompt
```text
Client Name: {{1.client_name}}
Service Tier: {{1.project_details.tier}}
Raw Scope Input: {{1.project_details.raw_requirements}}

Extract key information, structure project milestones, and highlight operational risks.
```

### 3. Parsing AI Response
Use Make’s native `parseJSON()` function to transform the raw text string returned by OpenAI into accessible object references for downstream modules:

```text
{{parseJSON(2.choices[].message.content)}}
```

---

## Step 3: Dispatch & CRM Sync

Once the dynamic scope metadata is formatted, we create the CRM record in Notion and trigger the communication sequence.

### 1. Notion API Integration
Add the **Notion -> Create a Database Item** module.

* **Database ID**: Select your central `Clients` Notion Database.
* **Property Mapping**:

| Notion Property | Data Type | Make.com Variable / Value |
| :--- | :--- | :--- |
| **Client Name** | Title | `{{1.client_name}}` |
| **Status** | Select | `Onboarding` |
| **Contact Email** | Email | `{{1.primary_contact.email}}` |
| **Contract Value** | Number | `{{1.project_details.budget}}` |
| **AI Executive Brief**| Rich Text | `{{3.executive_summary}}` |
| **Technical Tags** | Multi-select| `{{3.technical_tags}}` |
| **Target Launch** | Date | `{{1.project_details.target_launch_date}}` |

#### Adding Milestones via an Array Iterator
To insert individual milestone items under a relation database (e.g., `Tasks Database`):
1. Add an **Iterator** module connected to `{{3.recommended_milestones}}`.
2. Add a **Notion -> Create Database Item (Tasks Database)** module after the Iterator.
3. Map the Task Title to `{{value.title}}`, Priority to `{{value.priority}}`, and link the Relation property back to the **Notion Page ID** created in the previous step.

### 2. Internal Slack Notification
Add a **Slack -> Create a Message** module (using Slack Block Kit formatting for readabilty):

```json
{
  "blocks": [
    {
      "type": "header",
      "text": {
        "type": "plain_text",
        "text": "🚨 New Client Onboarded: {{1.client_name}}"
      }
    },
    {
      "type": "section",
      "fields": [
        {
          "type": "mrkdwn",
          "text": "*Contact:* {{1.primary_contact.full_name}} ({{1.primary_contact.email}})"
        },
        {
          "type": "mrkdwn",
          "text": "*Budget:* ${{1.project_details.budget}}"
        }
      ]
    },
    {
      "type": "section",
      "text": {
        "type": "mrkdwn",
        "text": "*Executive Summary:*\n{{3.executive_summary}}"
      }
    },
    {
      "type": "actions",
      "elements": [
        {
          "type": "button",
          "text": {
            "type": "plain_text",
            "text": "View Notion Workspace"
          },
          "url": "{{4.url}}"
        }
      ]
    }
  ]
}
```

### 3. External Client Email Dispatch
Add a **Gmail / SendGrid -> Send Email** module to deliver the personalized onboarding email:

* **To**: `{{1.primary_contact.email}}`
* **Subject**: `Welcome to the Agency | Next Steps for {{1.client_name}}`
* **Body (HTML)**:

```html
<p>Hi {{1.primary_contact.full_name}},</p>

<p>Thank you for submitting your kickoff information. We’ve configured your team workspace based on your project goals.</p>

<h3>Project Overview</h3>
<p><strong>Target Launch Date:</strong> {{1.project_details.target_launch_date}}</p>
<p><strong>Primary Contact:</strong> {{1.primary_contact.email}}</p>

<p>We are reviewing your submission and will post our detailed kick-off strategy shorty.</p>

<p>Best regards,<br>Operations Team</p>
```

---

## JSON Blueprint Configuration

Below is a blueprint configuration JSON. You can import this structure directly into Make.com via **Scenarios -> Import Blueprint**.

```json
{
  "name": "Production Automated Client Onboarding Workflow",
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
        "temperature": 0.2,
        "response_format": { "type": "json_object" }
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
      "version": 2,
      "parameters": {
        "database_id": "bf89d31a-67ef-4e2b-9801-123456789abc"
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
      "module": "slack:createPostMessage",
      "version": 1,
      "parameters": {
        "channelType": "public",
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
      "source": 1,
      "target": 2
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

Deploying automations to production requires defensive logic to manage API limits, server timeouts, and input anomalies.

```
       [Primary Execution Path]
                  │
                  ▼
         [OpenAI / Notion Step]
                  │
        (API Error / Rate Limit?)
       /                         \
    (Yes)                        (No)
     /                             \
    ▼                               ▼
[Error Handler]             [Continue Flow]
  ├─ Break Directive (3 Retries)
  └─ Fallback Email Alert
```

### 1. OpenAI Rate Limit (429) & Timeout Handling
OpenAI APIs periodically experience rate limits or cold-start timeouts (504).
* Attach an **Error Handler Route** (Right-click module -> **Add error handler**).
* Use the **Break** directive:
  * **Number of retries**: `3`
  * **Interval between retries**: `1` minute.
* If all retries fail, route execution to a secondary path that sends an internal admin email and stores the raw payload in a fallback Datastore.

### 2. Notion API Payload Validation
Notion strict-type properties will throw an unhandled `400 Bad Request` if you attempt to send an empty array or `null` string into a date or multi-select field.
* Wrap all optional payload parameters in ternary checks using Make's built-in logic:
  ```text
  {{ifempty(1.project_details.target_launch_date; formatDate(addDays(now; 30); "YYYY-MM-DD"))}}
  ```

### 3. Deduplication Strategy
To prevent double-processing if a client clicks "Submit" multiple times on the form:
1. Add a **Data store -> Search records** module at the start of the scenario.
2. Check if a record exists matching `primary_contact.email` created within the last 5 minutes (`submitted_at > addMinutes(now; -5)`).
3. Set a **Filter**: Proceed only if **Total Number of Bundles = 0**.

### 4. Logging & Monitoring
* Turn on **Store incomplete executions** in Scenario Settings. This guarantees that if an API service goes offline, you can manually resume operations from the exact point of failure without losing client data.