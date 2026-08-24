# General Sales-Agent Database Operations

## Purpose

Use this reference when a project needs a **database-first sales workflow**. The names below are defaults, not requirements. Map them to the project’s actual database or CRM before querying.

> **Safety rule:** Keep permanent prospects, source evidence, enrichment evidence, email history, approval-only drafts, and action queue items separate. This preserves provenance, prevents duplicate research, and lets a human review every message before send.

## Logical Schema

| Logical table | Required purpose | Minimum fields |
|---|---|---|
| `prospects` | Canonical account/contact record | `id`, company, domain, contact, title, email, phone, segment, ICP score, pain point, signal hook, verification state, cadence state, exclusion state, timestamps |
| `lead_staging` | Candidate quarantine before promotion | candidate data, source/provenance, qualification state, import state, raw data, promoted prospect ID |
| `email_logs` | Historical touchpoint continuity | prospect ID, touch number, sent/reply dates, subject/body, status, next action date, notes |
| `prospect_sources` | Discovery provenance | prospect ID, provider, source type, external ID, session/task ID, URL, match state, source summary |
| `enrichment_runs` | External batch header | provider, external run ID, requested fields, status, timestamps |
| `prospect_enrichments` | Per-prospect enrichment audit | prospect ID, run ID, provider, discovered identity/contact fields, verification result, raw summary, timestamp |
| `action_queue` | Deterministic agent and sales worklist | prospect ID, run ID, action type, priority, reason, queue state, context snapshot, assignment |
| `email_drafts` | Approval-only copy store | prospect ID, queue ID, draft type, subject, body, prior-log reference, research snapshot, draft state |
| `agent_runs` | Operational run audit | run type, status, counts, context, summary, error field |
| `agent_roles` | Ordered specialist configuration | role key, execution order, source view, batch limit, input/output contracts |

## Recommended Foreign Keys

```text
prospects 1 ── * email_logs
prospects 1 ── * prospect_sources
prospects 1 ── * prospect_enrichments
prospects 1 ── * action_queue
prospects 1 ── * email_drafts
lead_staging * ── 0..1 prospects
agent_runs 1 ── * action_queue
enrichment_runs 1 ── * prospect_enrichments
email_logs 1 ── * email_drafts
action_queue 1 ── * email_drafts
```

## Required State Values

Use check constraints or enum types in production. Replace names only when the project state map explicitly differs.

| Field | Recommended values |
|---|---|
| `qualification_status` | `candidate`, `qualified`, `rejected` |
| `import_status` | `pending`, `imported`, `duplicate`, `rejected` |
| `verification_status` | `unverified`, `research_verified`, `verified`, `do_not_contact` |
| `cadence_stage` | `new`, `touch_1_ready`, `touch_1_sent`, `touch_2_sent`, `touch_3_sent`, `replied`, `converted`, `paused`, `do_not_contact` |
| `queue_status` | `open`, `in_progress`, `ready_for_review`, `completed`, `dismissed`, `superseded` |
| `draft_status` | `ready_for_review`, `approved`, `rejected`, `sent`, `superseded` |
| `action_type` | `enrich`, `verify_contact`, `draft_initial`, `draft_followup`, `review_reply`, `manual_call`, `pause` |

## Lean Read Queries

Always use narrow, role-specific reads. Adapt names to the configured storage map. Retain `LIMIT` values unless the user asks for a larger audit.

```sql
-- Queue controller: create or refresh targeted work items.
SELECT *
FROM start_sales_operations_scan('manual_or_scheduled')
LIMIT 1;

-- Lead qualification work only.
SELECT *
FROM v_agent_qualification_queue
LIMIT 10;

-- Highest-priority enrichment work only.
SELECT *
FROM v_agent_enrichment_queue
LIMIT 8;

-- Draft-ready records only; requires a reachable and eligible contact.
SELECT *
FROM v_agent_draft_queue
LIMIT 8;

-- Sales-agent review queue.
SELECT
  q.id AS queue_id,
  q.action_type,
  q.priority,
  q.reason,
  p.company_name,
  p.contact_name,
  p.contact_title,
  p.email,
  p.phone,
  p.cadence_stage,
  p.verification_status
FROM action_queue AS q
JOIN prospects AS p ON p.id = q.prospect_id
WHERE q.queue_status IN ('open', 'ready_for_review')
ORDER BY q.priority DESC, q.recommended_on ASC
LIMIT 25;

-- Avoid duplicate enrichment before any provider call.
SELECT
  provider,
  result_status,
  email,
  email_verification_status,
  phone,
  matched_title,
  verified_at,
  raw_summary
FROM prospect_enrichments
WHERE prospect_id = :prospect_id
ORDER BY verified_at DESC, id DESC
LIMIT 10;
```

## Core Write Patterns

### 1. Qualify and Promote

```sql
UPDATE lead_staging
SET qualification_status = 'qualified',
    updated_at = now()
WHERE id = :staging_id
  AND qualification_status = 'candidate';

SELECT promote_qualified_staged_leads();
```

Reject without deleting history:

```sql
UPDATE lead_staging
SET qualification_status = 'rejected',
    import_status = 'rejected',
    updated_at = now()
WHERE id = :staging_id
  AND qualification_status = 'candidate';
```

### 2. Store Provider Provenance

Store **Vibe Prospecting** company/contact matches in the source ledger.

