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

## Architecture Overview
The goal is to move from a manual "email-to-spreadsheet" process to a frictionless, automated pipeline. Our architecture follows a four-stage lifecycle:

1.  **Input Trigger:** A Webhook or Typeform submission captures client data.
2.  **AI Enrichment:** OpenAI (GPT-4o) parses unstructured responses to extract key project requirements and sentiment.
3.  **Data Persistence:** Notion API creates a new project page with structured properties.
4.  **Communication:** Automated Slack/Email notifications are dispatched to the internal team and the client.

---

## Step 1: Setting Up the Trigger & Payload
Start by creating a **Webhook** in Make.com. This acts as your universal receiver.

1.  Create a new scenario in Make and add the **Webhooks > Custom Webhook** module.
2.  Copy the generated URL and paste it into your form builder (Typeform, Tally, or Google Forms).
3.  Send a test submission. Make will capture the JSON payload.
4.  **Pro Tip:** Use a "Data Store" or "Set Variable" module immediately after the trigger to normalize the incoming data (e.g., converting all emails to lowercase) to prevent duplicate entries later.

---

## Step 2: Processing Data with AI
Once the data is captured, we use AI to transform raw input into actionable project data.

1.  Add the **OpenAI > Create a Completion** module.
2.  **The System Prompt:** "You are an expert project manager. Extract the project scope, budget, and timeline from the following client input. Return the output in JSON format."
3.  Map the raw form response into the `User Message` field.
4.  **Parsing:** Use the **JSON > Parse JSON** module to turn the AI's response into usable variables for your Notion properties. This ensures your Notion database fields are populated with clean, structured data rather than messy text blocks.

---

## Step 3: Dispatch & CRM Sync
Now that we have structured data, we push it to your workspace.

1.  **Notion Module:** Use **Notion > Create a Database Item**. Map the AI-extracted fields (Project Name, Budget, Deadline) to the corresponding columns in your "Client Onboarding" database.
2.  **Slack/Email:** Add a **Slack > Create a Message** module to alert your team: *"New client onboarded: [Client Name] - Budget: [Budget]. Check Notion for details."*
3.  **Client Confirmation:** Use **Gmail/Outlook** to send a templated "Welcome" email, including a link to the newly created Notion page (using the ID returned by the Notion module).

---

## JSON Blueprint Configuration
You can import this structure into Make.com by copying the logic below into a new scenario.

```json
{
  "name": "Client Onboarding Workflow",
  "flow": [
    { "module": "webhook:customWebhook", "params": {} },
    { "module": "openai:createCompletion", "params": { "model": "gpt-4o", "prompt": "Extract project details..." } },
    { "module": "json:parse", "params": {} },
    { "module": "notion:createDatabaseItem", "params": { "databaseId": "YOUR_DB_ID" } },
    { "module": "slack:createMessage", "params": { "channel": "onboarding-alerts" } }
  ]
}
```

---

## Error Handling & Production Guidelines

To ensure your automation doesn't break when you scale, implement these production-grade safeguards:

*   **Retry Logic:** Always enable "Allow storing of incomplete executions" in Make settings. If the Notion API is down, Make will automatically retry the module based on your defined interval.
*   **Rate Limiting:** If you expect high volume, add a **Sleep** module (1-2 seconds) between the OpenAI and Notion modules to avoid hitting API rate limits.
*   **Validation:** Use a **Filter** after the AI module. If the AI fails to return a valid JSON, route the flow to an "Error Notification" Slack channel so you can manually intervene.
*   **Data Sanitization:** Always use the `trim()` function on incoming strings to prevent whitespace issues from causing errors in your database lookups.