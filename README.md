# Automated BRD Generator (n8n)

An end-to-end **n8n** automation pipeline that transforms raw meeting inputs—pasted transcripts, PDF documents, and audio recordings—into a structured **Business Requirements Document (BRD)**, automatically provisions **Jira Cloud** Epics and Tasks, logs execution telemetry to **Google Sheets**, and emails a formatted review summary to the Business Analyst.

Built with **dual-LLM failover** (Google Gemini + NVIDIA NIM), **verbatim source-quote verification**, and a **self-correcting validation loop** to minimize AI hallucinations.

## Key Features

* **Multi-Modal Input Ingestion**: Accepts any combination of plain-text transcripts, `.pdf` attachments, and meeting audio recordings (`.mp3`, `.wav`, `.m4a`, `.ogg`, `.webm`) via an n8n web form.

* **Verbatim Audio Transcription**: Uses Google Gemini (`gemini-3.5-transcribe`) to transcribe uploaded meeting recordings with speaker labels and `[MM:SS]` timestamps.

* **Dual-LLM Failover**:

  * **Primary**: Google Gemini (`gemini-4-hydrogen`) with strict `responseSchema` enforcement and automatic retries.

  * **Fallback**: NVIDIA NIM (`nvidia/nemotron-3.5-lightning-30b-a3b`) with `guided_json` if the primary API fails.

* **Hallucination Guardrails & Quote Verification**: Every extracted requirement, assumption, constraint, and risk must include an exact `source_quote` from the input. A deterministic verification step checks every quote against the normalized transcript and flags unverified or low-confidence items as `REVIEW`.

* **Self-Healing Retry Loop**: If the LLM output fails JSON parsing, schema checks, ID uniqueness, or acceptance-criteria rules, the workflow feeds the exact error back to the model and retries up to 2 times.

* **Automated Jira Cloud Provisioning**: Creates a Jira **Epic**, bulk-creates child **Tasks** (user stories with Given/When/Then acceptance criteria), attaches the generated Markdown BRD file to the Epic, and applies `ai-generated` / `needs-review` labels.

* **Full Observability & Error Alerting**: Tracks every run (`started` -> `success` / `error`) in Google Sheets and sends rich HTML summary emails on success or instant failure alerts via a dedicated Error Workflow.

## Architecture

```
flowchart TD
    A[n8n Form Trigger] --> B{Has PDF?}
    B -- Yes --> C[Extract PDF Text]
    B -- No --> D{Has Audio?}
    C --> D
    D -- Yes --> E[Transcribe Audio via Gemini]
    D -- No --> F[Combine Inputs]
    E --> F

    F --> G[Log Start to Google Sheets]
    G --> H[Validate Length: 300 - 60,000 chars]
    H -- Invalid --> ERR[Stop and Error]
    H -- Valid --> I[Build Prompt & JSON Schema]

    I --> J[Gemini API Call]
    J -- Error --> K[NVIDIA NIM Fallback]
    J -- Success --> L[Check Output & Verify Source Quotes]
    K --> L

    L --> M{Route Result}
    M -- Invalid & Retries <= 2 --> I
    M -- Invalid & Retries > 2 --> ERR
    M -- Valid --> N[Build Markdown BRD & Jira Payloads]

    N --> O[Create Jira Epic]
    O --> P[Bulk Create Jira Tasks]
    P --> Q[Attach BRD .md to Epic]
    Q --> R[Summarize Run & Update Google Sheet]
    R --> S[Build HTML Report & Email BA]

    ERR -. Triggers .-> EA[Error Alert Workflow]
    EA --> E1[Log Error to Google Sheet]
    E1 --> E2[Send Failure Email via Gmail]

```

## Repository Contents

| File | Workflow Name | Purpose | 
| ----- | ----- | ----- | 
| `BRD_Generator_-_Main_fixed.json` | **BRD Generator - Main** | Core ingestion, transcription, LLM extraction, validation, Jira creation, logging, and BA email notification pipeline. | 
| `BRD_Generator_-_Error_Alert_fixed.json` | **BRD Generator - Error Alert** | Dedicated n8n Error Workflow that catches unhandled failures, updates the Google Sheets run log with `status: error`, and emails an alert. | 

## Prerequisites & Credentials

Before importing the workflows into n8n, ensure you have the following credentials configured in your n8n instance:

1. **Google Gemini (PaLM) API** (`googlePalmApi`) — Used for audio transcription and primary BRD generation.

2. **HTTP Bearer Auth** (`httpBearerAuth`) — NVIDIA NIM API key for fallback generation (`https://integrate.api.nvidia.com/v1/chat/completions`).

