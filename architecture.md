# ArcVault Support Triage Workflow — Architecture & Design

## System Overview

```
Incoming Request (Email/Form/Portal)
        ↓
Webhook Trigger (n8n)
        ↓
Normalize Input Node
        ↓
LLM Classification Agent
(Category/Priority/Confidence)
        ↓
LLM Enrichment Agent
(Entities + Urgency + Summary)
        ↓
Merge Results (Combine outputs)
        ↓
Escalation Check (High priority flag)
        ↓
    ┌────────┬────────┬────────┐
    ↓        ↓        ↓        ↓
Engineering Billing Product IT/Security
    ↓         ↓        ↓          ↓
Google Sheets Log → Webhook.site Queue → Output JSON
```

---

## Node Specifications

### 1. Webhook Trigger
- **Type:** Webhook (Incoming)
- **Endpoint:** `POST /arcvault-intake`
- **Input Schema:**
  ```json
  {
    "source": "Email|WebForm|SupportPortal",
    "message": "Customer support request text"
  }
  ```
- **Output:** Raw webhook payload
- **Satisfies:**
  - ✓ Automatic workflow start
  - ✓ Supports email/web form/support portal inputs
  - ✓ Timestamped entry point

### 2. Normalize Input (Code Node)
- **Type:** Code Node (JavaScript)
- **Purpose:** Channel normalization
- **Input:** Raw webhook payload with variable source formats
- **Output:**
  ```json
  {
    "id": "REQ-{timestamp}",
    "timestamp": "ISO8601",
    "source": "Email|WebForm|SupportPortal",
    "text": "Normalized message text"
  }
  ```
- **Logic:**
  - Generate unique request ID using timestamp
  - Preserve source channel for audit
  - Standardize field names
  - Remove duplicates

### 3. Classification Agent (LLM Node)
- **Type:** OpenAI/Groq API call
- **Model:** Llama 3.3 70B (Groq) or Mistral
- **Prompt:** See [prompts.md](prompts.md) — Classification Prompt
- **Output:**
  ```json
  {
    "category": "Bug Report|Feature Request|Billing Issue|Technical Question|Incident/Outage",
    "priority": "High|Medium|Low",
    "confidence_score": 0.0
  }
  ```
- **Purpose:**
  - Enforce 5 allowed categories (no hallucination)
  - Apply business logic for priority
  - Provide confidence metric for fallback

### 4. Enrichment Agent (LLM Node)
- **Type:** OpenAI/Groq API call
- **Model:** Llama 3.3 70B (Groq)
- **Prompt:** See [prompts.md](prompts.md) — Enrichment Prompt
- **Output:**
  ```json
  {
    "core_issue": "Single-sentence problem statement",
    "identifiers": ["account_id", "error_code", "url"],
    "urgency": "High|Medium|Low",
    "summary": "Human-readable 2-3 sentence context"
  }
  ```
- **Purpose:**
  - Extract structured data
  - Identify actionable details
  - Generate human-ready summary

### 5. Merge Results (Code Node)
- **Type:** Code Node (JavaScript)
- **Purpose:** Combine classification + enrichment
- **Logic:**
  ```javascript
  return [{
    json: {
      ...classificationResult,
      extracted_entities: enrichmentResult
    }
  }]
  ```
- **Output:** Unified ticket object

### 6. Escalation Check (Code Node)
- **Type:** Code Node (JavaScript)
- **Purpose:** Determine if ticket requires immediate attention
- **Logic:**
  ```javascript
  escalation_flag = 
    (priority == "High") ||
    (urgency == "High") ||
    (confidence < 0.70)
  ```
- **Conditions:**
  - High priority → Always escalate
  - High urgency → Always escalate
  - Low confidence (< 0.70) → Flag for manual review
  - Multiple conditions → True if ANY met

### 7. Routing Logic (Multiple Switch Nodes)
Routes tickets to team queues based on category:

| Category | Destination | Queue |
|----------|-------------|-------|
| Bug Report | Engineering | Engineering Queue |
| Incident/Outage | Engineering | Engineering Queue |
| Billing Issue | Billing | Billing Queue |
| Feature Request | Product | Product Queue |
| Technical Question | IT/Security | IT/Security Queue |
| Low Confidence (<0.70) | Manual Review | Manual Review Queue |

### 8. Google Sheets Logger
- **Type:** Google Sheets Integration
- **Sheet:** "ArcVault Triage"
- **Columns:**
  - `id` — Request ID
  - `category` — Classification result
  - `priority` — Priority level
  - `confidence_score` — LLM confidence (0-1)
  - `routing_destination` — Team assignment
  - `escalation_flag` — Boolean escalation indicator
  - `summary` — Enriched summary text
- **Purpose:** Audit trail + manual review visibility

### 9. Webhook.site Queue
- **Type:** HTTP Webhook (Outgoing)
- **Endpoint:** `https://webhook.site/{unique_token}`
- **Method:** POST
- **Payload:** Complete ticket object (JSON)
- **Purpose:** Simulate downstream queue system
- **Use Case:** Integration testing + live event monitoring

### 10. Final Output Format (Code Node)
- **Type:** Code Node (JavaScript)
- **Purpose:** Ensure consistent output schema
- **Output:** Submission-ready JSON with all required fields
- **Validation:**
  - All required fields present
  - Correct data types
  - Fallback values for missing data

---

## Data Flow & Transformations

