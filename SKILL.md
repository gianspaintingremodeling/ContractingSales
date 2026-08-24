---
name: sales-agent-general
description: "Operate a database-first outbound sales workflow for any industry. Use for: sourcing and qualifying B2B prospects, enriching companies and decision-makers with Vibe Prospecting, Apify, Clay, and FullEnrich, managing approval-only outreach cadences, and maintaining a sales-agent action queue in Supabase or another relational database."
---

# Sales Agent General

Operate outbound sales as a **lean, database-first pipeline**. Use the campaign database as the source of truth. Do not reconstruct history from broad Gmail, spreadsheet, or web scans when the current queue, email logs, and enrichment audits already provide the needed context.

## 1. Configure Before Running

Create or confirm a project configuration before sourcing, enrichment, or drafting. Never assume the offer, ICP, proof points, geography, sending identity, or call to action from another project.

| Configuration item | Required decision |
|---|---|
| Business and offer | What is sold, who receives value, and what work/outcome is offered? |
| ICP and anti-ICP | Which industries, company types, sizes, geographies, and roles qualify or must be excluded? |
| Buyer roles | Which titles are valid decision-makers, operators, influencers, or referral partners? |
| Proof | Which factual case studies, metrics, credentials, customer outcomes, and reviews may be used? |
| Contact rules | Is a public email enough, is verified work email required, are phone calls allowed, and which contact channels are prohibited? |
| Cadence | What are the touch limits, spacing, exit rule, and reply/opt-out states? |
| Writing rules | Voice, approved greeting, sender identity, CTA, prohibited phrases, and signature policy. |
| Storage map | Database project, table/view/function names, RLS policy, and sales-agent access model. |

If any critical configuration is missing, ask the user before creating an outreach draft or entering a new lead into the permanent prospect table.

## 2. Prerequisites and Supporting Skills

Confirm the appropriate database connection before writing data. Confirm only the enrichment connectors needed for the active batch: Vibe Prospecting, Apify, Clay, and/or FullEnrich.

Use supporting skills only when their step is active:

| Step | Supporting capability |
|---|---|
| Market, peer, and lookalike research | ICP research/prospecting skill; lean research workflow |
| Database schema and scheduled workflow | Automation/scheduling and connector-configuration skills |
| Copy quality and sequence design | Outreach/copywriting rules, anti-slop editing, and sequence-writing workflow |
| Account/contact intelligence | Vibe Prospecting, Apify, Clay, and FullEnrich |

Read `references/database_operations.md` before queries or writes. Adapt its default table names only through the project storage map.

## 3. Mandatory Guardrails

- **Never send outreach automatically.** Save drafts as `ready_for_review`; require explicit human approval before any send action.
- Preserve `do_not_contact`, opt-out, existing-client, active-opportunity, and exclusion records. Never re-add or contact those accounts.
- Process only the active role-specific view and its batch limit. Do not read the full prospect table except through the deterministic queue refresh or a user-approved audit.
- Deduplicate by normalized company name, domain, and—when present—email before promotion.
- Store the strongest available business email and phone number with provider provenance. Do not treat an inferred address as verified.
- Use real evidence to identify a concrete account pain point, operational risk, or desired outcome. Do not use generic industry copy.
- Use only approved factual proof. Never invent customer outcomes, logos, endorsements, savings, or credentials.
- Follow the configured cadence exit rule. Do not continue a sequence after an opt-out, negative reply, conversion, or max-touch rule.

## 4. Ordered Sub-Agent Workflow

Run specialists in this order. The sequence protects near-term pipeline work and prevents unnecessary enrichment or drafting.

| Order | Specialist | Read only | Write / handoff |
|---:|---|---|---|
| 0 | Queue Controller | deterministic scan function | Creates prioritized action queue from existing states and dates. |
| 1 | Lead Qualifier | qualification queue | Qualifies/rejects staged leads and promotes qualified records. |
| 2 | Contact & Signal Enricher | enrichment queue | Writes source provenance, enrichment audits, verified contact data, and message-relevant signals. |
| 3 | Cadence & Draft Specialist | draft queue | Produces approval-only initial, follow-up, or reply drafts. |
| 4 | Source Scout | sourcing brief | Runs only if active verified pipeline is below the configured threshold. |

### 0. Queue Controller

Start every run with the deterministic scanner. It reads current dates, stage, reply flags, verification gaps, and assignment state without asking AI to re-evaluate every prospect.

Record the returned agent-run ID. Then use only role-specific views and their configured limits. If a prior queue item is no longer applicable, mark it `superseded` or `dismissed`; do not silently delete history.

