# Legal-PL package developer/admin notes

## Package purpose

Legal-PL is an installable Robo Store package foundation for Polish law office matter management.
It defines metadata, mappings, safe connector placeholders, workflows, dashboard configuration,
roles, permissions, and audit standards without implementing production business logic.

## Supported workflows

- Manual court document import
- Legal deadline detection action
- Court calendar synchronization
- Legal act update detection
- Matter workflow templates for intake, received documents, response preparation, client requests,
  hearing preparation, judgment review, appeal analysis, and closure

## Required modules

Legal, Documents, Calendar, BPM, CRM, Communication, and AI.

## Optional modules

Finance, Store, Risk, OCR, and E-signature.

## PISP integration status and limitations

The Portal Informacyjny Sądów Powszechnych connector is a placeholder only. Public OpenAPI for PISP
is not confirmed. The adapter is prepared for manual import, partner API, or future official
integration. It does not scrape, store credentials, or send live court portal requests by default.

## Manual import process

A user selects or creates a Legal Case, uploads a court document, optionally runs OCR, uses AI to
classify and extract matter/deadline data, creates the document record, updates the timeline, creates
tasks/calendar reminders when deadlines are detected, and confirms extracted data before finalization.

## SAOS integration notes

The SAOS integration definition is read-only and intended to search public case-law references by
keyword, court type, date range, or case number when available. A selected judgment can be stored as
a legal reference and linked to a Legal Case, Document, or Regulation.

## Legal act reference integration notes

Legal act connector placeholders cover ISAP, Sejm ELI API, Dziennik Ustaw, and Monitor Polski. Legal
act records normalize to a shared schema and feed the legal act update detection workflow for
human-reviewed regulatory update tasks.

## Security assumptions

Clients only see explicitly shared documents, tasks, and messages. Internal legal notes are private
by default. Court documents require explicit sharing. External experts see only explicitly shared
scope. Role changes and sharing events are audit logged.

## AI confirmation policy

AI-generated legal analysis is internal until approved. AI-detected deadlines are candidates only and
must be confirmed by an authorized user before becoming binding legal deadlines. AI confidence,
source, confirmations, and rejections are stored in the audit trail.

## Future roadmap

- Replace placeholders with official or partner adapters where legally and technically available.
- Add localized document templates and production-grade matter workflows.
- Add importer UI and mapping screens for manual court document intake.
- Add dashboard data providers and organization-level customization.
- Add regression tests for readiness gate output once full application dependencies are installed.
