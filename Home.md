# Personal Health Assistant

A personal-use application that connects to your own MyChart account via **Epic on
FHIR**, pulls your lab results and diagnostic reports, stores them locally, and uses
Claude to summarize them and answer questions — grounded in your real data, never
guessed. Single-user, local-first: your data lives in a database on your own
machine, not a cloud service, and the app never sees your MyChart password.

## Overview

![Lab Results view](screenshots/lab-results.png)

The Lab Results view groups your labs by their real clinical panel (e.g.
"Comprehensive Metabolic Panel," "CBC With Auto Differential") instead of one flat
list, with each test showing an AI-generated summary of the most recent panel up
top and a persistent chat sidebar for asking questions about your own results —
every factual answer is grounded by having Claude query your actual local data
rather than recalled from memory.

## Key features

- **Lab Results** — grouped by clinical panel, latest value + trend vs. prior draw
  per test, out-of-range flagging.
- **Trends** — full history chart for any test, with the reference range overlaid.
- **Reports** — diagnostic reports and clinical notes with AI-generated plain-language
  summaries.
- **AI Summary** — narrative overview of your latest panel: what's out of range,
  what changed significantly, what's worth asking your doctor.
- **Chat** — ask questions about your own results; answers are grounded via
  tool-calling against your local data, with citations to specific values and dates.

## How the Epic / MyChart integration works

MyChart is Epic's patient portal — access goes through Epic's SMART-on-FHIR
patient-access API. This app is a **patient-facing, standalone-launch** SMART app:
you log in directly on your health system's own MyChart page (this app never sees
your password), approve read-only access, and the backend exchanges the resulting
code for an access token via PKCE. See the
[README](https://github.com/Sherif-Y/personal-health-assistant#readme) for the full
OAuth flow, sandbox-vs-production details, and how to register your own Epic app.

## Learn more

- [README](https://github.com/Sherif-Y/personal-health-assistant#readme) — full
  architecture, tech stack, setup instructions, and privacy/security notes.
- `PRD_v2.md` — requirements and system design.
- `IMPLEMENTATION_PLAN.md` — phase-by-phase build log, including real issues hit
  during Epic integration (scope propagation delays, Read-vs-Search scoping, etc.)
  and how they were resolved.
