---
already_read: true
date: '2026-02-03'
link: https://blog.modelcontextprotocol.io/posts/2026-01-26-mcp-apps/
read_priority: 0
relevance: 5
source: Alpha Signal
tags:
- Development_tool
type: Content
upload_date: '2026-02-03'
---

https://blog.modelcontextprotocol.io/posts/2026-01-26-mcp-apps/

## Summary

MCP Apps, now live as an official MCP extension, enable tools to return interactive UI components like dashboards, forms, and visualizations directly in conversations. This extension builds on the work of MCP-UI and OpenAI Apps SDK, creating an open standard for UI components in MCP clients.

Key features include:
- **Interactive UIs**: Tools can return rich, interactive interfaces instead of plain text.
- **Use Cases**: Data exploration, configuration wizards, document review, and real-time monitoring.
- **Architecture**: Uses tools with UI metadata and UI resources served via the ui:// scheme.
- **Security**: Sandboxed iframes, pre-declared templates, auditable messages, and user consent.
- **Client Support**: Available in Claude, Goose, Visual Studio Code, and ChatGPT.

The App API allows developers to build new MCP Apps using the @modelcontextprotocol/ext-apps package. The future of agentic UI frameworks includes continued support and development from the community, with MCP-UI and OpenAI Apps SDK pioneering the patterns now standardized by MCP Apps.

Resources for getting started include documentation, quickstart guides, SDKs, and example repositories. Feedback and contributions are encouraged from the community.

## Links

- [MCP Apps Quickstart Guide](https://modelcontextprotocol.github.io/ext-apps/api/documents/Quickstart.html) : Quickstart guide for getting started with MCP Apps, providing initial steps and examples.
- [MCP Apps SDK](https://www.npmjs.com/package/@modelcontextprotocol/ext-apps) : The official SDK for building MCP Apps, available on npm for easy integration into projects.
- [Goose Tutorials on Building MCP Apps](https://block.github.io/goose/docs/tutorials/building-mcp-apps/) : Tutorials on building MCP Apps using Goose, providing practical examples and step-by-step instructions.
- [OpenAI Apps SDK](https://developers.openai.com/apps-sdk/) : The OpenAI Apps SDK, enabling developers to build interactive applications that go beyond text in their interactions with Large Language Models.
- [MCP Apps Examples Repository](https://github.com/modelcontextprotocol/ext-apps/tree/main/examples) : A repository containing various examples of MCP Apps, including 3D visualization, interactive maps, document viewing, real-time dashboards, and music notation.


## Topics

![[topics/Concept/Model Context Protocol MCP]]

![[topics/Concept/JSON RPC]]

![[topics/Concept/Agentic UI Frameworks]]

![[topics/Concept/Sandboxed Iframe]]

![[topics/Concept/MCP Apps]]

![[topics/Concept/OpenAI Apps SDK]]

![[topics/Concept/MCP UI]]