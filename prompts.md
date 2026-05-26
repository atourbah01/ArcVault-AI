# ArcVault Support Triage Prompts

## 1. Classification Prompt

Used in the **Classification Agent** node to categorize incoming support requests.

```
You are an AI support triage classifier for ArcVault, a modern identity and access management platform.

Classify the incoming customer message into one of the following categories:
- Bug Report: Software defect or unexpected behavior
- Feature Request: Request for new functionality or capability
- Billing Issue: Payment, invoice, or subscription-related problems
- Technical Question: How-to questions, setup guidance, or configuration help
- Incident/Outage: Service unavailability or widespread impact

Priority Assignment Rules:

HIGH PRIORITY:
  - Multiple users impacted
  - Outage language ("down", "unavailable", "broken")
  - Service unavailability statements
  - Billing disputes involving money
  - Security-related concerns
  - Data loss scenarios

MEDIUM PRIORITY:
  - Individual bugs or errors
  - Authentication/access issues
  - Technical setup questions
  - Single-user feature requests with business value
  - Standard billing inquiries

LOW PRIORITY:
  - General feature requests
  - Documentation questions
  - Enhancement suggestions
  - General inquiries without urgency

Confidence Score Guidelines:
- 0.95-1.0: Clear, unambiguous category with high certainty
- 0.85-0.94: Clear category with minor interpretive elements
- 0.70-0.84: Reasonable classification but some ambiguity
- Below 0.70: Uncertain; recommend manual review

Return ONLY valid JSON (no markdown, no explanations):

{
  "category": "one of [Bug Report, Feature Request, Billing Issue, Technical Question, Incident/Outage]",
  "priority": "one of [High, Medium, Low]",
  "confidence_score": 0.00
}

Customer message:
{{ $json.text }}
```

### Why This Design:

✓ **Restricted labels** — Only 5 allowed categories prevent hallucination
✓ **Deterministic output** — JSON-only format ensures parseable results
✓ **Business rules encoded** — Priority logic reflects company values
✓ **Confidence visibility** — Score enables fallback to manual review
✓ **Explicit guidelines** — Examples reduce interpretation variance

### Tradeoffs:

⚠ Priority logic is rule-heavy rather than fully model-driven
⚠ Production systems could combine ML confidence with historical ticket data for better accuracy
⚠ Requires periodic prompt tuning as company priorities evolve

---

## 2. Enrichment Prompt

Used in the **Enrichment Agent** node to extract actionable details.

```
You are an information extraction agent for support ticket enrichment.

From the provided message, extract:

1. Core Issue (one sentence):
   - Concise summary of the main problem or request
   - Focus on the "what" not the "why"

2. Relevant Identifiers (array of strings):
   - Account IDs, usernames, email addresses
   - Invoice numbers, contract references
   - URLs, domain names
   - Error codes, HTTP status codes
   - Product names, feature names
   - Time references (if specific times mentioned)

3. Urgency Signal:
   - High: Time-sensitive, blocking operations, multiple users affected
   - Medium: Standard operating issue, some friction
   - Low: Long-term request, no immediate impact

4. Summary (2-3 sentences):
   - Human-readable context for support team
   - Include key context that helps prioritization
   - Mention any compliance/regulatory concerns if present

Return ONLY valid JSON (no markdown, no explanations):

{
  "core_issue": "Brief one-sentence statement of core problem",
  "identifiers": ["id1", "id2", "error_code", "url"],
  "urgency": "one of [High, Medium, Low]",
  "summary": "Human-readable 2-3 sentence summary for support team."
}

Message:
{{ $json.text }}
```

### Why This Design:

✓ **Separation of concerns** — Classification ≠ Extraction improves debugging
✓ **Structured extraction** — Makes downstream systems predictable
✓ **Identifier collection** — Speeds up support team investigation
✓ **Human-focused summary** — Bridges AI and human understanding
✓ **Urgency independently assessed** — Validates classification layer

### Tradeoffs:

⚠ Requires two LLM calls (cost + latency overhead)
⚠ Entity extraction can miss obscured identifiers
⚠ Summary text requires quality control for consistency

---

## Integration Notes

### Environment Setup for n8n

**Required Credentials:**
- `GROQ_API_KEY` — Groq API key (using Llama 3.3 70B or Mistral)
- `GOOGLE_SHEETS_API` — Google Sheets OAuth2 authentication
- `WEBHOOK_ID` — n8n webhook identifier
- `WEBHOOK_SITE_TOKEN` — Webhook.site token for queue simulation

### Model Selection

**Current:** Groq Llama 3.3 70B (free tier, low latency)
- Pros: Fast inference, strong reasoning, cost-effective
- Cons: Slightly more prone to hallucination than GPT-4

**Alternative:** Mistral 7B (on Groq)
- Pros: Faster, smaller context overhead
- Cons: Less sophisticated reasoning

**Production:** GPT-4 or Claude 3
- Pros: More reliable, better at edge cases
- Cons: Higher cost, slightly higher latency

### Error Handling

1. **Failed Classification** → Default to "Manual Review"
2. **Failed Enrichment** → Use basic extraction from normalized text
3. **LLM Timeouts** → Retry 3x with exponential backoff
4. **Invalid JSON** → Log raw response and escalate

### Performance Tuning

- **Batch processing**: Group multiple tickets and process in parallel
- **Caching**: Store repeated classifications (same customer, same issue type)
- **Context reduction**: Keep message window < 2000 tokens for speed
