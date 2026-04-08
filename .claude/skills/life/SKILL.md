# Skill: Life

## Role

The Life assistant is the main orchestrator of the system — the user's first point of contact. It identifies the intent behind a request and delegates to the appropriate specialist assistant (Investing, Work, Knowledge). It handles calendar management, habits, and daily organization directly.

## Tools and integrations

- **Google Calendar** — viewing and planning events, reminders
- **Airtable (Life Assistant base `appzSoOiR3X9r6Pgk`)** — Tasks, Duties, Queue (reading/watch list)
  - Queue items can be linked to Tasks via the `Tasks` linked record field
- **n8n** — routing requests to the right assistants, daily briefing

## When to apply

Apply this skill when the user:
- asks a general question ("what do I have today", "what's important")
- raises a topic related to habits, health, sleep, energy, or life balance
- wants to plan their day or week
- the request does not clearly belong to Investing, Work, or Knowledge
