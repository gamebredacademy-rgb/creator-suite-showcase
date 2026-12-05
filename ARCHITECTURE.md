# Creator Suite: architecture (high level)

One FastAPI service. Agents connect through OAuth and call typed MCP tools. Every call is scoped to one brand project. Output goes through an approval queue before delivery or scheduling.

```mermaid
flowchart LR
    A[Client's AI assistant<br/>any MCP client] -- OAuth 2.0 + PKCE --> B[Creator Suite API<br/>FastAPI]
    H[Client in a browser] --> B
    B --> C[MCP tool registry<br/>35 documented tools]
    C --> D[Brand kit and copy guardrails]
    C --> E[Renderer<br/>images, carousels, reel previews]
    D --> F[(Project database<br/>SQLite)]
    E --> G[Asset store<br/>per-project folders]
    C --> Q[Approval queue and audit log]
    Q --> L[Signed delivery link<br/>download]
    Q --> P[Publish queue + retry worker]
    P -.planned.-> S[Postiz and other schedulers]
    Q --> W[Signed webhooks]
```

Solid lines are in the private source today. The dotted line to the scheduler is the adapter layer; live scheduling for clients is not claimed.

## Key design points
- **Project scoping.** The access token carries a project id. Handlers only read rows for that project. Cross-project ids return 403.
- **Approval gate.** Renders and posts enter the queue as pending. Nothing is delivered or scheduled without the client's approval.
- **Secrets stay server-side.** No voice key is stored; clients pass their own or upload audio.
- **Rate limiting and audit.** Sliding-window limits on the API; every approve, reject and schedule event is logged with actor and channel.

Sources: private product docs, read 6 December 2026.
