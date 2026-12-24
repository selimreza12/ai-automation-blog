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

Manual client onboarding is prone to human error, slow response times, and inconsistent client experiences. By pairing **Make.com** as our orchestration engine, **OpenAI (GPT-4o)** as our intelligent data processor, and **Notion** as our central CRM, we can build an end-to-end automated onboarding pipeline.

Here is the high-level system architecture for this workflow:

```text
  [ Form Submission / Intake ]
               │
               ▼
   ┌──────────────────────┐
   │  1. Custom Webhook   │ (Make.com Trigger)
   └──────────┬───────────┘
              │
              ▼
   ┌──────────────────────┐
   │ 2. Data Validation   │ (Schema Checking & Data Cleaning)
   └──────────┬───────────┘
              │
              ▼
   ┌──────────────────────┐
   │ 3. AI Enrichment     │ (OpenAI GPT-4o JSON Response)
   └──────────┬───────────┘
              │
              ▼
   ┌──────────────────────┐
   │  4. Notion Sync      │ (Create Client Record & Task Cards)
   └──────────┬───────────┘
              │
              ▼
   ┌──────────────────────┐
   │ 5. Notifications     │ (Slack Team Alerts & Email Dispatch)
   └──────────────────────┘
```

### Flow Component Breakdown
1. **Input Trigger**: A custom webhook receiving incoming client intake payload (from Tally, Typeform, or a custom frontend app).
2. **Validation Steps**: A Make.com basic module filter verifying payload integrity, valid email formats, and required business inputs.
3. **Data Storage & Processing**: OpenAI processes raw intake responses into structured action items, risk scores, and tailored onboarding checklists. Notion stores client metadata, records, and AI-generated dynamic tasks.
4. **Automated Notifications**: Internal Slack alerts via Block Kit for project managers and personalized email confirmation dispatched to the client.

---

## Step 1: Setting Up the Trigger & Payload

To capture client intake data securely, set up a **Custom Webhook** module in Make.com.

### 1. Webhook Setup
1. In your Make scenario, add the **Webhooks** app and select **Custom Webhook**.
2. Click **Add**, name your webhook `Client Intake Webhook - Production`, and copy the generated URL.
3. Configure your frontend intake form (e.g., Tally or Typeform) to send a `POST` JSON request to this endpoint upon submission.

### 2. Payload Schema Design
Ensure your intake form sends clean JSON formatted matching the target structure:

```json
{
  "client_name": "Sarah Connor",
  "company_name": "Cyberdyne Systems",
  "client_email": "sarah@cyberdyne.io",
  "tier": "Enterprise",
  "budget": 25000,
  "project_goals": "Automate internal HR workflows and sync legacy CRM with modern database infrastructure.",
  "tech_stack": ["HubSpot", "PostgreSQL", "Slack"],
  "target_kickoff_date": "2026-01-15"
}
```

### 3. Data Validation & Pre-processing
Right after the Webhook module, add a **Filter** route to guarantee data sanity before consuming downstream API credits.

- **Filter Condition 1**: `client_email` **Contains** `@`
- **Filter Condition 2**: `company_name` **Exists**
- **Filter Condition 3**: `budget` **Is greater than or equal to** `1000`

If the payload fails validation, Make halts execution or routes to an error logging pipeline without calling the AI module.

---

## Step 2: Processing Data with AI

Once payload validity is confirmed, pass the intake parameters to **OpenAI (GPT-4o)** to generate contextual project insights, evaluate potential project risks, and tailor an onboarding task list.

### 1. Configure the OpenAI Module
Add the **OpenAI (ChatGPT)** module with the action **Create a Completion (Prompt / Chat)**. Select model `gpt-4o`.

Set **Response Format** to `json_object` to enforce strict schema adherence.

### 2. Prompt Engineering Strategy

#### **System Prompt**
```text
You are an executive Operations AI Architect for a modern agency. 
Your task is to analyze client intake payloads and output a structured JSON object containing:
1. An executive summary of the project.
2. A technical complexity assessment score (1-10).
3. A list of 3-5 specific initial onboarding tasks formatted as JSON strings.
4. Identified risk factors based on tech stack or project goals.

Return ONLY a valid JSON object matching this schema:
{
  "executive_summary": "string",
  "complexity_score": number,
  "risk_factors": ["string"],
  "tasks": [
    {
      "task_name": "string",
      "priority": "High" | "Medium" | "Low",
      "department": "Engineering" | "Operations" | "Design"
    }
  ]
}
```

#### **User Prompt**
```text
Analyze the following client intake submission:

Client: {{1.client_name}}
Company: {{1.company_name}}
Tier: {{1.tier}}
Budget: ${{1.budget}}
Project Goals: {{1.project_goals}}
Current Tech Stack: {{1.tech_stack}}
Target Kickoff: {{1.target_kickoff_date}}
```

### 3. Parsing the Structured Output
Place a **Parse JSON** module directly after the OpenAI module, targeting `1.choices[].message.content`. This unlocks variables such as `tasks[]`, `executive_summary`, and `complexity_score` for seamless mapping into Notion.

