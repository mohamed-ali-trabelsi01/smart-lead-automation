# Smart Lead Automation

**Self-hosted AI-assisted lead intake, classification and follow-up for IT service providers.**

Portfolio project 01 · v1.0 documentation draft · German-language business interface

## Overview

Smart Lead Automation helps a small IT service provider capture, organize and monitor incoming service requests. It combines n8n workflows, a locally running language model, Google Sheets and Gmail. It is designed to reduce manual data entry and make unanswered requests easier to identify, while leaving customer communication and business decisions to humans.

This is a portfolio prototype demonstrated with fictional test data, not a deployed customer system. No measured business savings or production reliability claims are made.

## Features

- German-language service request form with required fields, email format checks, a service allowlist and input length limits.
- Duplicate detection using email, service and message.
- Local AI classification, priority suggestions and short German summaries using Qwen3 1.7B via Ollama.
- JavaScript output validation, business rules and a manual-review fallback when AI output is invalid or unavailable.
- Lead storage in Google Sheets with internal Gmail notifications.
- Daily follow-up reminders for new requests that have remained open for at least 24 hours.
- Manual status tracking using spreadsheet dropdowns and a live dashboard with service and status charts.
- Centralized error notifications for unhandled workflow failures.

No AI-generated customer replies are automatically sent. Lead assignment and separate urgent alerts are outside the project scope.

## Architecture

```mermaid
flowchart TD
    F[German service request form] --> V[Normalize and validate]
    V -->|Invalid| I[Invalid request response]
    V -->|Valid| D[Look up duplicate in Sheets]
    D -->|Duplicate| X[Duplicate response]
    D -->|New| A[Local Ollama / Qwen3]
    A --> P[Validate AI output or use fallback]
    P --> S[(Google Sheets - Leads)]
    S --> M[Internal Gmail notification]
    M --> OK[Success response]
    T[Daily schedule - 09:00 Berlin] --> R[Read NEU leads]
    S -.-> R
    R --> H[Filter age >= 24 hours]
    H --> G[Internal reminder email]
    S --> B[Business dashboard]
    E[Unhandled workflow errors] --> EH[Error handler - Gmail]
```

The main workflow and reminder run independently and share the same spreadsheet. The error handler is configured separately in both workflows. Only AI inference is local: Google Sheets and Gmail are external services and require internet access.

## Technology stack

| Technology | Purpose |
| --- | --- |
| n8n Community Edition | Workflow orchestration and form handling |
| JavaScript | Validation, normalization, AI business rules and fallback |
| Ollama | Local model runtime and HTTP API |
| Qwen3 1.7B | Classification and summarization |
| Google Sheets | Lead storage, status tracking and dashboard |
| Gmail API / OAuth 2.0 | Internal notifications |
| Docker | Local n8n runtime |

## Repository structure

```text
.
├── main-workflow.json        # Lead intake, classification and notifications
├── follow-up-reminder.json   # Scheduled follow-up checks
├── error-handler.json        # Central error notifications
└── README.md                # Setup and project documentation
```

## Getting started

### 1. Prerequisites

- Docker and a working local n8n installation supporting the node versions in the exports.
- Ollama installed on the host machine.
- A Google account, a Google Cloud project, and OAuth credentials for Google Sheets and Gmail. Enable Google Sheets, Google Drive and Gmail APIs as needed for the n8n credentials.

The prototype was developed on an Apple Silicon Mac with 8 GB RAM. Performance depends on available memory, model configuration and request volume.

### 2. Set up the local AI

```bash
ollama pull qwen3:1.7b
ollama list
```

Ensure the Ollama server is running. The main workflow calls `http://host.docker.internal:11434/api/generate` from n8n in Docker Desktop. Adapt the address for other deployment environments. Do not expose the Ollama API publicly.

### 3. Prepare the spreadsheet

Create a Google spreadsheet with a tab called `Leads` (use the first tab or explicitly select it in every Google Sheets node). Put these exact headers in row 1:

```text
name	email	service	message	status	receivedAt	aiCategory	aiPriority	aiSummary	aiStatus
```

Configure a dropdown in `Leads!E2:E` with these values and reject invalid input:

| Status | Meaning |
| --- | --- |
| `NEU` | New request |
| `IN_BEARBEITUNG` | In progress |
| `ERLEDIGT` | Completed |
| `ABGELEHNT` | Rejected |

Keep the timestamp in `receivedAt` as an ISO 8601 date-time with a timezone offset. The main workflow uses raw cell writes to avoid interpreting customer text as formulas.

### 4. Import and configure the workflows

