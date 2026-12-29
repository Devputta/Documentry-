
# Alumnx AI FDE Talent Hunt: project notes

Last updated: 29 December 2026

## Key dates and links

| Item | Deadline | Link |
|---|---|---|
| Architecture form | 2 Jan 2027 | https://forms.gle/6LDgVJLk9NKWiH869 |
| Deliverables form | 3 Jan 2027, 23:59:59 IST | https://forms.gle/qhPwLFgRcu87NuwNA |
| Results | 7 Jan 2027 | |
| Jobs portal (MCP link) | | https://alumnx.com/jobs |

- WhatsApp group: https://chat.whatsapp.com/IqvSblln3sbDHO5sHVXFPJ
- Live sessions: daily, 8:30 to 9 PM IST
- Prizes: top 2 get a paid 2-month internship, 3rd to 5th get referrals, everyone gets a certificate

## What to build

1. WhatsApp-style web chat that answers from the Knowledge Base, says when it doesn't know, keeps history across sessions, and tracks tokens and cost per query and per conversation.
2. PDF/Word resume upload and job recommendations with portal links.
3. Dashboard with question types, sentiment, feedback (Happy, Neutral, Not happy), human vs. AI source, tokens, cost and conversation-level analytics.

## Scoring (100)

| Area | Points |
|---|---|
| Working product on the live link | 30 |
| Answer and job-match quality | 25 |
| Technical decisions | 20 |
| Architecture, video, explanation | 15 |
| Cost and security | 10 |

## Planned architecture

```mermaid
flowchart TD
  U[User: web chat] -->|message, resume, feedback| API[Backend API]
  API --> A[Gemini agent]
  A -->|reply and job links| U
  A --> KB[Knowledge Base answer]
  A --> R[Resume parser]
  A --> J[Job search via Alumnx MCP]
  R -->|skills| J
  J --> RR[Dedupe, re-rank, explain]
  A -->|history, tokens| DB[(Database)]
  DB --> S[AI sentiment and category]
  S --> D[Admin dashboard]
  DB -->|tokens, cost, feedback| D
```

## Tools and why

- Next.js: chat, backend and dashboard in one codebase
- Gemini API: answers, resume analysis, sentiment (the provided credits are for Gemini)
- Supabase: login and database
- Vercel: hosting
- pdf-parse and mammoth: PDF and Word reading
- Alumnx Jobs MCP: `search_jobs_by_resume`, `search_jobs_by_keyword`

Target load: 200 to 300 users per day.

## Rules

- Never use `post_job`.
- Keep API keys and the MCP link in environment variables, never in GitHub or the video.
- Test only with your own or a made-up resume.
- Participation is individual.

## Plan

| Date | Goal |
|---|---|
| 29 Dec | Submit architecture, get MCP link, read Knowledge Base |
| 30 Dec | Chat with saved history, deployed |
| 31 Dec | Resume upload and job ranking |
| 1 Jan | Feedback, sentiment, dashboard |
| 2 Jan | Testing and fixes |
| 3 Jan | README, video, submit early |

## Status

- [x] Architecture diagram made and link tested
- [ ] Architecture form submitted (confirm)
- [ ] API key received
- [ ] MCP link saved privately
- [ ] Chat and history
- [ ] Knowledge Base answers
- [ ] Resume and job matching
- [ ] Feedback and dashboard
- [ ] Token and cost tracking
- [ ] Deployed app and test login
- [ ] GitHub README
- [ ] 2 to 3 minute video
- [ ] Deliverables form submitted

The UI prototype made earlier uses dummy data and is not the working agent.