### 1. Lead Qualifier

Review no more than the configured qualification batch. Evaluate a staged candidate against the configured ICP, anti-ICP, geography, role relevance, recurring need, account value, and credible use case.

Set a clear outcome:

- `qualified`: fits the ICP and has an ethical, credible reason for outreach.
- `rejected`: does not fit, lacks a reachable operating use case, is excluded, or is out of market.
- `candidate`: insufficient evidence; send to enrichment only when the information gap can realistically change the decision.

Promote only `qualified` leads to the permanent prospect table. Promotion must be idempotent and must not overwrite a stronger existing record.

### 2. Contact & Signal Enricher

Read only the highest-priority open enrichment actions. Use providers in the following order and stop when the active record has enough credible information for the next stage:

1. **Vibe Prospecting:** discover or match company and named decision-maker candidates; store match/session provenance.
2. **Apify:** validate the official site, actual business model, public contact paths, decision-maker context, concrete pain point, and timely signal.
3. **Clay:** use only when the message needs a material account/contact insight, such as a role, work history, hiring/funding event, initiative, stack, or account signal. Do not call Clay for generic filler.
4. **FullEnrich:** use only when professional email or phone verification would materially improve contactability or confidence.

Write Vibe matches to the sources ledger. Write Apify, Clay, and FullEnrich outputs to the enrichment audit. Update the permanent prospect only when the new data is stronger, more recent, or better verified.

Use `research_verified` only when a credible public/official contact path has been validated. Use `verified` only for a confirmed professional contact method. Do not advance a record just to clear a queue.

### 3. Cadence & Draft Specialist

Read only the draft queue, which must contain a reachable contact, the latest sent touch, and the current cadence action. If account or role context is insufficient for a credible message, return the record to enrichment; do not write vague outreach.

For an initial touch, write in this order:

1. A truthful, specific reason for reaching out now.
2. A concrete operating pain point, risk, or outcome relevant to that account.
3. A short bridge to the offer and one approved proof point.
4. A project-, account-, or outcome-oriented CTA from the configuration.

For a follow-up, build directly on the latest email-log record and any new signal. Add net-new value; do not use generic follow-up language or repeat the initial message.

Apply the configured style rules and anti-slop pass. Use direct, human language with no invented familiarity, vague claims, manufactured urgency, or unapproved signature block.

Save the subject, body, draft type, source research snapshot, and latest email-log reference to the draft store with `status='ready_for_review'`. Set the related queue item to `ready_for_review`. Do not send.

### 4. Source Scout

Run last and only if the active verified pipeline is below the configured threshold. Use the source brief and project configuration to find a small replenishment batch, normally no more than five candidates.

Use Vibe Prospecting first for structured company/decision-maker discovery. Validate fit before staging. Include company, website/domain, segment, source reference, ICP score, named contact where available, email/phone where available, and one specific use case. The Lead Qualifier owns promotion into permanent prospects.

## 5. State Transitions

Use a consistent, inspectable state model.

| Entity | Recommended states |
|---|---|
| Lead staging | `candidate` → `qualified` / `rejected` |
| Verification | `unverified` → `research_verified` → `verified` / `do_not_contact` |
| Cadence | `new` → `touch_1_ready` → `touch_n_sent` → `replied` / `converted` / `paused` / `do_not_contact` |
| Action queue | `open` → `in_progress` → `ready_for_review` → `completed`; use `superseded` or `dismissed` when appropriate |
| Draft | `ready_for_review` → `approved` → `sent`; use `rejected` or `superseded` when appropriate |

`approved` permits a separately authorized sending workflow; it is not itself a send instruction.

## 6. Lean Run Cadence

Default caps—customize them only when the project configuration changes:

| Role | Default cap |
|---|---:|
| Qualifier | 10 staged leads |
| Enricher | 8 prospects |
| Draft specialist | 8 drafts |
| Source scout | 5 candidates, only when pipeline is low |

For a scheduled run, process stages sequentially: queue → qualify → enrich → draft → conditional sourcing. Do not run source discovery if the verified, active pipeline already meets the configured threshold.

End every run with a concise operational report containing queue counts, promotion/rejection outcomes, provider-enrichment results, drafts ready for review, blocked records, exclusions, and the exact next action.

## 7. Required Database Records

The default relational schema contains permanent prospects, email history, lead staging, source provenance, enrichment runs/audits, action queue, drafts, and agent runs. Use the reusable queries and write patterns in `references/database_operations.md`.

When using a different CRM or database, preserve these logical entities and foreign-key relationships even if table names differ.
