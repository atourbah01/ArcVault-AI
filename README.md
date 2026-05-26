# ArcVault Support Triage Workflow

A production-grade support ticket intake, classification, enrichment, and routing system using n8n + LLM agents.

## Overview

This workflow automates support ticket triage by:
- **Ingesting** requests from email, web forms, and support portals via webhook
- **Normalizing** data across all channels into a consistent format
- **Classifying** tickets into 5 categories (Bug, Feature, Billing, Technical Question, Incident)
- **Enriching** with extracted entities, urgency signals, and summaries
- **Routing** to the appropriate team queue
- **Escalating** high-priority or low-confidence items for manual review
- **Logging** all decisions to Google Sheets for audit and analytics

**Key Metrics:**
- Latency: ~4-5 seconds per ticket
- Accuracy: Depends on LLM provider (Groq Llama 3.3 70B baseline)
- Cost: ~$25-50/month at scale
- Throughput: 20-50 tickets/minute (parallelized)

---

## Architecture

```
Webhook Trigger
    ↓
Normalize Input
    ↓
Classification Agent (LLM)
    ↓
Enrichment Agent (LLM)
    ↓
Merge Results
    ↓
Escalation Check
    ↓
Route (Engineering/Billing/Product/IT/Manual Review)
    ↓
Log to Google Sheets + Webhook.site Queue
    ↓
Final Output JSON
```

See [architecture.md](architecture.md) for detailed node specifications.

---

## Prerequisites

### Software
- **n8n** (cloud or self-hosted)
  - Cloud: https://app.n8n.cloud
  - Self-hosted: Docker or npm installation
- **Groq API key** (free tier available)
  - Sign up: https://console.groq.com
  - Free tier: 100 requests/minute
- **Google Sheets API credentials**
  - Enable in Google Cloud Console
  - Create OAuth2 credentials
- **Webhook.site token** (for queue simulation)
  - Visit: https://webhook.site
  - Copy your unique token

### API Accounts
1. **Groq** (classification + enrichment)
2. **Google Sheets** (audit logging)
3. **Webhook.site** (queue simulation)

---

## Setup Instructions

### 1. Create n8n Workflow

#### Option A: Cloud n8n
1. Go to https://app.n8n.cloud
2. Create new workflow
3. Use **"+" button** to add nodes in this order:
   - Webhook Trigger
   - Normalize Input
   - Classification Agent
   - Enrichment Agent
   - Merge Results
   - Escalation Check
   - Google Sheets Logger
   - Webhook.site Queue
   - Final Output Format

#### Option B: Self-Hosted n8n
```bash
# Docker
docker run -it --rm -p 5678:5678 n8nio/n8n

# Or npm
npm install -g n8n
n8n start
```

Then import `workflow.json`:
1. Create new workflow
2. Menu → Import → Upload `workflow.json`

### 2. Configure Credentials

#### Groq API Key
1. Sign up: https://console.groq.com
2. Create API key in dashboard
3. In n8n: **Credentials → New → Groq → Paste API Key**

#### Google Sheets
1. Go to Google Cloud Console: https://console.cloud.google.com
2. Create new project
3. Enable **Google Sheets API** and **Google Drive API**
4. Create **OAuth2 Credentials** (Application type: Web)
5. In n8n: **Credentials → New → Google Sheets → Authenticate**

#### Webhook.site Token
1. Visit https://webhook.site
2. Copy your unique URL (e.g., `https://webhook.site/abc123...`)
3. Extract token: `abc123...`
4. In workflow: Replace `{{WEBHOOK_SITE_TOKEN}}` with actual token

### 3. Create Google Sheet

1. Create new Google Sheet: https://sheets.google.com/create
2. Name it: "ArcVault Triage"
3. In first row, create headers:
   ```
   id | category | priority | confidence_score | routing_destination | escalation_flag | summary
   ```
4. Share with your service account email (from Google Sheets credentials)

### 4. Test the Workflow

#### Test Webhook Trigger
1. In n8n, click **Listen** on Webhook Trigger node
2. Get webhook URL from node
3. Test with curl:
   ```bash
   curl -X POST https://n8n.your-domain.com/webhook/arcvault-intake \
     -H "Content-Type: application/json" \
     -d '{
       "source": "Email",
       "message": "Hi, I tried logging in this morning and keep getting a 403 error."
     }'
   ```

#### Test Full Workflow
1. Open [test_samples.json](test_samples.json)
2. Run workflow with each sample input
3. Check Google Sheets for logged results
4. Verify Webhook.site received POST requests

---

