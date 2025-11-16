# Phase 3 — Solutioning (Technical Design)

## 1. System Components
1. **Frontend (Relationship Workspace)**
   - Vite + React w/ TanStack Router + Query for stateful caching.
   - Component library: Radix UI primitives + Tailwind for theming.
   - Authentication context storing session + Airtable API key proxy token.
2. **API/Backend**
   - Next.js (App Router) deployed to Vercel / Cloudflare Pages functions.
   - Routes: `/api/contacts`, `/api/capture`, `/api/reminders`, `/api/outreach`.
   - Middleware for auth, rate limiting, and observability traces.
3. **Workers & Queues**
   - Background jobs running on Cloudflare Workers/Queues or AWS Lambda + SQS.
   - Jobs: `note-parse`, `airtable-sync`, `reminder-digest`, `insight-generation`.
4. **External Services**
   - Airtable REST API as data store.
   - AI inference (OpenAI GPT-4o mini & Anthropic Claude) with fallback + guardrails.
   - Notification provider (Resend) for digests.

## 2. Data Contracts
### Capture Payload
```json
{
  "contactId": "recXXXX",
  "rawNote": "Met Sam at the AI meetup...",
  "context": {"channel": "meetup", "location": "SF"},
  "tone": "warm"
}
```
### Parsed Note Schema
```json
{
  "highlights": ["Discussed job search", "Interested in AI coaching"],
  "nextAction": {"type": "invite", "dueInDays": 7},
  "sentiment": "positive",
  "tags": ["career", "ai"],
  "updates": {
    "last_contact": "2024-06-04",
    "status": "Nurture",
    "summary": "Met at AI meetup, exploring coaching"
  }
}
```
### Reminder Item
```json
{
  "contact": {"id": "rec123", "name": "Sam"},
  "dueDate": "2024-06-11",
  "cadenceDays": 30,
  "overdueDays": 4,
  "suggestedAction": "Congratulate Sam on finishing the AI cohort"
}
```

## 3. Workflows
### Capture Workflow
1. User submits note → `capture` API validates & stores raw note in KV store (per-contact log).
2. API enqueues `note-parse` job with note id + metadata.
3. Worker calls AI service with structured prompt (system instructions + context) and receives parsed payload.
4. Worker writes sanitized updates into Airtable via batched `PATCH`.
5. Worker publishes event to `outreach-suggestions` stream; frontend subscribes via SSE to show AI recommendations.

### Reminder Workflow
1. Nightly `reminder-digest` job queries Airtable for `is_due` flag.
2. It groups contacts per user, calculates priority (days overdue + importance tag), caches results.
3. API exposes `/api/reminders` for UI and triggers digest email via Resend templates.

### Insight Workflow
1. Weekly job aggregates interaction metrics (touch count last 30/60/90 days, freshness) from Airtable exports.
2. AI summarizer generates personalized insight bullet points.
3. Insights stored in `insights` table (Airtable) + served through dashboard.

## 4. Security & Compliance
- Airtable API key stored in server-side secret manager (Vercel env) and never sent to browser.
- Frontend authenticated via passwordless magic links (Supabase Auth) issuing JWT used to call backend.
- Role-based access: Owner (full), Contributor (capture + outreach), Viewer (read-only).
- PII encryption: only metadata stored locally; raw notes hashed when persisted to logs.
- Audit log maintained in separate table capturing actor, action, timestamp, payload diff.

## 5. Observability & Quality
- Structured logging (pino) w/ request ids.
- Metrics exported to Grafana Cloud (latency, error rate, queue depth).
- Feature flags (LaunchDarkly) for progressive rollout of AI auto-updates.
- Testing strategy: unit tests for parsers, contract tests for Airtable integration via Mock Service Worker, end-to-end smoke tests using Playwright.

## 6. Implementation Risks & Mitigations
| Risk | Detail | Mitigation |
| --- | --- | --- |
| Airtable schema drift | Manual field edits break sync | Build schema validator at startup + doc for required fields |
| AI latency | Model responses > 5s degrade UX | Use streaming responses + caching of prompts, consider fine-tuned smaller models |
| Notification deliverability | Emails hitting spam | Authenticate domain (SPF/DKIM), allow digest scheduling |
| Multi-user scaling | Each user might have unique Airtable base | Introduce per-user base config + OAuth to avoid shared key |
