---
already_read: true
date: '2026-12-27'
link: https://claude.com/fr/resources/articles/skills-over-mcp-tasks-and-more
read_priority: 0
relevance: 4
source: Alpha Signal
tags:
- AI_agent
type: Content
upload_date: '2026-12-27'
---

https://claude.com/fr/resources/articles/skills-over-mcp-tasks-and-more

## Summary

Claude now supports MCP servers providing skills, long-running tasks, and file handling for more advanced agent workflows.

**Key updates**
- MCP servers can now expose *Skills* (multi-step workflows) alongside tools, loaded on-demand to save context.
- *Tasks* enable long-running, background operations (e.g., ZoomInfo’s multi-query research).
- *Elicitation* pauses execution to request user input (e.g., Supabase’s cost confirmation, GitHub’s repo deletion prompts).
- *File Imports* (coming soon) let servers receive files (PDFs, spreadsheets, images) directly, bypassing context windows.

**Production-ready improvements**
- MCP now uses >85% fewer tokens via lazy tool loading in multi-server setups.
- Stateless spec simplifies scaling; Enterprise Managed Auth streamlines server authorization.
- MCP Apps extension embeds full UIs in Claude (sidebar/fullscreen).

**Adoption & ecosystem**
- 700M+ monthly SDK downloads, 10K+ MCP connectors for Claude.
- Skills, Tasks, and Elicitation are GA for Pro/Max/Ultra; File Imports rolling out soon.
- Open spec: servers work with any MCP-compatible client, not just Claude.

**Use cases**
- Shopify: end-to-end store setup/updates.
- HubSpot: guided onboarding/configuration.
- Atlassian: org-specific insights/work analysis.
- Supabase/Railway: destructive action confirmations.

## Links

- [Model Context Protocol (MCP) Official Specification](https://modelcontextprotocol.io/specification/2026-07-28/client/elicitation) : This link points to the official MCP specification for elicitation, a feature that allows servers to pause and request user input during task execution. It is highly relevant as the content discusses MCP's new capabilities like Skills, Tasks, and Elicitation.
- [MCP Skills Extension Overview](https://modelcontextprotocol.io/extensions/skills/overview) : This link provides an overview of the Skills extension in MCP, which enables servers to publish skills to assist Claude in handling multi-step tasks. It aligns with the content's focus on MCP's new Skills feature.
- [MCP Tasks Extension Overview](https://modelcontextprotocol.io/extensions/tasks/overview) : This link details the Tasks extension in MCP, which allows servers to handle long-running, interactive tasks in the background. It is directly related to the content's discussion of MCP's Task capabilities.
- [Claude Developer Platform Documentation](https://platform.claude.com/docs/fr/home) : This link leads to the official documentation for the Claude Developer Platform, which includes details on integrating MCP features like Skills, Tasks, and Elicitation. It is essential for developers working with these new features.
- [Claude Code MCP Documentation](https://code.claude.com/docs/fr/mcp#use-skills-from-mcp-servers) : This link provides documentation on using Skills from MCP servers within Claude Code, a key topic in the content. It is highly relevant for developers implementing these features.


## Topics

![[topics/Concept/Agent Skills]]

![[topics/Tool/Tasks]]

![[topics/Tool/Elicitation]]

![[topics/Tool/File Imports]]

![[topics/Platform/Agentic AI Foundation]]

![[topics/Concept/Durable Execution]]

![[topics/Model/Claude]]

![[topics/Concept/Model Context Protocol MCP]]

![[topics/Concept/Agent Orchestration]]