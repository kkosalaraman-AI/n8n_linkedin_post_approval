# LinkedIn Post Approval — Multi-Agent AI Workflow

**Social Eagle | GenAI Architect Course | Week 4, Day 2**

An n8n workflow that generates, reviews and improves LinkedIn posts using two AI agents, requests human approval through Gmail, and stores only approved posts in Google Sheets.

## Objective

Learn how multiple AI agents collaborate sequentially and how human-in-the-loop (HITL) approval can control an AI-powered workflow before it performs a write operation.

## Workflow Architecture

```mermaid
flowchart TD
    A[Capture Post Topic] --> B[Writer Agent]
    B --> C[Reviewer Agent]
    C --> D[Request Human Approval - Gmail]
    D --> E{Check Approval}
    E -->|Approved| F[Save Approved Post - Google Sheets]
    E -->|Rejected| G[End - No row saved]
    M1[OpenAI Chat Model] -.-> B
    M2[OpenAI Chat Model] -.-> C
```

## Technology Stack

| Component | Purpose |
|---|---|
| n8n (self-hosted on Hostinger) | Workflow orchestration |
| n8n Form Trigger | Captures the LinkedIn post topic |
| OpenAI GPT-4.1-mini | Content generation and review |
| Gmail | Human approval request and response |
| IF node | Approval-based decision routing |
| Google Sheets | Stores approved posts only |

## Workflow Components

1. **Capture Post Topic:** Collects a required text input named `Topic` using an n8n form.
2. **Writer Agent:** Generates a 120–150-word LinkedIn post with an engaging hook, one call to action and up to three hashtags.
3. **Reviewer Agent:** Improves the draft's opening, clarity, readability, actionable insights and practical examples. Illustrative examples are labeled hypothetical.
4. **Request Human Approval:** Emails the reviewed post to the user through Gmail and waits for an approval or rejection. The maximum wait time is one day.
5. **Check Approval:** Checks whether the approval response contains the Boolean value `true`.
6. **Save Approved Post:** Appends the approved content to Google Sheets. The rejection branch ends without saving a row.

## Prerequisites

- A running n8n instance.
- An OpenAI API credential.
- Gmail and Google Sheets credentials configured in n8n.
- A Google spreadsheet named **LinkedIn Post Approval**, with these headers in the first row:

| Date | Topic | Final Post | Status |
|---|---|---|---|

## Setup and Execution

1. Clone or download this repository.
2. Open n8n and import `linkedin_post_approval.json`. If the exported workflow uses a different filename, import that JSON instead.
3. Assign your own OpenAI credentials to both connected chat models.
4. Assign your Gmail credential and configure your own recipient email address.
5. Select your Google Sheets credential, spreadsheet and destination sheet.
6. Check that only the IF node's true branch connects to the Google Sheets node.
7. Execute the workflow in test mode.
8. Enter a sample topic, such as **AI Agents in Product Management**, in the form.
9. Review the generated LinkedIn post received in Gmail and select Approve or Reject.
10. Verify that Google Sheets receives a new row only when the post is approved.

## Approval Logic

```javascript
{{ $json.data.approved }}
```

The IF node checks whether this value is Boolean `true`. An explicit rejection must not reach the Google Sheets node. An expired or missing response must not be treated as approval.

## Google Sheets Mapping

| Column | Source |
|---|---|
| Date | Approval response date, formatted in Asia/Kolkata timezone |
| Topic | Original form submission |
| Final Post | Reviewer Agent output |
| Status | Approved |

Example manual mapping expressions (node names must match the imported workflow):

**Date**

```javascript
{{ DateTime.fromISO($json.data.respondedAt).setZone('Asia/Kolkata').toISODate() }}
```

**Topic**

```javascript
{{ $('Capture Post Topic').item.json.Topic }}
```

**Final Post**

```javascript
{{ $('Reviewer Agent').item.json.output }}
```

**Status:** `Approved` (fixed value)

## Test Scenarios

| Scenario | Sample Topic | Expected Result |
|---|---|---|
| Approve | AI Agents in Product Management | Approved post appended to Google Sheets |
| Reject | Benefits of Hybrid RAG | No new row added |
| No response | Importance of AI Guardrails | Workflow waits up to one day; no post should be saved without approval |

The approved-post path was demonstrated successfully during implementation. Use these scenarios to verify the imported workflow end to end.

## Key Learnings

- Sequential multi-agent collaboration with specialized responsibilities.
- Dynamic prompting and passing data between n8n nodes.
- Prompt refinement to create meaningful improvements instead of simple paraphrasing.
- Human-in-the-loop approval and conditional workflow execution.
- Retrieving data from earlier nodes using n8n expressions.
- Connecting AI workflows with Gmail and Google Sheets.

## Security and Scope

- Store API keys and OAuth credentials in the n8n credential store.
- Before publishing the exported JSON, inspect it for sensitive data, pinned execution results, private email addresses and spreadsheet identifiers. Remove any secrets or personal data and replace configuration values with placeholders where appropriate.
- Keep the form restricted to authorized users if publishing it for ongoing use.
- This project saves approved content; it does **not** automatically publish posts on LinkedIn.
- AI-generated content must be reviewed for factual accuracy before approval.

## Author

Kosalaraman K  
GenAI Architect Course — Social Eagle.AI
