
# Agent flow

```mermaid
flowchart TD
  U[User: WhatsApp-style web chat] -->|message, resume, feedback| API[Backend API: login, rate limit, input checks]
  API --> T{What did the user send?}
  T -->|feedback| DB[(Database)]
  T -->|question| KB[Search Knowledge Base]
  T -->|resume| R[Read PDF or Word]
  KB --> F{Answer found?}
  F -->|yes| AN[Gemini writes answer]
  F -->|no| NF[Say it is not in the Knowledge Base]
  R --> SK[Extract skills and experience]
  SK --> J[Alumnx MCP job search]
  J --> RR[Dedupe, re-rank, explain fit and missing skills]
  AN --> RE[Reply in chat]
  NF --> RE
  RR --> RE
  RE --> U
  RE -->|history, tokens, cost| DB
  DB --> S[AI sentiment and question category]
  S --> DB
  DB --> D[Admin dashboard]
```