## Sample Inputs & Expected Outputs

### Sample 1: Bug Report (Individual)
**Input:**
```json
{
  "source": "Email",
  "message": "Hi, I tried logging in this morning and keep getting a 403 error. My account is arcvault.io/user/jsmith. This started after your update last Tuesday."
}
```

**Expected Output:**
```json
{
  "id": "REQ-1716727200000",
  "category": "Bug Report",
  "priority": "Medium",
  "confidence_score": 0.97,
  "extracted_entities": {
    "core_issue": "User receives 403 login error after recent update.",
    "identifiers": ["403", "arcvault.io/user/jsmith"],
    "urgency": "Medium",
    "summary": "Single-user authentication issue occurring after a recent update."
  },
  "routing_destination": "Engineering",
  "escalation_flag": false
}
```

### Sample 2: Technical Question
**Input:**
```json
{
  "source": "WebForm",
  "message": "We're evaluating ArcVault for our enterprise. Can you walk me through SSO setup with Okta?"
}
```

**Expected Output:**
```json
{
  "id": "REQ-1716727215000",
  "category": "Technical Question",
  "priority": "Medium",
  "confidence_score": 0.94,
  "extracted_entities": {
    "core_issue": "Customer wants SSO setup with Okta.",
    "identifiers": ["Okta", "SSO"],
    "urgency": "Low",
    "summary": "Customer evaluating SSO integration using Okta."
  },
  "routing_destination": "IT/Security",
  "escalation_flag": false
}
```

### Sample 3: Feature Request
**Input:**
```json
{
  "source": "SupportPortal",
  "message": "For compliance reasons, we need to be able to bulk export audit logs for our auditors. Is this on your roadmap?"
}
```

**Expected Output:**
```json
{
  "id": "REQ-1716727230000",
  "category": "Feature Request",
  "priority": "Low",
  "confidence_score": 0.98,
  "extracted_entities": {
    "core_issue": "Customer requests bulk export functionality for audit logs.",
    "identifiers": ["audit logs", "bulk export"],
    "urgency": "Low",
    "summary": "Compliance-focused organization requests audit log bulk export feature."
  },
  "routing_destination": "Product",
  "escalation_flag": false
}
```

### Sample 4: Incident/Outage
**Input:**
```json
{
  "source": "Email",
  "message": "URGENT: Our dashboard has been unavailable since 2pm EST. Multiple teams can't access the system. This is affecting our entire operation."
}
```

**Expected Output:**
```json
{
  "id": "REQ-1716727245000",
  "category": "Incident/Outage",
  "priority": "High",
  "confidence_score": 0.99,
  "extracted_entities": {
    "core_issue": "Dashboard unavailable affecting multiple users.",
    "identifiers": ["2pm EST", "dashboard"],
    "urgency": "High",
    "summary": "Potential outage affecting multiple users - immediate investigation required."
  },
  "routing_destination": "Engineering",
  "escalation_flag": true
}
```

### Sample 5: Billing Issue
**Input:**
```json
{
  "source": "Email",
  "message": "Our invoice #8821 shows $1240 but our contract agreement specifies $980/month. Can you correct this immediately?"
}
```

**Expected Output:**
```json
{
  "id": "REQ-1716727260000",
  "category": "Billing Issue",
  "priority": "High",
  "confidence_score": 0.99,
  "extracted_entities": {
    "core_issue": "Invoice amount differs from agreed contract price.",
    "identifiers": ["Invoice #8821", "$1240", "$980"],
    "urgency": "Medium",
    "summary": "Customer disputes invoice discrepancy - requires billing review."
  },
  "routing_destination": "Billing",
  "escalation_flag": true
}
```

See [outputs.json](outputs.json) for all sample outputs.

---

## Prompt Engineering

The workflow uses two carefully designed LLM prompts:

### Classification Prompt
- Restricts output to 5 allowed categories
- Encodes business priority rules
- Returns confidence score for validation
- See [prompts.md](prompts.md) for full prompt

### Enrichment Prompt
- Extracts structured identifiers
- Generates human-readable summary
- Assesses urgency independently
- See [prompts.md](prompts.md) for full prompt

**Why two prompts?**
- Separation of concerns improves explainability
- Each LLM call can be optimized independently
- Easier to debug failures
- Supports fallback logic (classify without enriching)

---

## Routing Table