```
STEP 1: Webhook Input
└─ Raw: { source, message }

STEP 2: Normalize
└─ Normalized: { id, timestamp, source, text }

STEP 3: Classify
└─ Classification: { category, priority, confidence_score }

STEP 4: Enrich
└─ Enrichment: { core_issue, identifiers, urgency, summary }

STEP 5: Merge
└─ Combined: { ...classification, extracted_entities: { ...enrichment } }

STEP 6: Escalate
└─ Escalated: { ..., escalation_flag: boolean }

STEP 7: Log & Queue
└─ Logged to Google Sheets
└─ Sent to Webhook.site

STEP 8: Output
└─ Final JSON: { id, category, priority, confidence, entities, routing, escalation, summary }
```

---

## Business Rules

### Priority Assignment

**HIGH:**
- Multiple users impacted
- Service unavailability ("down", "broken")
- Billing disputes with money involved
- Security incidents
- Data loss scenarios

**MEDIUM:**
- Individual bugs
- Authentication issues
- Technical setup questions
- Single-user feature requests with value

**LOW:**
- General feature requests
- Documentation questions
- Enhancement suggestions

### Escalation Triggers

Tickets are escalated (escalation_flag = true) if ANY of:
1. `priority` = "High"
2. `urgency` = "High"
3. `confidence_score` < 0.70

Escalated tickets are flagged in Google Sheets for human review.

### Confidence Score Thresholds

| Score | Action |
|-------|--------|
| 0.95-1.0 | Auto-route (high confidence) |
| 0.85-0.94 | Route + log |
| 0.70-0.84 | Route + monitor |
| < 0.70 | **Escalate to Manual Review** |

---

## Performance Characteristics

### Latency
- Webhook Trigger → Normalize: ~50ms
- Classification LLM: ~1.5s (Groq API)
- Enrichment LLM: ~1.5s (Groq API)
- Merge + Escalation: ~100ms
- Google Sheets write: ~800ms
- Webhook.site POST: ~300ms
- **Total: ~4-5 seconds per ticket**

### Throughput
- Single execution: ~5 tickets/minute
- Parallelized (n8n queue): ~20-50 tickets/minute
- With larger LLM batch: 100+ tickets/minute

### Cost (Monthly Estimate)
- **Groq API:** Free tier (100 req/min limit)
- **Google Sheets:** Free (1000 writes/day limit)
- **n8n Cloud:** $25-50/month (for higher execution limits)
- **Total:** ~$25-50/month at scale

---

## Error Handling & Fallbacks

### Failed Classification
- **Action:** Default category = "Manual Review"
- **Confidence:** 0.0
- **Escalation:** true
- **Logging:** Raw input + error message

### Failed Enrichment
- **Action:** Use basic regex extraction on text
- **core_issue:** First 100 characters of message
- **identifiers:** Empty array (manual extraction)
- **summary:** Fallback generic message

### LLM Timeout
- **Retry Strategy:** 3 attempts with exponential backoff (5s, 10s, 20s)
- **Fallback:** Manual review queue
- **Logging:** Timeout error + timestamp

### Invalid JSON Response
- **Action:** Log raw response, escalate to manual review
- **Alert:** Send Slack notification to triage team
- **Fix:** Update prompt if systematic issue

---

## Security & Compliance

### Data Handling
- ✓ Webhooks over HTTPS only
- ✓ No sensitive data logging (PII masked in sheets)
- ✓ Audit trail in Google Sheets
- ✓ Request ID for tracking
- ✓ Timestamp for SLA tracking

### Authentication
- ✓ API key management via environment variables
- ✓ OAuth2 for Google Sheets
- ✓ Webhook ID validation (n8n native)

### Compliance Considerations
- **GDPR:** PII should be masked before logging
- **SOC 2:** Audit trail maintained via Google Sheets
- **SLA Tracking:** Timestamp enables SLA enforcement

---

## Phase 2 Enhancements

### Short Term (1-2 weeks)
- [ ] Add duplicate ticket detection (vector embeddings)
- [ ] Implement customer sentiment analysis
- [ ] Track SLA compliance metrics
- [ ] Build dashboard for team KPIs

### Medium Term (1 month)
- [ ] Retrieve Augmented Generation (RAG) for knowledge base
- [ ] Historical ticket similarity scoring
- [ ] Auto-assignment based on workload balancing
- [ ] Slack/Teams notifications for escalations

### Long Term (2-3 months)
- [ ] Human feedback loop (ticket quality rating)
- [ ] Fine-tuned classification model (company-specific)
- [ ] Predictive resolution time estimation
- [ ] Proactive outage detection from ticket patterns

---

## Testing Checklist

- [ ] Webhook accepts POST requests
- [ ] Normalize node generates unique IDs
- [ ] Classification returns valid JSON
- [ ] Enrichment extracts identifiers correctly
- [ ] Routing directs to correct queue based on category
- [ ] Escalation flags high-priority items
- [ ] Google Sheets logging works end-to-end
- [ ] Webhook.site receives complete JSON payload
- [ ] Error cases trigger fallbacks appropriately
- [ ] All 5 sample tickets process correctly

---

## Submission Checklist

- [x] `workflow.json` — Complete n8n configuration
- [x] `outputs.json` — 5 sample ticket outputs
- [x] `prompts.md` — Detailed prompt engineering
- [x] `architecture.md` — This file (design overview)
- [x] `README.md` — Setup and usage instructions
