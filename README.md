# Legal-PL Law Office Package

Legal-PL is the initial Robo Store package skeleton for Polish law office workflows.
It is intentionally limited to installable package metadata and dependency declarations.

## Scope

- Package name: `legal-pl`
- Jurisdiction: Poland (`PL`)
- Categories: `legal`, `polish-law`, `law-office`, `matter-management`
- Version: `0.1.0`
- Status: skeleton / foundation only

## Required modules

- Legal
- Documents
- Calendar
- BPM
- CRM
- Communication
- AI

## Optional modules

- Finance
- Store
- Risk
- OCR
- E-signature

## Polish court matter mappings

The package includes default field definitions and mapping standards for Polish court matters in
`mappings/polish-court-matter-fields.json`. The mapping foundation covers sygnatura akt, court
identity, court division, judge/referendary/clerk references, client and opposing-party references,
representative, matter type, procedural stage, important dates, deadlines, source system, Portal
Informacyjny reference, document source, delivery date, and response deadline.

## PISP connector placeholder

Legal-PL includes a safe adapter-ready placeholder for Portal Informacyjny Sądów Powszechnych
(PISP) under `connectors/pisp/`. It defines a normalized payload schema for future matter-event
imports covering case number, court, division, event details, document details, delivery date,
deadline, source URL, external source ID, and attachment reference.

Public OpenAPI for PISP is not confirmed. This adapter is prepared for manual import, partner API,
or future official integration. The placeholder does not implement scraping, credential storage,
or live external network calls.

## Manual court document import workflow

Legal-PL includes a configurable BPM workflow in `workflows/manual-court-document-import.json`
for semi-automatic court document intake. The workflow lets a user select or create a Legal Case,
upload a court document, run OCR when needed, classify the document with AI, extract matter data
and deadlines, create the document record, update the Legal Case timeline, create tasks and calendar
reminders for detected deadlines, and require user confirmation before finalization.

## Deadline detection and calendar synchronization

Legal-PL includes a reusable deadline detection action in `actions/legal-deadline-detection.json`.
It accepts document text, document type, delivery date, and case context, then returns a candidate
deadline date, deadline type, confidence score, legal basis when detected, suggested task, suggested
responsible person, suggested calendar event, and extraction source. Candidate deadlines always
require user confirmation before becoming binding legal deadlines, and all changes are audit-trail
logged.

The package also includes `workflows/court-calendar-sync.json` to create or update calendar events
for hearings/rozprawy, sessions/posiedzenia, procedural deadlines, document deliveries, internal
preparation deadlines, and client response deadlines. Duplicate events are prevented with a
case-number + event-type + event-date + source-hash composite key.

## SAOS case-law integration

Legal-PL includes `integrations/saos/manifest.json` and `integrations/saos/normalized-result.schema.json`
for the SAOS public case-law API. The integration definition supports judgment search by keyword,
court type, date range, and case number when available, then stores user-selected judgments as
legal references linked to a Legal Case, Document, or Regulation.

## Implementation status

This package does not implement business logic, workflow definitions, document templates,
route handlers, automations, seed data, or production Polish-law controls yet. Those should
be added in future focused Legal-PL packages or follow-up tasks.

## Legal reference library, legal acts, and matter templates

Legal-PL includes `references/legal-reference-library.json` for court judgments, legal acts,
article/provision references, commentary notes, internal legal memos, clause templates,
procedural checklists, and regulation updates. References can be linked to matters, documents,
workflows, and regulations with source attribution, AI summaries, risk/confidence notes, and audit logs.

Legal act placeholders live under `connectors/legal-acts/` for ISAP, Sejm ELI API, Dziennik Ustaw,
and Monitor Polski sources. They share `normalized-legal-act.schema.json` and feed
`workflows/legal-act-update-detection.json` for human-reviewed changed-reference detection.

Initial law-office matter workflow templates live in
`workflows/matter-templates/polish-legal-matter-workflows.json` and cover new court case intake,
court document received, deadline response preparation, client document request, hearing preparation,
judgment received, appeal analysis, and case closure.

## Roles, permissions, audit, and compliance

Legal-PL includes `security/roles-permissions.json` with safe default roles for Managing Partner,
Attorney / Advocate, Legal Counsel, Trainee Lawyer, Paralegal, Secretary, Client, and External Expert.
Default assumptions keep client portal access limited to explicitly shared documents, tasks, and
messages; internal legal notes are private by default; court documents require explicit sharing; and
AI-generated legal analysis stays internal until approved.

Audit standards are defined in `compliance/audit-standards.json` and apply across Legal-PL workflows,
actions, connector placeholders, and integrations. The standards track document uploaders, deadline
confirmers, matter status changes, client document sharing, AI extraction results/confidence, original
sources, confirmation timestamps, and rejected suggestions.

## Dashboard and readiness gate

Legal-PL includes `dashboard/dashboard.json` with initial widgets for new court documents, upcoming
deadlines, hearings, confirmation queues, review queues, client requests, high-risk matters, recent
legal references, and AI suggestions requiring approval.

Run `php bin/console app:legal-pl:readiness-gate` to validate package manifests, required modules,
loadable workflows, mappings, dashboard configuration, connector placeholders, no-scraping defaults,
audit settings, and permission defaults.

Developer/admin documentation is available in `docs/README.md`.