1. Import all three JSON files into separate workflows in n8n using **Import from File**. They are inactive in the public exports.
2. Select your own Google Sheets and Gmail OAuth credentials in the corresponding nodes. Do not share secrets or token files.
3. Replace `YOUR_SPREADSHEET_ID` in both Google Sheets nodes of the main workflow and the Google Sheets node in the reminder. Select the `Leads` tab in each node.
4. Check that the reminder returns all matching `NEU` rows and does not produce an empty item when none match. In the main duplicate lookup, retain the setting that always outputs data when no match is found.
5. Replace `admin@example.com` in all three Gmail nodes with an authorized internal recipient. Use HTML for main/reminder emails and plain text for the error handler.
6. In the main and reminder workflow settings, select the imported error handler as **Error Workflow**. The private workflow ID was intentionally removed from the exports.
7. Verify the timezone is `Europe/Berlin` and the reminder is scheduled daily at 09:00.
8. Test the configured imports with fictional data before publishing the main workflow or reminder. Use the error handler through the workflow error settings; it does not need its own schedule.

Google OAuth apps in testing mode may require periodic reauthorization. Review the OAuth configuration before any long-running deployment.

### 5. Build the dashboard

Create a second sheet named `Dashboard`. Use these formulas (comma separators shown; replace with semicolons if required by the spreadsheet locale):

| Label | Formula |
| --- | --- |
| Anfragen gesamt | `=COUNTA(Leads!A2:A)` |
| Neue Anfragen | `=COUNTIF(Leads!E2:E,"NEU")` |
| In Bearbeitung | `=COUNTIF(Leads!E2:E,"IN_BEARBEITUNG")` |
| Erledigt | `=COUNTIF(Leads!E2:E,"ERLEDIGT")` |
| Abgelehnt | `=COUNTIF(Leads!E2:E,"ABGELEHNT")` |

Create a second table of services (`Webentwicklung`, `KI-Automatisierung`, `Softwareentwicklung`, `Sonstiges`) with a `COUNTIF` formula for each against `Leads!C2:C`. Insert a column chart for the service counts and a doughnut chart for the four status counts (excluding the total). The dashboard is configured in Google Sheets; it is not included in the workflow JSON exports.

## AI behavior

| Category | Suggested priority |
| --- | --- |
| `NEW_PROJECT` | `MEDIUM` |
| `PRICING_INQUIRY` | `LOW` |
| `TECHNICAL_SUPPORT` | `MEDIUM` or `HIGH` |
| `OTHER` | `LOW`, with manual review |

If the output is malformed, the model is unavailable, or certain validation checks fail, the workflow uses a review status. An unavailable or invalid AI response is recorded as `UNCLASSIFIED` with `REVIEW_REQUIRED`. Corrected priorities and `OTHER` categories also require manual review. `PROCESSED` means the implemented checks passed, not that the classification is factually correct. The original customer message is preserved.

## Validation and testing

The original local prototype was manually exercised with fictional data. Tests included valid and invalid requests, duplicate rejection, HTML escaping, spreadsheet formula injection (`=1+1` remained text), rejection of a message exceeding 2,000 characters, AI classification, a simulated missing-model failure, internal notifications, a simulated workflow error, reminder filtering, status changes and dashboard updates.

The public JSON files were checked for importability in n8n. A full end-to-end run of the sanitized imports with newly configured credentials has not yet been completed. No automated test suite or production load test is included.

## Security and limitations

- Keep the n8n editor and Ollama API private. The development n8n port was bound to `127.0.0.1:5678`.
- Input validation and HTML escaping reduce certain risks but do not constitute a complete security audit.
- Prompt injection and AI misclassification remain possible. Human review is required for business decisions.
- Duplicate detection is a lookup-before-insert check, not an atomic database uniqueness guarantee under concurrent requests.
- Leads are stored after the AI request returns or fails; slow inference can delay form completion. Google or Gmail failures can also affect the workflow.
- A request still marked `NEU` may receive a reminder every day after 24 hours. The scheduler requires n8n to be running at the scheduled time. No automatic catch-up is guaranteed.
- Public deployment requires additional safeguards, including HTTPS, request limits, authentication for administration, monitoring, backups and recovery testing. Google Sheets and Gmail are external processors; local AI alone does not establish GDPR compliance.
- No paid AI API is required for the local model. Hardware, hosting, electricity and external services may still incur costs.

## Third-party software and licensing

This project uses independent third-party components. Their licenses apply to the respective components, not automatically to the project's original workflow code.

- [n8n Sustainable Use License](https://docs.n8n.io/sustainable-use-license/) — review the terms for your deployment and commercial use.
- [Qwen3 1.7B](https://huggingface.co/Qwen/Qwen3-1.7B) — upstream model, Apache 2.0. Model weights are not bundled in this repository; the standard model is downloaded separately through Ollama. This project does not claim to have trained or fine-tuned Qwen.
- [Ollama](https://github.com/ollama/ollama) — local model runtime.
- Google services are subject to their own terms and privacy requirements.

The license for the original project code has not yet been selected. Do not assume permission to reuse or redistribute that code until the project owner specifies its terms.

