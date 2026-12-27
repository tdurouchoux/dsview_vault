---
date: '2026-01-04'
type: Tool
---

A functionality within MCP that enables servers to handle long-running, interactive operations in the background while the agent (e.g., Claude) continues working. This feature provides a new abstraction for tracking the work performed by an MCP server, allowing clients to query task status (e.g., working, input_required, completed, failed, cancelled), retrieve results, and manage multi-step workflows such as deep research or iterative processes.