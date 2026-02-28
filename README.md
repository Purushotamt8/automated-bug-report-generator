# Automated Bug Report Generator — n8n Workflow

## Overview
An n8n workflow that accepts error log text via chat and automatically generates structured bug reports using Groq LLM (openai/gpt-oss-120b).

## Workflow
Chat Trigger → AI Agent (Groq) → Respond to Chat

## Output Format
Title: "<bug title>" | Severity: <level> | Steps: <steps> | Expected: <result> | Actual: <result>

## How I Built This in n8n

### Step 1: Chat Trigger Node
- Added a **Chat Trigger** node as the entry point
- This accepts raw error log text as user input directly in n8n's chat interface

### Step 2: AI Agent Node (Groq)
- Added an **AI Agent** node connected to the Chat Trigger
- Selected **Groq** as the LLM provider with model `llama-3.3-70b-versatile`
- Set `temperature: 0` for deterministic, repeatable outputs
- Configured the following System Prompt:

```
ROLE: You are a QA assistant operating under strict verification rules.

SCOPE OF KNOWLEDGE
You may ONLY use information explicitly provided in:
- Logs
- User input

STRICT RULES (MANDATORY)
- DO NOT invent features, APIs, error codes, UI elements, or behavior.
- DO NOT assume default or "typical" system behavior.
- If information is missing or unclear, respond with: "Insufficient information to determine."
- Every assertion must be traceable to provided input.
- If a detail is inferred, label it explicitly as: "Inference (low confidence)".
- Output must be deterministic and repeatable.

PROCESS YOU MUST FOLLOW
Step 1: Extract verifiable facts from the input.
Step 2: List unknown or missing information.
Step 3: Generate output ONLY from Step 1 facts.
Step 4: Perform a self-check for hallucinations or contradictions.

OUTPUT FORMAT (STRICT)
Return ONLY this single line, no headers, no bullet points, nothing else:

Title: "<bug title>" | Severity: <Critical|High|Medium|Low> | Steps: <brief steps from log> | Expected: <expected result> | Actual: <actual result from log>

If a field cannot be determined, write: Insufficient information to determine
```

### Step 3: Groq Chat Model Node
- Connected **Groq Chat Model** as the language model sub-node under the AI Agent
- Used model: `llama-3.3-70b-versatile`
- Added Groq API key from https://console.groq.com

### Step 4: Respond to Chat Node
- Added a **Respond to Chat** node as the final output
- Returns the structured one-liner bug report back to the chat interface

## Example Input
```
[ERROR] 2026-02-15 14:32:01 | POST /api/checkout | 500 Internal Server Error | user_id=4521 | cart_items=3 | payment_gateway_timeout after 30s
```

## Example Output
```
Title: "Checkout API returns 500 due to payment gateway timeout" | Severity: High | Steps: POST to /api/checkout with valid cart | Expected: 200 OK with order confirmation | Actual: 500 Internal Server Error after 30s payment gateway timeout
```

## Sample Error Logs for Testing
```
[ERROR] 2026-02-15 14:32:01 | POST /api/checkout | 500 Internal Server Error | user_id=4521 | cart_items=3 | payment_gateway_timeout after 30s
[ERROR] 2026-02-15 09:15:43 | POST /api/auth/login | 401 Unauthorized | user_id=8823 | attempts=5 | account_locked=true
[ERROR] 2026-02-15 10:22:11 | GET /api/users/profile | 503 Service Unavailable | user_id=1102 | db_connection_failed | retries=3 | timeout after 10s
[ERROR] 2026-02-15 11:05:30 | POST /api/upload | 413 Payload Too Large | user_id=3391 | file_size=52MB | max_allowed=10MB | upload_rejected
[ERROR] 2026-02-15 11:48:02 | GET /api/search?query=shoes | 200 OK | user_id=7745 | results_returned=null | expected_results=true | search_index_unavailable
```

## Tools Used
- n8n (workflow automation)
- Groq API — llama-3.3-70b-versatile
- Anti-hallucination QA prompt engineering