```sql
INSERT INTO prospect_sources (
  prospect_id, provider, source_type, external_entity_id,
  session_id, dataset_or_table, source_url, match_status, raw_summary
)
VALUES (
  :prospect_id, 'Vibe Prospecting', :source_type, :external_entity_id,
  :session_id, :dataset_or_table, :source_url, :match_status,
  :raw_summary::jsonb
)
ON CONFLICT (prospect_id, provider, source_type, external_entity_id)
DO UPDATE SET
  source_url = EXCLUDED.source_url,
  match_status = EXCLUDED.match_status,
  raw_summary = EXCLUDED.raw_summary,
  last_verified_at = now();
```

Store **Apify, Clay, and FullEnrich** outputs in the enrichment audit. Record only Clay insights that materially improve targeting, pain point, subject line, or CTA.

```sql
INSERT INTO prospect_enrichments (
  prospect_id, enrichment_run_id, provider, matched_name,
  matched_company, matched_title, email, email_verification_status,
  phone, linkedin_url, company_description, result_status, raw_summary
)
VALUES (
  :prospect_id, :enrichment_run_id, :provider, :matched_name,
  :matched_company, :matched_title, :email, :email_verification_status,
  :phone, :linkedin_url, :company_description, :result_status,
  :raw_summary::jsonb
);
```

### 3. Update a Canonical Prospect

Update only when the provider result is stronger than the stored record.

```sql
UPDATE prospects
SET
  contact_name = COALESCE(:contact_name, contact_name),
  contact_title = COALESCE(:contact_title, contact_title),
  email = COALESCE(:email, email),
  phone = COALESCE(:phone, phone),
  signal_hook = COALESCE(:signal_hook, signal_hook),
  verification_status = :verification_status,
  cadence_stage = CASE
    WHEN :verification_status IN ('research_verified', 'verified')
         AND COALESCE(:email, email) IS NOT NULL
    THEN 'touch_1_ready'
    ELSE cadence_stage
  END,
  updated_at = now()
WHERE id = :prospect_id;
```

### 4. Store an Approval-Only Draft

```sql
INSERT INTO email_drafts (
  prospect_id, action_queue_id, draft_type, subject, body,
  based_on_email_log_id, research_snapshot, status
)
VALUES (
  :prospect_id, :queue_id, :draft_type, :subject, :body,
  :latest_email_log_id, :research_snapshot::jsonb, 'ready_for_review'
);

UPDATE action_queue
SET queue_status = 'ready_for_review',
    updated_at = now()
WHERE id = :queue_id
  AND queue_status IN ('open', 'in_progress');
```

### 5. Send Only After Explicit Approval

Use a transaction after a user has approved the specific stored draft.

```sql
BEGIN;

UPDATE email_drafts
SET status = 'sent',
    reviewed_at = COALESCE(reviewed_at, now()),
    sent_at = now()
WHERE id = :draft_id
  AND status = 'approved';

INSERT INTO email_logs (
  prospect_id, touch_number, email_subject, email_body,
  sent_date, status, next_followup_date, notes
)
SELECT
  d.prospect_id, :touch_number, d.subject, d.body,
  CURRENT_DATE, 'sent', :next_followup_date,
  'Sent after explicit human approval; draft_id=' || d.id
FROM email_drafts AS d
WHERE d.id = :draft_id
  AND d.status = 'sent';

UPDATE prospects
SET cadence_stage = :next_cadence_stage,
    updated_at = now()
WHERE id = :prospect_id;

UPDATE action_queue
SET queue_status = 'completed',
    completed_at = now(),
    updated_at = now()
WHERE id = :queue_id;

COMMIT;
```

### 6. Reply, Opt-Out, and Exclusion Handling

```sql
UPDATE email_logs
SET reply_received = true,
    reply_date = CURRENT_DATE,
    reply_body = :reply_body,
    status = 'replied'
WHERE id = :email_log_id;

UPDATE prospects
SET cadence_stage = 'replied',
    updated_at = now()
WHERE id = :prospect_id;
```

```sql
UPDATE prospects
SET verification_status = 'do_not_contact',
    cadence_stage = 'do_not_contact',
    updated_at = now()
WHERE id = :prospect_id;

UPDATE action_queue
SET queue_status = 'dismissed',
    completed_at = now(),
    updated_at = now()
WHERE prospect_id = :prospect_id
  AND queue_status IN ('open', 'in_progress', 'ready_for_review');
```

## Provider Decision Rules

| Provider | Use when | Do not use when |
|---|---|---|
| Vibe Prospecting | Matching a company, discovering decision makers, sourcing structured candidates | The company/role is already precisely identified and no source provenance is needed |
| Apify | Validating official business context, public contact routes, operating model, and timely account signals | A primary official source has already been reviewed recently and no new context is needed |
| Clay | A specific account/contact insight would materially improve messaging | Generic firmographics or bulk data would not change the message |
| FullEnrich | Professional work email/phone verification materially improves contactability | The contact method is already verified and compliant with configured contact rules |

## Efficiency Rules

1. Begin every run with the deterministic queue scan, not a broad research task.
2. Do not enrich a prospect twice when a recent audit already answers the active question.
3. Use providers in the order Vibe Prospecting → Apify → Clay only when message context is missing → FullEnrich only when verification adds value.
4. Do not source new leads when the active verified pipeline meets the configured threshold.
5. Do not draft before a contact is `research_verified` or `verified`.
6. Do not scan inboxes to reconstruct cadence; use email logs and current draft/queue records.
7. Use RLS policies before exposing any sales tables to a client-side dashboard. Keep service-role credentials server-side.