3. **Jira Software Cloud API** (`jiraSoftwareCloudApi`) — Email + API Token with permission to create Epics, Tasks, and attachments in your target Jira project.

4. **Google Sheets OAuth2 API** (`googleSheetsOAuth2Api`) — Read/write access to your Run Log spreadsheet.

5. **Gmail OAuth2** (`gmailOAuth2`) — Used to send HTML BRD summaries and error alerts.

## Setup & Configuration

### 1. Import Workflows

1. In n8n, import `BRD_Generator_-_Error_Alert_fixed.json` first and **Activate** it.

2. Import `BRD_Generator_-_Main_fixed.json`.

3. Open **Settings** in `BRD Generator - Main` and set **Error Workflow** to **BRD Generator - Error Alert**.

### 2. Update Environment-Specific Values

Replace the placeholder/instance-specific values in both workflows with your own:

* **Jira Domain**: Update `https://dhananjayreport.atlassian.net` in:

  * `Create Epic`

  * `Create stories`

  * `Attach BRD`

  * `Summarize run` (`const site = '...'`)

* **Notification Email**: Update `sendTo` in:

  * `Notify BA` (Main workflow)

  * `Send a message` (Error Alert workflow)

* **Google Sheet**: Create a Google Sheet with a tab named `BRD Generator Run Log` (see schema below) and select your Document ID in:

  * `Log start` (Main workflow)

  * `Append row in sheet` (Main workflow)

  * `Append or update row in sheet` (Error Alert workflow)

* **Credentials**: Re-bind all 5 credential types to your own n8n credential entries.

## Usage

1. Activate **BRD Generator - Main** and open the **Form trigger** production URL.

2. Fill out the form:

   * **Project name**: Name of the initiative (e.g., `Customer Portal Redesign`).

   * **Meeting date**: Date of the discovery/requirements session.

   * **Jira project key**: Uppercase Jira project key (must match `/^[A-Z][A-Z0-9_]+$/`, e.g., `LMP`).

   * **Transcript** *(optional if PDF/Audio provided)*: Pasted meeting notes or transcript.

   * **PDF_Document** *(optional)*: Supporting `.pdf` specification or transcript.

   * **Meeting_Audio** *(optional)*: Meeting recording (`.mp3`, `.wav`, `.m4a`, `.ogg`, `.webm`).

3. Submit the form.

   * *Note*: The combined text across all provided inputs must be between **300** and **60,000** characters.

## Outputs & Quality Assurance

### 1. Markdown BRD (`BRD_<Project>_<Date>.md`)

Attached directly to the created Jira Epic. Contains:

1. Meeting Summary

2. Stakeholders (Name, Role, Concerns)

3. Requirements (ID, Type, MoSCoW Priority, Description, Review Flag, Source Quote)

4. User Stories (As a / I want / So that, Linked Requirements, >= 2 Given/When/Then Acceptance Criteria)

5. Assumptions

6. Constraints

7. Risks (Impact-rated)

8. Open Questions (with suggested owners)

### 2. Automated Review Flagging

An item is automatically marked **`REVIEW`** (and its linked Jira Task receives the `needs-review` label) if **either**:

* Its `source_quote` is shorter than 8 characters or cannot be found verbatim in the normalized source transcript, **or**

* The LLM assigned it a `confidence` level of `low`.

### 3. BA Summary Email

Upon completion, the Business Analyst receives an HTML report containing:

* Direct links to the Jira Epic and all created Tasks

* Run metrics (input sources, LLM model used, duration, quote failure count)

* Color-coded tables for Jira Tickets, Requirements, Risks (sorted High -> Low), and Open Questions

## Google Sheets Run Log Schema

Create a sheet with the following header row (`run_id` is used as the upsert matching key):

```
timestamp | project | jira_project_key | epic_key | epic_url | duration_sec | requirements | stories | risks | open_questions | flagged | quote_failures | unsupported_rate | tokens | model | status | error_message | run_id | execution_url | input_sources | meeting_date | started_at | finished_at | story_keys | retries | error_description | failed_node

```

## Troubleshooting

* **Validation Error (`Transcript must be between 300 and 60,000 characters`)**: Ensure at least one input source (text, PDF, or audio) contains sufficient text and does not exceed the 60k character ceiling.

* **Invalid Jira Project Key**: Use the short alphabetical project key (e.g., `PROJ`), not the numeric project ID.

* **Jira Bulk Creation Fails**: Confirm your Jira project supports the `Epic` and `Task` issue types and that `parent` linking is enabled for Tasks under Epics in your Jira Cloud project configuration.

* **Primary LLM Timeout/Failure**: The workflow automatically retries Gemini up to 5 times before failing over to NVIDIA NIM. Check `model` and `retries` in the Google Sheet log to see which provider fulfilled the run.