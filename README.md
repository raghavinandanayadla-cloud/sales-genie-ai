# SalesGenie AI — Lead Intelligence and Sales Workspace

SalesGenie AI is a local-development sales workspace for managing leads,
reviewing evidence-based company insights, preparing outreach drafts, recording
sales conversations, synchronizing selected CRM data, and monitoring pipeline
activity.

This README is the project entry point. It includes the architecture, complete
repository layout, a worked synthetic lead workflow, setup instructions, and
links to the detailed requirements, API, database, and milestone documents.
Generated information is an estimate until reviewed by a person.

## Contents

- [Project overview](#project-overview)
- [Architecture and workflow](#architecture-and-workflow)
- [Repository structure](#repository-structure)
- [Worked example: Northstar Analytics](#worked-example-northstar-analytics)
- [AI limits and human review](#ai-limits-and-human-review)
- [Features](#features)
- [Runtime requirements](#runtime-requirements)
- [Run locally on Windows](#run-locally-on-windows)
- [Run with Docker Compose](#run-the-full-stack-with-docker-compose)
- [Verification status](#verification-status)
- [Requirements specification](#requirements)
- [API contract](#api-contract)
- [Development setup](#development-setup)
- [Milestone 1 rubric and test report](#milestone-1-ai-evaluation-rubric)
- [Milestone 2 test report](#milestone-2-test-report)
- [Milestone 3 verification](#milestone-3-verification)
- [Database guide](#database-guide)
- [Sprint 1 backlog](#sprint-1-backlog)
- [Sprint 3 backlog](#sprint-3-backlog)
- [Database diagram](#database-er-diagram)

<a id="milestone-3-verification"></a>
## Milestone 3 verification — 7 and 13 November 2026

- Automated suite: **38 passed, 1 skipped** (PostgreSQL-only); run with `python -m pytest db\tests -q`.
- Python syntax compilation: `python -m compileall -q api main.py app.py db alembic` passed.
- Latest-prompt local Ollama checks: both fictional sample conversations produced summaries, salient points, and action items.
- Human review of summary quality: requester confirms the review is complete; case-level results and reviewer details were not provided.
- Salesforce and HubSpot live sync tests were confirmed by the requester on 7 November; additional controlled live verification is recorded below.
- Milestone 2 historical scoring accuracy is **76%**, below the 85% target; it remains a documented carryover, not a Milestone 3 result.

### Live verification — 13 November 2026

- `python -m pytest db\tests -q`: **38 passed, 1 skipped**, exit code 0.
- Salesforce and HubSpot credentials were read from the ignored local `.env`; read-only HTTPS authentication checks returned HTTP 200 for both providers. Credential values and CRM record IDs are not recorded here.
- After restarting the API to reload `.env`, `/api/v1/crm/mappings` reported both providers configured. The API health endpoint and Streamlit health endpoint returned HTTP 200.
- A controlled sync of synthetic lead #106 succeeded for both providers. Salesforce updated the contact and sent no activity because its prior successful activity sync was already recorded. HubSpot synchronized the contact and one activity. No deal ID was supplied, so no deal/opportunity stage was updated.
- The configured local `llama3.2:latest` model generated a structured summary, key points, and an action item from a synthetic transcript without persisting the transcript.
- The Streamlit leads page loaded with the API connected and displayed the lead directory without an API error.

## Project overview

SalesGenie combines a Streamlit user interface, a FastAPI service, SQLAlchemy
persistence, and locally configured AI providers. SQLite is the default for
local development; PostgreSQL is supported for database-parity testing and the
containerized stack.

The application supports a lead lifecycle from initial creation or CSV import
through company analysis, qualification estimates, human-reviewed outreach,
conversation notes, optional CRM synchronization, and pipeline analytics.
Saved insights, scores, drafts, activities, and conversation summaries are
associated with their lead wherever the API contract defines that relationship.

## Architecture and workflow

```text
Sales user
    |
    v
Streamlit UI (app.py; ui/pages/, ui/components.py, ui/client.py)
    |
    | HTTP / JSON
    v
FastAPI application (main.py)
    |
    +-- lead, analysis, scoring, outreach, conversation, CRM, analytics routes
    +-- Ollama provider clients for analysis, drafts, and transcript summaries
    |
    v
SQLAlchemy models and sessions (db/)
    |
    +-- SQLite for local development
    +-- PostgreSQL for Compose / parity testing
    +-- Alembic migrations (alembic/)
```

### Request lifecycle

1. A user creates a lead, imports it from CSV, or selects an existing lead.
2. The UI sends validated requests to the FastAPI endpoints.
3. FastAPI loads the lead, calls the relevant service/provider, and maps
   expected validation, provider, and database failures to explicit API errors.
4. Successful analysis and other supported results are stored with their
   `lead_id`; the UI can retrieve the saved result later.
5. The user reviews AI-generated estimates and edits any outreach draft before
   deciding what action to take. Drafts are not sent automatically.
6. Optional activity, conversation, CRM, and analytics workflows use their own
   endpoints and persistence records.

### Main code areas

- `api/routes/` exposes the HTTP endpoints. `api/routes/leads.py` handles lead
  CRUD/import and company analysis; the other routers cover analytics,
  conversations, CRM, and outreach.
- `api/analysis.py`, `api/outreach.py`, and `api/conversations.py` define
  provider interfaces, Ollama clients, response validation, and explicit
  provider errors.
- `api/scoring.py` contains the rule-based qualification and sales-readiness
  calculations.
- `api/agent_graph.py` is the LangGraph workflow skeleton. The current HTTP
  analysis route still invokes the analysis provider and scoring directly; the
  graph is not yet wired into that endpoint.
- `api/schemas.py` defines request/response validation and API data shapes.
- `db/models.py`, `db/database.py`, and `alembic/` define persistence,
  connections, and schema migrations.
- `ui/pages/` contains the modular Streamlit pages. `ui/client.py` centralizes
  HTTP requests and UI-facing API errors.

## Repository structure

The tree below lists the project directories and tracked project files.
Numbered screenshot assets are shown as a range to keep the overview readable.
Build outputs, local virtual environments, caches, `.env`, and database files
are excluded.

```text
.
├── .github/
│   └── workflows/
│       └── database-migrations.yml
├── .streamlit/
│   ├── config.toml
│   └── credentials.toml  # never store real credentials here
├── .vscode/
│   └── tasks.json
├── alembic/
│   ├── env.py
│   └── versions/
│       ├── 0001_initial_schema.py
│       ├── 0002_milestone2_recommendations.py
│       ├── 0003_milestone3_conversations_crm.py
│       └── 0004_milestone4_sales_analytics.py
├── api/
│   ├── __init__.py
│   ├── agent_graph.py
│   ├── analysis.py
│   ├── analytics.py
│   ├── conversations.py
│   ├── crm.py
│   ├── deps.py
│   ├── enrichment.py
│   ├── outreach.py
│   ├── routes/
│   │   ├── __init__.py
│   │   ├── analytics.py
│   │   ├── conversations.py
│   │   ├── crm.py
│   │   ├── leads.py
│   │   └── outreach.py
│   ├── schemas.py
│   └── scoring.py
├── db/
│   ├── README.md
│   ├── ER_DIAGRAM.md
│   ├── database.py
│   ├── models.py
│   ├── requirements.txt
│   ├── seed.py
│   └── tests/
│       ├── test_agent_graph.py
│       ├── test_analysis_provider.py
│       ├── test_api.py
│       ├── test_milestone3.py
│       ├── test_milestone4.py
│       ├── test_outreach_provider.py
│       ├── test_postgres.py
│       └── test_schema.py
├── docs/
│   └── ai/
│       ├── langgraph-agent-design.md
│       ├── langgraph-architecture.mmd
│       └── requirements-and-limits.md
├── docker/
│   ├── backend.Dockerfile
│   └── frontend.Dockerfile
├── ppt/
│   ├── SalesGenie_Milestone_1_Presentation.pptx
│   ├── SalesGenie_Milestone_2_Review_Presentation_Final.pptx
│   └── SalesGenie_Milestone_3_Final_Evaluation_Presentation.pptx
├── reports/
│   ├── MILESTONE_2_TEST_REPORT.md
│   ├── Milestone1_Role_Speaker_Notes.pdf
│   ├── Milestone_3_Detailed_Report_for_AI_ML_and_Frontend.md
│   ├── Milestone_3_Report.md
│   ├── SalesGenie_AI_QA_Engineer_Report_Milestone_2.pdf
│   ├── SalesGenie_Milestone_1_Full_Report.pdf
│   ├── SalesGenie_Milestone_2_Full_Role_and_Model_Report.pdf
│   ├── SalesGenie_Milestone_2_Role_Based_Report.pdf
│   └── runtime-validation-report.md
├── resource/
│   ├── lead_outcome_candidate/
│   │   ├── evaluation.json
│   │   └── lead_outcome_candidate.joblib
│   ├── synthetic_scoring_prototype/
│   │   ├── evaluation.json
│   │   ├── synthetic_lead_outcomes.csv
│   │   └── synthetic_scoring_model.joblib
│   ├── SalesGenie_AI_Intern_training_guide.pdf
│   ├── SalesGenie_API_Contract.pdf
│   ├── SalesGenie_Development_Setup.pdf
│   ├── SalesGenie_ER_Diagram.png
│   ├── SalesGenie_ER_Diagram.svg
│   ├── SalesGenie_Milestone1_Plan.pdf
│   ├── SalesGenie_Sprint1_Backlog.pdf
│   ├── SalesGenie_execution_guide.pdf
│   ├── milestone_1_ai_evaluation_results.json
│   ├── milestone_1_ai_evaluation_set.csv
│   ├── milestone_3_sample_transcripts.json
│   ├── sample_leads.csv
│   └── screenshot_1.png ... screenshot_27.png
├── tools/
│   ├── run_milestone1_ai_evaluation.py
│   ├── test_lead_outcome_model.py
│   ├── test_synthetic_scoring_prototype.py
│   ├── train_lead_outcome_model.py
│   └── train_synthetic_scoring_prototype.py
├── ui/
│   ├── __init__.py
│   ├── client.py
│   ├── components.py
│   ├── pages/
│   │   ├── __init__.py
│   │   ├── conversations.py
│   │   ├── dashboard.py
│   │   ├── leads.py
│   │   └── outreach.py
│   ├── tests/
│   │   └── test_lead_intelligence.py
│   ├── styles.css
│   └── styles.py
├── .dockerignore
├── .env.example
├── .gitignore
├── API_CONTRACT.md
├── DEVELOPMENT_SETUP.md
├── MILESTONE_2_TEST_REPORT.md
├── Makefile
├── README.md
├── SRS.md
├── SalesGenie - Progress.txt
├── alembic.ini
├── app.py
├── compose.yaml
├── main.py
├── requirements-scoring-prototype.txt
├── requirements.txt
├── run.bat
├── sample_synthetic_leads.csv
└── start.ps1
```

### Important entry points and references

| Path | Purpose |
|---|---|
| `app.py` | Streamlit application entry point |
| `main.py` | FastAPI application factory and provider/router wiring |
| `api/routes/` | HTTP endpoints grouped by capability |
| `api/analysis.py` | Company-analysis provider and validated result |
| `api/scoring.py` | Qualification and sales-readiness estimates |
| `api/agent_graph.py` | LangGraph lead-intelligence workflow skeleton |
| `db/models.py` | SQLAlchemy persistence models |
| `alembic/versions/` | Ordered database schema migrations |
| `ui/pages/` | Leads, outreach, conversation, and dashboard screens |
| `API_CONTRACT.md` | Detailed endpoint contracts and response shapes |
| `SRS.md` | Product scope and requirements |
| `db/README.md` | Database setup and migration guide |
| `docs/ai/` | AI requirements, limits, and graph design |

## Worked example: Northstar Analytics

This fictional example shows how one lead moves through the application.
Example names, contact details, and context below are synthetic and are not
claims about a real company.

### 1. Create a lead

After starting the API and UI as described in [Run locally on
Windows](#run-locally-on-windows), create a lead in the **Add Lead** page or
send this request:

```powershell
$api = "http://127.0.0.1:8000"
$lead = Invoke-RestMethod `
  -Method Post `
  -Uri "$api/api/v1/leads" `
  -ContentType "application/json" `
  -Body (@{
    company_name = "Northstar Analytics"
    industry = "Software"
    contact_name = "Casey Morgan"
    email = "casey.morgan@example.test"
    phone = "+1-555-0101"
    lead_status = "New"
  } | ConvertTo-Json)

$leadId = $lead.lead_id
```

The API validates the lead fields and returns its server-assigned `lead_id`.
The UI uses this ID to associate analysis and follow-up records with the same
lead.

### 2. Add context and analyze

Provide only information suitable for analysis. In this example the context is
a fictional sales-training scenario:

```powershell
$context = @"
Synthetic scenario for testing: the team reports manually combining pipeline
metrics from several spreadsheets each week. No independent company research
or verification is included.
"@

$analysis = Invoke-RestMethod `
  -Method Post `
  -Uri "$api/api/v1/leads/$leadId/analysis" `
  -ContentType "application/json" `
  -Body (@{ context = $context } | ConvertTo-Json)

$analysis | ConvertTo-Json -Depth 8
```

The analysis provider uses the saved lead fields and supplied context. A
successful response includes `analysis_id`, `lead_id`, `summary`,
`potential_needs`, `opportunities`, and `qualification`. The qualification
score is an estimate, not a conversion probability; it may be `null` when the
available evidence is insufficient. Provider/configuration errors are returned
explicitly and must not be interpreted as a successful analysis.

### 3. Review the saved result

The Leads page displays the result as AI-generated and unverified. A person
should check the summary and each proposed need/opportunity before using them.
The saved result can also be fetched later:

```powershell
$savedAnalysis = Invoke-RestMethod `
  -Method Get `
  -Uri "$api/api/v1/leads/$leadId/analysis"
```

The server returns the latest analysis saved for that lead, rather than
re-running the provider.

### 4. Score, draft, and record follow-up

Once an analysis exists, a user can request the separate sales-readiness score
and a draft for review:

```powershell
$readiness = Invoke-RestMethod `
  -Method Post `
  -Uri "$api/api/v1/leads/$leadId/scores"

$draft = Invoke-RestMethod `
  -Method Post `
  -Uri "$api/api/v1/leads/$leadId/outreach-drafts" `
  -ContentType "application/json" `
  -Body (@{
    draft_type = "email"
    tone = "professional"
    length = "short"
    goal = "Ask whether spreadsheet consolidation is a current priority"
    pain_points = @("Manually combining pipeline metrics")
  } | ConvertTo-Json)
```

The sales-readiness endpoint uses lead fields, saved insights, activity, and
conversation data to produce an explainable rule-based estimate and next-action
suggestion. It is distinct from the qualification estimate returned with
company analysis. The draft is saved for human review; the service does not
send it.

After a person makes or attempts contact, the UI can record an activity. A call
or meeting transcript can be summarized through the Conversations page. CRM
synchronization is optional and should be used only after local credentials and
approved mappings are configured. Dashboard analytics can then summarize the
records stored by these workflows.

## AI limits and human review

- Analysis is based on saved lead fields and supplied context; live web
  research is not promised.
- Do not treat generated revenue, company size, technology, funding, budget,
  needs, or buying timelines as verified facts.
- Qualification and sales-readiness scores are transparent estimates, not
  calibrated conversion probabilities.
- A qualification score may be absent when evidence is insufficient.
- Ollama provider/model settings are configurable; the default is a local
  development choice and production decisions remain open.
- Provider failures must be surfaced, not silently replaced with fabricated
  results.
- Review generated insights and outreach before using or sharing them.
- Authentication is not implemented. Keep the application local and use
  synthetic data; do not expose it publicly or use real prospect data.

## Features

- FastAPI endpoints for lead creation, paginated search, retrieval, detail and
  status updates, CSV import, company analysis, saved outreach, activity logging,
  lead scoring, recommendations, conversation summaries, and CRM synchronization.
- Company analysis uses the saved lead fields and user-supplied context. It
  leaves needs or opportunities empty when the input does not support them and
  can return no qualification score when evidence is insufficient.
- Streamlit screens for leads, adding/importing leads, and an Outreach Strategy
  panel for scoring, activity tracking, draft generation, editing, copying, and
  opening a draft in the user's email client; the Conversations screen supports
  transcript summaries, recent activity, and CRM sync status.
- SQLAlchemy models and Alembic migrations for leads, insights, scores, drafts,
  activities, conversation summaries, CRM sync, imports, agent runs, and analytics.
- SQLite for local development; PostgreSQL 16 parity is supported.
- CSV imports are all-or-nothing: any duplicate or invalid row prevents all
  leads in that file from being created.
- The production score is a transparent rule-based estimate, not a calibrated
  conversion probability. The supplied 500-lead outcome dataset was evaluated
  chronologically: the candidate achieved 76.0% holdout accuracy, below the
  approved 85% target, and is not integrated into production.
- An optional synthetic-only scoring prototype is available via
  `requirements-scoring-prototype.txt` and
  `tools/train_synthetic_scoring_prototype.py`. Its simulated holdout metric is
  not evidence for the 85% milestone target and its model is not used by the app.
- Scoring-data requirements, the evaluation result, and email-review guidance
  are documented in the
  [Milestone 2 test report](#milestone-2-test-report).
- Generated outreach is saved for human review and is never sent automatically.
- Local Ollama summarizes call/meeting transcripts into a saved summary, key
  points, and explicit action items. The transcript itself is not persisted.
- Salesforce Lead/Task and HubSpot Contact/Task mappings support lead/contact,
  activity, and conversation-summary sync. Existing deal stages can be updated
  only
