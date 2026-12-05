# Creator Suite and Foundry: giving non-technical people access to build with AI

Public showcase. Written 6 December 2026, Australia/Brisbane. Creator Suite is built through its twelfth milestone on the main branch. Which build is live for clients is still to be confirmed. It is part of ULAi.

Status words used below:

- **Built**: the code exists on the main branch and has its own tests.
- **In progress**: open pull request or partial build.
- **Planned**: written plan or spec only.

## Why I am building this

> "ULAi/Creator Suite and foundries' whole purpose is to empower non-technical people to embrace AI and build, give them access and empower them. It is rooted in my belief AI can revolutionise our abilities and enhance every single human on earth's potential." (Jason, 6 December 2026)

The earlier in-depth why, from my 21 September 2026 notes: this is meant to "give non-technical people the ability to patch in and run a multi-agent workflow." A person tells their own agent to connect. The agent handles the technical part. They should not have to touch the wiring themselves.

Every part of this project is judged against that: does it give a person who is not technical real access to build with AI?

## Who it is for, and the problem

It is for ULAi clients and other non-technical people: a gym owner, a coach, a small business owner. They know AI can help. They do not have the time or the skills to stitch together models, tools, logins and keys.

Three problems from the records:

- A person ends up locked to one assistant or one model. On ULAi and Creator Suite, clients can connect with any agent they want.
- Making content that looks like your brand takes a designer, a scheduler and a lot of copying between tools.
- A first-time client cannot get started without plain instructions. A client test on 7 November found exactly this: the pipeline worked end to end, but a new client could not reliably get in. Those findings are tracked. Whether they are fixed in the current build is for Jason to confirm.

## Foundry, in the records

"Foundry" is Jason's word, and it is in the crew files. In those files:

- **ULAi Foundry** is the agent project-infrastructure layer: the systems and procedures that let several AI agents work on one project without chaos. In scope per Jason, 18 September: spec-driven task definition (SpecKit), agent orchestration (LangGraph), persistent agent memory, an orchestrator, and crew coordination.
- **Creator Suite** is a content product built on top of Foundry. They are kept distinct on purpose.
- A unified Foundry and Creator Suite architecture was decided on 19 September. The original service already had project, task and approval building blocks and an OAuth connection layer. The wider Foundry scope is a design, not a finished product.

## The scope in one table

| Barrier for a non-technical person | What Creator Suite does | Status |
|---|---|---|
| Locked to one assistant | Any agent that speaks MCP can connect, using standard sign-in (OAuth with PKCE and dynamic client registration) | Built |
| "I don't know how to set it up" | A plain-English client quick-start, a browser sign-in, and API keys for automation | Built |
| Content that sounds like me | A brand kit (colours, fonts, voice, guardrails) and caption templates | Built |
| Designing posts | Branded images and carousels, reel storyboards, vertical video previews | Built |
| Nothing goes live by accident | A client approval queue, an audit trail, and a rule that scheduling waits for approval | Built |
| Getting posts out | Scheduling through Postiz, GoHighLevel, Mixpost or a direct YouTube route, with caps and quiet hours | Built. Real-account publishing to confirm. |
| Starting from nothing | A client starter kit that sets up the working files for a client's own agent team | Built as sources. Not published. |
| Email and landing pages | Agent tools for campaigns and pages | Planned |
| Checking my own writing | A brand-voice browser extension | Planned |

## The full feature list

