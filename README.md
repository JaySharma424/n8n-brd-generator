# Meeting Transcript to BRD and User Stories Generator (n8n)

An n8n workflow that turns a meeting transcript into a structured Business Requirements Document (BRD) and Jira user stories. The AI drafts, and the Business Analyst reviews and decides.

<!-- TODO: add a screenshot of the workflow canvas here: docs/workflow-canvas.png -->

## The problem

Business analysts spend hours after every requirements meeting turning raw notes into a BRD and Jira stories. The work is repetitive, and quality varies: requirements get missed, stories lack acceptance criteria, and developers receive unclear tickets.

## What it does

1. A form takes a transcript, project name, meeting date, and Jira project key.
2. The input is validated (length and size).
3. Gemini extracts requirements, stakeholders, assumptions, constraints, risks, open questions, and user stories as structured JSON.
4. A validation step checks the structure and **verifies every source quote against the transcript**. Items with a quote that cannot be found, or with low confidence, are flagged `needs-review`.
5. Invalid output is retried up to 2 times with the error fed back to the model.
6. The workflow builds a Markdown BRD, creates a Jira Epic with child Stories (with Given/When/Then acceptance criteria), and attaches the BRD.
7. Each run is logged to Google Sheets, and the BA gets an email with the Epic link.
8. A separate error workflow emails the BA if any run fails.

## Design decisions

- **Source quotes for traceability.** Every requirement carries a verbatim quote from the transcript. A fabricated requirement cannot produce a real quote, so unsupported items are caught automatically and can be measured.
- **Structured output.** The Gemini call uses a response schema, and a second validation step checks IDs, links between stories and requirements, and acceptance criteria counts.
- **Model fallback.** If the primary model fails (for example, a 503 under high demand), a second model answers. The model that answered is logged on every run.
- **Human in the loop.** Flagged items are labelled in Jira so the BA reviews them first.
- **No automatic retries on Jira create calls**, to avoid duplicate tickets.

## Tech stack

n8n Cloud, Gemini API, Jira Cloud REST API (v2), Google Sheets, Gmail.

## Repository contents

```
workflows/   n8n workflow exports (main workflow and error alert workflow)
prompts/     system prompt and JSON schema used with Gemini
samples/     three fictional sample transcripts
docs/        requirements, evaluation workbook, case study
```

## Setup

1. Import `workflows/brd-generator-main.json` and `workflows/brd-generator-error-alert.json` into n8n.
2. Create credentials: Gemini API key, Jira Software Cloud API (email, API token, site domain), Google Sheets OAuth2, Gmail OAuth2.
3. Replace the placeholders in the workflow: `YOUR-SITE` (Jira site name), `YOUR_SHEET_ID` (run log sheet), the notification email address, and the model IDs in the two Gemini nodes.
4. Create a Jira Software project that has Epic and Story work types. Service desk projects do not.
5. Create a Google Sheet with the run log headers: `timestamp, project, jira_project_key, epic_key, epic_url, duration_sec, requirements, stories, risks, open_questions, flagged, quote_failures, unsupported_rate, tokens, model, status`.
6. In the main workflow settings, set the error workflow to the error alert workflow, then publish both.

## Evaluation

Tested on 3 fictional transcripts in different domains, each with planted traps (corrected values, retracted ideas, chatter, undecided items). Results are scored against a hand-written gold standard.

<!-- TODO: replace with your real numbers after Phase 5. Do not keep placeholder values. -->

| Metric | Target | Result |
|---|---|---|
| Requirement recall vs. gold standard | 85% or higher | TBD |
| Unsupported (hallucinated) requirements | 10% or lower | TBD |
| Stories needing major rewrite | below 30% | TBD |
| Time to draft BRD and Jira stories | 10 minutes or less | TBD |
| Runs within 2 minutes | 100% | TBD |
| Trap tests passed | suggested 80% or higher | TBD |

## Limitations

- Pasted text only. File upload (txt, pdf) and speech-to-text are not implemented.
- A verbatim quote proves the quote exists in the transcript, not that it supports the requirement it is attached to. Recall and precision are therefore scored by hand.
- The Jira epic link uses the `parent` field, which suits team-managed projects. Company-managed projects may need a different field.
- Sample transcripts are fictional. Real meetings are noisier.

## Possible next steps

- File upload and automatic transcription.
- A review step in Jira before stories are created.
- Compare more models on recall and cost.

## Author

Dhananjay Kumar Sharma
