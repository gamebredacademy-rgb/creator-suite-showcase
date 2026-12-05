# Creator Suite

Public showcase. The product source stays private. Written 6 December 2026, Australia/Brisbane.

## What it does
Creator Suite lets a client's AI assistant make on-brand social content and hand back a finished file. The assistant connects over MCP (the open tool protocol), signs in with OAuth, and works inside one brand project at a time. It can read a brand kit, write copy inside the brand's guardrails, render images and carousels, and return a download link. Anything it makes goes into an approval queue before it can go out.

It is built so a client can bring any MCP-compatible assistant. It does not depend on one model or one app. DS Bot, a free open-source workspace app, is one way to connect, not the only way.

## Who uses it
ULAi clients. ULAi is my Australian-hosted AI company ([ulai.com.au](https://ulai.com.au)).

## Current stage
- **Proven live (7 November 2026):** one end-to-end post made by an assistant: image, caption, delivery page, download. See PROOF.md.
- **In the private source (3 December 2026):** a newer FastAPI build with 35 documented MCP tools, a brand-kit editor, an approval queue with audit trail, calendar export, rate limiting, signed webhooks, and a scheduled publish queue with a retry worker.
- **Not claimed:** live social scheduling for clients. Postiz is the planned open-source route. No voice-provider key is held on the server.

## Stack
Python, FastAPI, SQLAlchemy over SQLite (WAL), OAuth 2.0 with PKCE and dynamic client registration, MCP over HTTP, Pillow and FFmpeg for rendering, Pexels for stock b-roll, scheduler adapters, Docker, pytest. Source lives in a private repo.

## Why Grok
- I plan and decide in Grok Bot and run heavy builds on my own machines.
- Creator Suite is an MCP server. Better agents connecting to it make the product more useful to a small business.
- The private source has been built with coding agents, including Cursor cloud agents and Grok Build. This showcase does not claim a tested Grok MCP client.