| Feature | What it does for the person | Status |
|---|---|---|
| Agent connection | OAuth 2.0 with PKCE and dynamic client registration, so standard agent apps can connect without a pasted token | Built |
| MCP tool surface | 35 tools an agent can call, scoped to one project at a time | Built |
| Projects and brands | One token is one project. Agents can create and switch projects. | Built |
| Brand kit | Edited by an agent or on a web page | Built |
| Caption templates | Reusable copy with safe placeholders | Built |
| Image and carousel rendering | Four formats and carousels of 2 to 10 slides | Built |
| Stock imagery | A Pexels adapter, with an offline fallback | Built |
| Reel storyboard and preview | Storyboard with per-scene overlays and a local vertical preview render | Built |
| Short-form drafts | Video drafts with duration caps | Built |
| Approval queue and audit trail | Approve or request changes, with a record of who decided | Built |
| Signed delivery links | Finished assets download as PNG or ZIP from a signed link | Built |
| Scheduling adapters | Postiz by default, plus GoHighLevel, Mixpost and YouTube Direct | Built |
| Channel caps and quiet hours | Daily and weekly limits per channel | Built |
| Scheduled publish queue | Retry worker and a dead-letter view for failed posts | Built |
| Calendar export | CSV and ICS, safe against formula injection | Built |
| Signed webhooks | Notifications on approve, reject and schedule, with signature checks and private-address blocking, and a delivery log | Built |
| API keys and rate limits | Keys stored as hashes. Limits return a clear retry message. | Built |
| Analytics summary | Post counts by brand and channel | Built |
| Security work | Security headers, an OWASP-style audit, database backup, a Docker pack | Built |
| Client quick-start | A plain-English guide for ULAi clients and agents | Built |
| Postiz preflight health check | Dry-run smoke test and channel rate guard | In progress |
| Client starter kit | A ready-made working-file system so a client's own agents work the way ours do. Sources written and checked. As of 11 November, not published, with Jason's own read-through still open. | In progress |
| Foundry core | Project, task, approval and handoff building blocks. Some exist in the original service. | In progress |
| Brand-voice browser extension | Checks a client's writing against their brand's banned words, anywhere they type | Planned |
| Email and landing pages | Tools to build and send campaigns and pages | Planned |
| More channels and inbox triage | Beyond Facebook and Instagram, plus one triage view for DMs, comments and reviews | Planned |
| Shopify integration | Product and price events that draft content | Planned |
| FFmpeg roadmap | One brand colour look, every format from one render, audio clean-up, logo end cards | Planned |
| Paid ads | Time-gated until there is real usage data | Planned |
| Foundry full scope | SpecKit, LangGraph orchestration and persistent agent memory as a product | Planned |

## How it works

1. **A person signs up to ULAi** and gets a connection address for Creator Suite.
2. **Their agent connects** with a normal browser sign-in. There is no token to paste. Any agent that speaks MCP can do it.
3. **They set a brand kit**, by asking the agent or on a web page. The agent then writes in their voice.
4. **The agent drafts.** A post, a carousel, a storyboard or a short goes into the approval queue.
5. **The person approves** in the queue. Every decision is recorded.
6. **Only then** can it be scheduled. Postiz is the default, with other routes ready.
7. **Everything stays scoped** to one project. Voice keys are never stored. They are passed per request.

## Tech stack and architecture

- **Service:** Python and FastAPI, with server-rendered pages and SQLite in write-ahead mode. A different database can be swapped in.
- **Connection layer:** OAuth 2.0, PKCE, dynamic client registration, refresh rotation, and an MCP HTTP interface.
- **Rendering:** Pillow for images and carousels, FFmpeg for video previews.
- **Security:** HMAC-signed tokens, a project id carried inside every token, upload checks and a private-address block, hashed API keys, rate limits.
- **Tests and CI:** pytest, an end-to-end web suite and a CI workflow.
- **Deploy:** a Docker pack and a runbook for backup, deploy, smoke test and rollback.

```mermaid
flowchart LR
    A[Client's own agent<br/>any MCP client] -- OAuth and PKCE --> S[Creator Suite service]
    S --> BK[Brand kit and templates]
    S --> R[Render<br/>images, carousels, video preview]
    R --> Q[Approval queue and audit]
    Q -- approved --> SC[Scheduler<br/>Postiz, GoHighLevel, Mixpost, YouTube]
    S --> W[Signed webhooks]
    F[Foundry layer<br/>projects, tasks, approvals] -.-> S
```

## What makes it different

- A client connects the agent they already use. They are not tied to one model.
- Nothing publishes without a person's approval, and each decision is on record.
- Output follows the client's brand kit, not a generic style.
- It is written plainly for non-technical clients, down to a quick-start guide.
- Only open-source components are meant to be built into Creator Suite.
- It grew out of a real working pipeline at a gym, not a blank page.

## Roadmap

1. **Now:** confirm which build is live, then re-run a new-client connection test.
2. **Next:** publish the client starter kit, after the read-through gates close.
3. **Then:** the brand-voice browser extension, and email and landing page tools.
4. **After:** more channels, inbox triage, Shopify.
5. **Later:** the FFmpeg roadmap and paid ads.

The standing rule from October: finish the current minimum product, then widen. Dates are not committed.

## Where Grok fits

- **Today:** I recently moved my building to Cursor cloud agents. Heavy production jobs still run as headless Grok Build on my always-on OmarchyDesktop machine.
- **The constraint:** I have to balance building against running the gym day to day, because of weekly usage limits. Builder credits would let me build faster without that trade-off.
- **Connection:** Creator Suite is an MCP server with standard sign-in, so any MCP-capable agent can connect. Whether Grok connects has not been tested in the records.
- **Proposal:** a Grok-based agent as one of the "any agent" options for ULAi clients, to be tested.

ULAi is my Australian-hosted AI company. It has an OpenAI-compatible API and two models, one for everyday work and one for deeper jobs. DS Bot, a free open-source workspace app, is one way to connect.

Profile: https://github.com/gamebredacademy-rgb