---

## Step 3: Dispatch & CRM Sync

Now we synchronize our structured data into **Notion** and notify the operations team.

### 1. Notion CRM Database Setup
Ensure your Notion workspace contains a **Clients** database with the following property configurations:

| Property Name | Property Type | Value Source |
| :--- | :--- | :--- |
| **Company Name** | Title | `{{1.company_name}}` |
| **Primary Contact** | Text | `{{1.client_name}}` |
| **Email** | Email | `{{1.client_email}}` |
| **Status** | Status | `Onboarding` |
| **Contract Value** | Number | `{{1.budget}}` |
| **AI Summary** | Text | `{{3.executive_summary}}` |
| **Complexity Score** | Number | `{{3.complexity_score}}` |

### 2. Syncing Client Entry & Auto-creating Tasks
1. Add a **Notion -> Create a Database Item** module mapping your verified Webhook and OpenAI variables to the table properties shown above.
2. Store the returned **Notion Page ID**.
3. Add a **Make Iterator** module to loop over the array `3.tasks[]` returned by the AI module.
4. Connect another **Notion -> Create a Database Item** module (targeting an inline *Onboarding Tasks* database), linking each new task back to the Parent Client Page via a **Relation** field using the Notion Page ID.

```text
[Parse JSON] ──► [Create Client in Notion] ──► [Iterator (tasks[])] ──► [Create Notion Task]
```

### 3. Dispatching Notifications

#### **A. Internal Notification (Slack)**
Add a **Slack -> Create a Message** module targeting your internal `#client-onboarding` channel using standard Block Kit markdown:

```text
🚨 *New Client Onboarded!*
• *Company:* {{1.company_name}} ({{1.tier}} Tier)
• *Contact:* {{1.client_name}} <mailto:{{1.client_email}}|Email>
• *Complexity Score:* {{3.complexity_score}}/10
• *Executive Summary:* {{3.executive_summary}}

🔗 <https://notion.so/{{2.page_id}}|View Client Record in Notion>
```

#### **B. Client Email Dispatch (Gmail / Resend)**
Send an automated notification to `{{1.client_email}}`:

- **Subject**: Welcome to the Agency, {{1.client_name}}! Next Steps for {{1.company_name}}
- **Body**: Include kickoff meeting links (e.g., Calendly), a list of preliminary requirements, and confirmation of target date `{{1.target_kickoff_date}}`.

---

## JSON Blueprint Configuration

Below is a lightweight representation of the scenario blueprint. You can adapt this structural setup directly within Make.com or import your scenario structure via JSON.

```json
{
  "name": "Production Client Onboarding Workflow",
  "modules": [
    {
      "id": 1,
      "module": "gateway:CustomWebhook",
      "version": 1,
      "parameters": {
        "hook": "client_intake_prod"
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
      "version": 1,
      "parameters": {
        "json": "{{2.choices[0].message.content}}"
      }
    },
    {
      "id": 4,
      "module": "notion:createDatabaseItem",
      "version": 1,
      "parameters": {
        "database_id": "env_notion_crm_id"
      }
    },
    {
      "id": 5,
      "module": "slack:createMessage",
      "version": 1,
      "parameters": {
        "channel": "C0123456789"
      }
    }
  ],
  "routes": []
}
```

---

## Error Handling & Production Guidelines

Deploying automated workflows in production requires handling network failures, rate limits, and unexpected field payloads.

```text
               ┌────────────────────────┐
               │    Make Module Step    │
               └───────────┬────────────┘
                           │ (Error Encountered)
                           ▼
              ┌──────────────────────────┐
              │ Dynamic Rate Limit / API │
              └────────────┬─────────────┘
                           │
             ┌─────────────┴─────────────┐
             ▼                           ▼
    [Break Directive]          [Fallback Directive]
  (Retry 3x backoff)        (Log to Make Data Store)
```

### 1. Rate Limiting & API Safeguards
- **Notion API Limits**: Notion limits rate requests to 3 requests per second. Use Make's **Sleep** module inside iterative task loops if processing more than 10 dynamic tasks per client intake.
- **OpenAI Token Constraints**: Set max tokens (`max_tokens: 1200`) in your API payload to prevent runaway requests and unhandled API timeout errors.

### 2. Error Directives Configuration
Attach dedicated error handler directives to high-risk modules (OpenAI & Notion):

- **Break Directive**: Attach to the OpenAI module. If OpenAI returns a `429 Too Many Requests` or `503 Service Unavailable`, configure **Break** to retry 3 times at 2-minute exponential backoff intervals.
- **Resume / Fallback Directive**: If a secondary service (like Slack) fails, catch the error with a **Data Store** module to record the failed payload without interrupting the Notion entry process.

### 3. Webhook Security Strategy
- **IP Restrictions**: Limit execution triggers strictly to known source IP addresses from your host application.
- **Token Signature**: Add a secret query string variable (`?token=YOUR_SECURE_TOKEN`) to your Make webhook URL and enforce validation in Step 1 using a Scenario Filter.