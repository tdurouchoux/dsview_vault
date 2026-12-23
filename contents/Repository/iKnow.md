---
already_read: true
date: '2026-12-23'
link: https://github.com/8rank/iKnow
read_priority: 0
relevance: 5
source: Data Elixir
tags:
- Data_Analysis
type: Content
upload_date: '2026-12-23'
---

https://github.com/8rank/iKnow

## Summary

iKnow is a local web app that reveals macOS's hidden personal knowledge graph, showing what data Apple collects about you and how it infers relationships.

**What it does**
- Exposes macOS's undocumented knowledge graph (stored in `~/Library/IntelligencePlatform`).
- Visualizes inferred relationships (contacts, employers, group chats) from Messages, Photos, Calendar, and Contacts.
- Runs entirely locally with no external dependencies or data transmission.

**How it works**
- Single Python script (`server.py`) with no dependencies beyond Python 3.
- Binds to `127.0.0.1` (loopback only) with token-based access control.
- Read-only access to macOS stores (no writes, no logs, no persistence).
- Requires **Full Disk Access** permission to read protected stores.

**Technical details**
- Tested on macOS 26.6.2, 26.7.1, and 27.0.1 (may not work fully on other versions).
- Token generated per session; browser swaps it for a cookie.
- Can optionally read from an extracted copy (`--bundle` flag).
- Includes a manual for AI agents (e.g., Claude Code) to query the graph.

**Limitations**
- Apple changes stores between macOS versions, so some pages may be incomplete.
- Not a sandbox: local programs with terminal/browser access could intercept the token.
- LLM-generated; may contain inaccuracies (Apache 2.0 license).

## Links

- [Apple Intelligence Personal Knowledge Graph Overview](https://8rank.ai/game/apple-intelligence-personal-knowledge-graph) : A write-up explaining Apple's personal knowledge graph, detailing how macOS builds and uses a knowledge graph about the user, including relationships, communications, and inferred data. This provides context for the technical insights and purpose of the iKnow tool.


## Topics

![[topics/Concept/Knowledge Graph]]

![[topics/Library/Python standard library]]

![[topics/Tool/iKnow]]

![[topics/Platform/macOS]]