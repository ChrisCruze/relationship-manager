# Phase 2 — Planning (PRD, Architecture, UX)

## 1. Product Requirements Document
### Scope & Priorities
1. **MVP (P0)**
   - Unified capture experience (AI note parser, manual overrides).
   - Contact list & profile views w/ cadence reminders.
   - Outreach suggestion composer with copy templates.
   - Airtable bidirectional sync service.
2. **P1 Enhancements**
   - Dashboard KPIs and health scoring widgets.
   - Weekly digest email summarizing due contacts.
   - Mobile-friendly shortcuts (installable PWA shell).
3. **Out-of-Scope (future)**
   - Full CRM automation, sentiment heatmaps, auto-SMS outreach.

### User Journeys
1. **Capture & Process**: User writes a note → AI categorizes (person, context, tags, next action) → user confirms → data syncs to Airtable.
2. **Reminder Follow-up**: Dashboard surfaces overdue contacts → user opens profile → reviews AI summary → one-click insert outreach template.
3. **Insights Loop**: Weekly digest identifies top opportunities → user schedules tasks or snoozes w/ reason.

### Acceptance Criteria
- From capture submit to Airtable update <= 10 seconds.
- Every sync logged for audit (timestamp, record id, delta fields).
- Cadence reminder counts accurate vs Airtable `Next Due` formula.

## 2. Architecture Blueprint
```
+-------------+        HTTPS/API         +-------------------+
|  Web Client | <----------------------> |  API Gateway      |
+-------------+                          +-------------------+
        |                                           |
        v                                           v
+-----------------+      Webhooks      +--------------------+
| Worker Functions| <----------------- | Airtable Base      |
|  (Node/TS)      | -----------------> | (REST API)         |
+-----------------+   Batched Writes   +--------------------+
        |
        v
+-----------------+        +-------------------+
| AI Services     |        | Notification Jobs |
| (Claude/GPT)    |        | (email/SMS)       |
+-----------------+        +-------------------+
```
- **Client**: React/Vite single-page app served statically.
- **API Gateway**: Edge runtime (Next.js/Cloudflare Workers) exposing REST + SSE endpoints.
- **Worker Functions**: Durable background queue for Airtable sync, note parsing, and reminders.
- **Data Flow**: Airtable remains primary data store; API caches responses in KV store (Upstash/Redis) for fast reads.
- **Observability**: Centralized logging (OpenTelemetry) and alerting for failed syncs.

## 3. UX Planning
### Information Architecture
- Global nav: Dashboard · People · Capture · Automations · Settings.
- Each profile: hero (name, category, cadence), quick stats (last contact, due in X days), timeline, AI suggestions.

### Low-Fidelity Wireframe Notes
1. **Dashboard**: KPI cards (Overdue Contacts, Avg Cadence Drift, Active Notes), list of "People to reach out to this week", heatmap placeholder.
2. **Capture Modal**: Large textarea, tone dropdown, optional attachments, AI output preview (Highlights, Next Action, Tags) with edit controls.
3. **Profile Page**: Left column = essential fields, right column = tabs (History, Notes, Tasks, AI Drafts). Floating "Send message" CTA.

### Content Strategy
- Tone: encouraging, human, friendly.
- Microcopy emphasises intentionality ("Nudge", "Reconnect", "Celebrate").
- Provide educational tooltips describing cadence and health metrics.

## 4. Delivery Plan
| Milestone | Description | Owner | Timeline |
| --- | --- | --- | --- |
| M1 | Implement Airtable service layer & data cache | Backend | Week 1 |
| M2 | Ship capture UI + AI parsing pipeline | Full-stack | Week 2 |
| M3 | Build reminders dashboard + notification digest | Frontend | Week 3 |
| M4 | Beta hardening (observability, polish, accessibility) | All | Week 4 |

## 5. Open Questions
1. Should AI outputs write directly to Airtable or remain as suggestions until approval?
2. What notification channel is preferred for reminders (email vs SMS vs in-app)?
3. How will OAuth/authentication be handled if multiple users manage the same base?
