# Fraud Triage — Gen AI Risk Orchestration (Phase 1)

**Part of the InsightLoom project** — *AI-Powered Fraud Signal Detection & Data Hygiene Validation*

**Author / Module owner:** Sini Govinda Pillai — *Data Scientist & Risk Analyst*
**Module:** Module 4 — Risk Scoring & Pipeline Orchestration

Built in [n8n](https://n8n.io/), this workflow takes a transaction's ML fraud score, layers a deterministic risk-scoring engine and an LLM-based risk analyst agent on top of it, and automatically decides whether the case gets escalated to the SOC (Security Operations Center) or simply logged for review — replacing what would otherwise be manual, per-transaction analyst triage.

---

## About InsightLoom

InsightLoom is a 5-person, Gen AI-first project (July 2025) covering fraud signal detection and data hygiene validation end to end. This repository documents **Module 4 — Risk Scoring & Orchestration** only; Modules 1, 2, 3, and 5 are owned and maintained independently by the respective team members below.

| Team Member | Role | Module Ownership |
|---|---|---|
| Vaishali Ghumare | Master Data Governance Analyst | Module 1 — Data Validation & Governance |
| Rekha H K | Data Scientist | Module 2 — Fraud Model Development |
| Basabdutta Mohanty | Data Analyst | Module 3 — Dashboards & Reporting |
| Sini Govinda Pillai | Data Scientist & Risk Analyst | Module 4 — Risk Scoring & Orchestration |
| Rashmi A S | SOC Engineer (Cybersecurity) | Module 5 — Security Triage & Incident Response |

**Pipeline flow** — each module feeds into the next:

**Vaishali** (Clean data) → **Rekha** (Fraud scores) → **Basab** (Dashboards) → **Sini** (Orchestration) → **Rashmi** (SOC response)

> **NOTE:** Everyone works independently against mock/sample data. The data contract (agreed field names, formats, and sample JSON between modules) is the key dependency — established in Week 1 before independent builds began.

---

## Where this fits in InsightLoom

InsightLoom splits fraud detection across five independent modules that hand off to each other:

`Vaishali (data validation) → Rekha (fraud model / ML score) → Basab (dashboards) → Sini (risk scoring & orchestration) → Rashmi (SOC / incident response)`

This repo covers **Module 4**: the layer that takes Module 2's ML fraud score plus transaction metadata and turns it into a severity classification, a case summary, and an escalation decision — the risk-analyst function of the pipeline, not the model-building function (that's Module 2's responsibility).

## Problem

Reviewing every fraud-model alert by hand is slow and inconsistent, and a risk analyst's judgment — severity, escalation reasoning, recommended action — usually lives in someone's head or a scratch note, not a structured, auditable record. This workflow automates that judgment call at machine speed while keeping it explainable.

## Why Phase 1 is risk-analyst work, specifically

It's worth being explicit about this, since Phase 2 (below) deliberately shifts to the *other* half of a dual data-scientist/risk-analyst skill set:

- The workflow's outputs — severity classification, case summary, escalation reason, recommended action, escalation routing — are exactly the deliverables listed for this module: risk assessment and triage, not model development.
- It **consumes** an ML fraud score as a given input (from Module 2's model) rather than training or evaluating one. Consuming a score and turning it into a decision + routing action is risk management, not data science.
- No embeddings, no retrieval, no model training or evaluation appear anywhere in Phase 1 — it's a deterministic scoring formula plus an LLM reasoning over a single transaction in isolation, which mirrors exactly what a human risk analyst does when reviewing one case at a time.

Phase 2 (see Roadmap) intentionally moves into data-science territory — building a fraud knowledge base, embeddings, and retrieval — to demonstrate the other side of that dual role.

## Approach

1. **Score deterministically** — `Risk Score Engine` (Python) computes a weighted 0–100 risk score from transaction features (distance from home, prior fraud count, transaction velocity, international/new-merchant flags, the upstream ML score, etc.), with a full component-by-component breakdown for auditability.
2. **Reason with an LLM** — an **AI Agent** (Gemini Chat Model, Anthropic Claude or OpenAI, configurable) reviews the same transaction plus the deterministic score and its breakdown, and returns a structured verdict — `severity`, `summary`, `escalation_reason`, `recommended_action` — enforced via a Structured Output Parser so the output is always machine-parseable, never free text.
3. **Reunite and flatten** — n8n's AI Agent node drops the original transaction fields, so a **Merge** node (combine by position) reunites the AI verdict with the original transaction + deterministic score, and a **Prepare Full Record** node (Python) flattens everything into one clean record.
4. **Route the decision** — a **Switch** node checks `severity`: `CRITICAL` or `HIGH` → escalate; everything else falls through.
   - **Escalate branch** → an **HTTP Request** posts the full record to the SOC's alerting endpoint.
   - **Unconditional branch** → every transaction, regardless of severity, is appended to a **Google Sheets** log for audit and future analysis.

## Architecture

```
[Webhook: transaction + ML score]
        │
        ▼
[Risk Score Engine — Python]
  (weighted_risk_score + score_breakdown)
        │
        ├───────────────────────────────┐
        ▼                               │
[AI Agent] ── Chat Model (Claude/GPT)    │
   │       └─ Structured Output Parser   │
   ▼       (severity, summary,           │
[Merge — combine by position]  ◀── escalation_reason,
  (AI verdict + original transaction      recommended_action)
   + deterministic score, reunited)      │
        │◀────────────────────────────────┘
        ▼
[Prepare Full Record — Python]
  (flattens into one clean record)
        │
        ├──────────────────────────────────────────┐
        ▼                                           ▼
[Switch: severity == CRITICAL/HIGH?]      [Google Sheets: Append Row]
        │                                  (logs every case, every
        ▼ yes                              severity — unconditional)
[HTTP Request → SOC webhook]
```

## Components

| Node | Role |
|---|---|
| Webhook | Entry point — receives the upstream ML model's output + transaction data via POST |
| Risk Score Engine (Python) | Deterministic, explainable 0–100 risk score with a component breakdown |
| AI Agent (Claude / GPT) | LLM risk-analyst reasoning on top of the deterministic score |
| Structured Output Parser | Forces the LLM's verdict into a fixed schema (severity/summary/reason/action) |
| Merge (combine by position) | Reunites the AI verdict with the original transaction, since the AI Agent node drops it |
| Prepare Full Record (Python) | Flattens the merged item into one record for downstream routing and logging |
| Switch | Routes CRITICAL/HIGH severities to SOC escalation; everything else falls through |
| HTTP Request | Posts the full record to the SOC's escalation endpoint |
| Google Sheets — Append Row | Unconditional audit log of every transaction processed, any severity |

## Beneficiaries and value

- **Immediate beneficiary (Phase 1): the risk analyst.** The workflow automates the exact judgment work a risk analyst does per case — severity call, escalation reasoning, recommended action — so that work happens consistently and instantly instead of one alert at a time by hand.
- **Downstream beneficiary: SOC (Module 5).** High-severity cases arrive pre-triaged with a reasoned severity and recommended action, not raw model output.
- **Value:** faster time-to-escalation, a consistent and explainable severity call on every case, and a full audit trail (via the unconditional Sheets log) for compliance and later model tuning.

## Roadmap — Phase 2 (data-science layer)

Phase 1 deliberately includes no vector store, no RAG, and no external tools — the AI Agent reasons only from the current transaction and its pretrained knowledge. Phase 2 adds the pieces that turn this into a genuinely data-science-driven system:

1. **Fraud Pattern Retrieval (RAG).** Build a fraud knowledge base (past confirmed cases, known fraud patterns) and have the AI Agent retrieve relevant context from it *before* forming a verdict, instead of relying solely on pretrained knowledge. This grounds `escalation_reason` in the team's actual fraud history rather than generic priors — important for a risk analyst who needs to trust and audit the reasoning, not just read it.
2. **Fraud Case Similarity Search & Analyst Recommendations.** Generate embeddings from transaction summaries and retrieve the most similar historical cases for each new alert, surfacing "here's what happened with similar past cases" as an investigation aid. This is squarely an analyst-facing research tool, and the embedding/retrieval work behind it — index design, embedding choice, retrieval evaluation — is real data-science work.

Together, these two additions round out the dual data-scientist/risk-analyst skill set this module is meant to showcase: Phase 1 demonstrates operationalizing a score into a decision; Phase 2 demonstrates building the retrieval/embeddings layer that makes that decision trustworthy.

## Setup

1. Import the workflow JSON into your n8n instance (**Workflows → Import from File**).
2. Configure credentials:
   - Anthropic (Claude) or OpenAI API key for the Chat Model node
   - Google Sheets OAuth connection for the Append Row node
   - Your SOC's real escalation endpoint URL in the HTTP Request node (replace the test webhook.site URL)
3. Confirm the Switch node's severity thresholds (`CRITICAL`/`HIGH` → escalate) match your risk appetite.
4. Activate the workflow and point transaction data at the Webhook's production URL.

Test payloads (low-risk and high-risk, matching the transaction schema used here) are available in the build guide accompanying this repo.

## Tech stack

- n8n (workflow orchestration)
- Python (deterministic risk scoring, record flattening — n8n's native Python runner)
- Anthropic Claude / OpenAI (LLM reasoning)
- Structured output parsing (schema-constrained LLM responses)
- Google Sheets (audit logging)
- Webhooks / HTTP requests (integration layer)

## Status

- ✅ Phase 1 — built and tested end-to-end (deterministic score + LLM reasoning + SOC escalation + unconditional audit log).
- 🔜 Phase 2 — fraud pattern RAG + case similarity search (planned; see Roadmap above).

## License

MIT — feel free to reuse or adapt.
