# Security Operations Agent Workspace — functional prototype

A working, single-file HTML prototype of a Security Operations agent workspace, built from the
"Servicenow Agent Workspace — Design System" Figma file (screens 01–08). It uses sample data only.

## Run it

Open `index.html` in a browser. There is no build step and nothing to install.
Fonts (Lato, Source Sans 3) load from Google Fonts.

## What works

- **Dashboard** with live KPI cards, a "Currently working on" table, an incidents-by-state donut and a closed-incidents bar chart
- **Incident lists** (Critical, Overdue, Open, All, Closed, plus Unassigned and Phishing queues) with search, sorting, paging, bulk assign/close, a preview icon and a preview drawer with editable fields
- **Incident record** with a timeline, a 12-item side menu, an overview (highlights, original phishing email with Accept/Decline), details form, playbook, observables, affected users, similar incidents and related items
- **Playbook** tasks that move the incident through Analysis → Contain → Eradicate → Recover → Review → Closed
- **Observables** actions: enrich with threat intel, mark malicious/benign, block
- **Now AI Assist** (scripted): answers about the queue and the open incident, and acts on it — skill-matched assignment, containment, escalation, report drafting
- Tags, comments, response tasks, new incidents, notifications

Changes are saved in the viewer's own browser (`localStorage`). Use **Reset demo data** in the user menu to start over.

## Notes

The AI assistant is rule-based, not a language model. All names, incidents and indicators are sample data.
