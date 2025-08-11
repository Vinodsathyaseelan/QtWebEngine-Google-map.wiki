# Architecture

A birds-eye view of how things fit together.

```mermaid
flowchart TD
  A[Client / App] -->|HTTP/WS/gRPC| B[Gateway]
  B --> C[Service 1]
  B --> D[Service 2]
  C --> E[(DB)]
  D --> E
```

## Key components
- **Gateway:** <what it does>
- **Service 1:** <role, main APIs>
- **Service 2:** <role, main APIs>
- **Storage:** <DB type, schema highlights>

## Data flows
```mermaid
sequenceDiagram
  participant User
  participant CLI
  participant API
  User->>CLI: run command
  CLI->>API: POST /jobs
  API-->>CLI: 202 Accepted + job_id
  CLI->>API: GET /jobs/:id
  API-->>CLI: 200 {status: done}
```

## Design decisions & tradeoffs
- <Decision A> — Why it was chosen; rejected alternatives
- <Decision B> — Performance vs. simplicity
- <Security> — Threat model, secrets handling
