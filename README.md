# Customer Review Triage & Reply Drafter (n8n)

- **Course:** Agentic AI — Batch 105
- **Instructor:** Sir Zeeshan Ali (P2P Clouds, Lahore, Pakistan)

## Problem Statement

Small businesses receive reviews on Google, Facebook and WhatsApp, and unhappy customers often wait days for a reply while positive reviews pile up unanswered. This workflow receives each review through a webhook, tags its sentiment and issue type, decides whether a manager must step in, and drafts a personalised reply. Negative or risky reviews get a 4-hour SLA; everything else a 24-hour SLA.

## Routing Diagram

```
POST /webhook/review-triage
        |
        v
[Review Webhook]
        |
        v
[Classify Review & Draft Reply]   (Code node)
   - clamp rating to 1-5
   - sentiment: 1-2 negative | 3 neutral | 4-5 positive
   - issue_tags: billing | delay | staff | quality | general
   - needs_manager_escalation: rating <= 2 OR text has refund/scam/complaint
   - suggested_reply + triaged_at (ISO timestamp)
        |
        v
[Needs Escalation?]   (IF: needs_manager_escalation === true)
     |                         |
   true                      false
     |                         |
     v                         v
[Queue Manager Alert]    [Queue Standard Reply]
 route: manager_escalation   route: standard_publish
 sla_hours: 4                sla_hours: 24
     |                         |
     +-----> HTTP response (last node output) <-----+
```

## Input Schema

| Field | Type | Notes |
|-------|------|-------|
| `business_name` | string | Used in the drafted reply |
| `reviewer_name` | string | Used in the drafted reply |
| `rating` | number | Clamped to 1-5 |
| `channel` | string | `google`, `facebook` or `whatsapp` (others default to `google`) |
| `review_text` | string | Scanned for issue and escalation keywords |

## Import Steps in n8n

1. Open your n8n instance and click **Workflows → Add workflow → Import from file**.
2. Select `review-triage-workflow.json`.
3. Open the **Review Webhook** node to see the test and production URLs.
4. For testing, click **Listen for test event** (URL contains `/webhook-test/`). For live use, toggle the workflow **Active** (URL contains `/webhook/`).

## Test with curl

Replace `YOUR_N8N_HOST` with your host (for example `http://localhost:5678`). Use `/webhook-test/` while listening in the editor, or `/webhook/` once active.

**Escalation branch (1-star delay complaint):**

```bash
curl -X POST "http://YOUR_N8N_HOST/webhook/review-triage" \
  -H "Content-Type: application/json" \
  -d '{
    "business_name": "Noor Dental Clinic",
    "reviewer_name": "Ayesha Khan",
    "rating": 1,
    "channel": "google",
    "review_text": "I waited almost two hours past my appointment time and nobody told me why. Very late and disorganized."
  }'
```

Expected: `route: "manager_escalation"`, `sla_hours: 4`.

**Standard branch (5-star review):**

```bash
curl -X POST "http://YOUR_N8N_HOST/webhook/review-triage" \
  -H "Content-Type: application/json" \
  -d '{
    "business_name": "Noor Dental Clinic",
    "reviewer_name": "Sana Malik",
    "rating": 5,
    "channel": "whatsapp",
    "review_text": "Amazing service! The staff were friendly and the doctor explained everything clearly."
  }'
```

Expected: `route: "standard_publish"`, `sla_hours: 24`.

`test-reviews.json` holds three ready-made samples (1-star delay, 3-star neutral, 5-star positive).

## Connecting Downstream

- **Slack (manager alerts):** after **Queue Manager Alert**, add a Slack node (*Send message*) posting `{{$json.business_name}}`, `{{$json.reviewer_name}}`, `{{$json.rating}}` and `{{$json.suggested_reply}}` to a `#review-alerts` channel.
- **Google Business Profile (replies):** after **Queue Standard Reply**, add an HTTP Request node (or Google Business Profile node, where available) with OAuth2 credentials stored in n8n to publish `suggested_reply`. Keep a human approval step before posting if you prefer.
- Store credentials in n8n's credential manager or a local `.env`; never commit them.

## Files

- `review-triage-workflow.json` — importable workflow
- `test-reviews.json` — sample payloads
- `.gitignore`