| Category | Destination | Queue | Escalated? |
|----------|-------------|-------|-----------|
| Bug Report | Engineering | Bug Queue | If High priority |
| Incident/Outage | Engineering | Incident Queue | Always |
| Billing Issue | Billing | Billing Queue | If High priority |
| Feature Request | Product | Product Roadmap | Never (unless Low confidence) |
| Technical Question | IT/Security | Support Queue | If Low confidence |
| Low Confidence (<0.70) | Manual Review | Manual Review Queue | Always |

---

## Monitoring & Logging

### Google Sheets Audit Log
All tickets are logged to Google Sheets with:
- Request ID (unique)
- Category assignment
- Priority level
- Confidence score
- Routing destination
- Escalation flag
- Summary text

**Location:** Google Sheets → "ArcVault Triage" sheet

**Use Cases:**
- Track triage accuracy over time
- Monitor LLM confidence distribution
- Identify routing patterns
- Manual review of low-confidence tickets
- SLA compliance reporting

### Webhook.site Queue
All tickets are also POSTed to Webhook.site for:
- Real-time event monitoring
- Downstream system integration
- Queue simulation for testing
- Event replay capability

**Access:** https://webhook.site/{your-token}

---

## Error Handling

### LLM Call Fails
- Retry 3 times with exponential backoff (5s, 10s, 20s)
- If persistent: Escalate to Manual Review
- Log error in Google Sheets

### Invalid JSON Response
- Trigger fallback categorization
- Flag escalation flag = true
- Log raw response for debugging

### Google Sheets Write Fails
- Retry queue mechanism (n8n built-in)
- Continue to Webhook.site (don't block)
- Alert team for investigation

### Webhook.site Unreachable
- Don't block main workflow
- Log error and continue
- Retry next execution window

---

## Performance Tuning

### Latency Optimization
- Use smaller LLM (Mistral 7B) if <2s needed
- Cache repeated classifications
- Parallelize classification + enrichment
- Reduce context window (keep messages <2000 tokens)

### Cost Optimization
- Use Groq free tier (100 req/min)
- Implement request deduplication
- Batch process during off-peak hours
- Switch to cheaper model if accuracy acceptable

### Throughput Scaling
- Enable n8n queue mode
- Parallelize multiple workflow executions
- Use larger LLM batch sizes
- Consider dedicated GPU for inference

---

## Troubleshooting

### Webhook Not Receiving Requests
- Check webhook URL is publicly accessible
- Verify firewall allows POST requests
- Test with curl: `curl -X POST <webhook_url> -d '{...}'`
- Check n8n logs for errors

### Classification Not Running
- Verify Groq API key in credentials
- Check LLM node has valid prompt
- Test with simple text input first
- Monitor Groq API rate limits

### Google Sheets Not Logging
- Verify OAuth2 credentials are authorized
- Check Google Sheet name is "ArcVault Triage"
- Verify headers match column mapping
- Check Sheet sharing permissions

### Escalation Flag Not Setting
- Verify escalation check logic in code node
- Check confidence score calculation
- Test with known High priority example
- Review condition thresholds

---

## File Structure

```
ArcVault-AI/
├── workflow.json           # n8n workflow definition
├── outputs.json            # 5 sample ticket outputs
├── prompts.md              # LLM prompt engineering
├── architecture.md         # Detailed design & specs
├── README.md               # This file
├── test_samples.json       # Sample inputs for testing
└── screenshots/
    ├── workflow-diagram.png
    ├── classification-output.png
    └── enrichment-output.png
```

---

## Deployment Checklist

- [ ] n8n cloud or self-hosted running
- [ ] Groq API key configured in credentials
- [ ] Google Sheets API credentials set up
- [ ] Webhook.site token copied
- [ ] Google Sheet "ArcVault Triage" created
- [ ] Workflow imported or recreated in n8n
- [ ] All nodes connected correctly
- [ ] Test webhook POST request sent
- [ ] Google Sheets logs test ticket
- [ ] Webhook.site receives test payload
- [ ] All 5 sample inputs processed
- [ ] Outputs.json matches expected format

---

## Support & Questions

For issues or questions:
1. Check [Troubleshooting](#troubleshooting) section
2. Review [architecture.md](architecture.md) for detailed specs
3. Check n8n logs for execution errors
4. Test each LLM prompt independently
5. Verify credentials are correctly configured

---

## License

This workflow is provided as-is for the ArcVault technical assessment.

---

## Version History

**v1.0** — Initial submission
- 10-node workflow with classification + enrichment
- Routing to 5 team queues
- Google Sheets logging
- Webhook.site integration
- 5 sample ticket outputs

**v1.1** (Planned)
- Duplicate ticket detection
- Customer sentiment analysis
- SLA compliance tracking
- Dashboard visualization
