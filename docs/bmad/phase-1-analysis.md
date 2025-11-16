# Phase 1 — Analysis & Requirements

## 1. Problem Statement
Relationship data is currently scattered across memories, chats, and siloed tools, making it difficult to remember meaningful details or follow up consistently. Without a structured workflow, thoughtful outreach is sporadic and relationships slowly decay.

## 2. Objectives
- Provide a single source of truth for every relationship, powered by the Airtable base described in the root README.
- Decrease the friction of capturing new context by letting AI structure notes automatically.
- Surface the right outreach reminders so users re-engage before the relationship goes cold.
- Enable measurable insight into relationship health (cadence adherence, freshness of data, interaction quality).

## 3. Target Users & Personas
| Persona | Description | Needs |
| --- | --- | --- |
| Intentional Connector | Busy professional who intentionally curates a "core circle" of people | Fast note capture, prioritization cues, human-like outreach copy |
| Community Builder | Organizer of meetups & online communities | Segmentation (tags, groups), high-volume sync w/ Airtable, automation hooks |
| Founder / Sales Leader | Balances pipeline + personal relationships | KPI dashboard, cadence alerts tied to CRM-like flows |

## 4. Success Metrics
- ≥80% of contacts have an up-to-date "last contact" date within 60 days.
- ≥70% of captured notes are auto-categorized correctly on first pass (measured via manual review).
- Mean outreach cadence variance stays within ±5 days for core contacts.
- Weekly AI-generated insights adopted by ≥60% of beta users (clicked or copied).

## 5. Constraints & Assumptions
- Airtable remains the system of record; no direct database access.
- AI models accessed via Claude/GPT APIs, budgeted for light usage (under 50k tokens/day in beta).
- MVP is a responsive web experience backed by serverless functions; native apps are out-of-scope.
- Personal data must stay within encrypted storage and respect GDPR/CCPA for export/delete.

## 6. Requirements Inventory
### Functional
1. Capture free-form note, auto-parse into: highlights, next action, sentiment, metadata.
2. Sync parsed entities to Airtable fields (Name, Summary, Tags, Last Contact, Cadence, etc.).
3. Generate outreach suggestions (template text + channel + reason) per contact.
4. Remind user when "Next Due" <= today.
5. Present dashboard (contact frequency, overdue count, health score, freshness chart).
6. Provide personal profile view w/ timeline of touches and AI-summarized history.

### Non-Functional
- P95 response time < 2s for profile loads (cached Airtable reads).
- Sync jobs retried automatically (idempotent writes, exponential backoff).
- Sensitive secrets stored outside repo via environment variables.

## 7. Risks & Mitigations
| Risk | Impact | Mitigation |
| --- | --- | --- |
| Airtable rate limits (5 req/s) | Delayed syncs | Batch writes, use caching layer, schedule background workers |
| AI hallucinations | Wrong status updates | Require human confirmation for high-impact changes, keep change log |
| User adoption | Lack of daily habit | Provide "nudges" (email/SMS digest), make capture frictionless |
| Privacy | Sensitive relationship data leaks | Role-based access, encryption at rest, anonymize analytics |

## 8. Dependencies
- Airtable base `appaxtoj0JmpSN2hE`, table `tblYBIz2V2XlO3Mf9`.
- OpenAI/Anthropic API keys.
- Notification service (email via Postmark/Resend; optional SMS).
- BMAD Method workflow tooling for subsequent phases.
