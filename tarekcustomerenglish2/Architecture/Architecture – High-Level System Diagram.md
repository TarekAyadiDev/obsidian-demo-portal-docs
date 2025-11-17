# Architecture – High-Level System Diagram

Textual overview:

- Demo Portal (Next.js) as the central UI.
- Integrates with:
  - MCP server (case / journey data)
  - JDS API (events & journeys)
  - AI endpoints (summaries, layout generator, analysis)
- User → Portal → API routes → external services → back to UI.
