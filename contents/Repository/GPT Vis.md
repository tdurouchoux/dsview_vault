---
already_read: true
date: '2026-12-13'
link: https://gpt-vis.antv.vision/
read_priority: 0
relevance: 4
source: null
tags:
- Data_Visualization
type: Content
upload_date: '2026-12-13'
---

https://gpt-vis.antv.vision/

## Summary

GPT-Vis is an open-source tool that transforms AI-generated data into interactive charts and visualizations, enabling seamless integration with AI assistants and applications.

**Core Features**
- Supports 26 visualization types (statistical charts, relationship graphs, tables, summaries).
- Renders charts in real-time as AI models respond.
- Unified theming system for consistent styling across all visualizations.
- Works with desktop assistants (ChatGPT, Claude, Qwen) and coding agents (Cursor, Claude Code, Gemini CLI).

**Integration**
- Install via Agent Skill (JSON/Syntax) or SDK (JavaScript/TypeScript).
- Compatible with MCP (Model Context Protocol) for streaming data.
- Generate reusable themes (e.g., `theme.json`) for reports.

**Analysis Capabilities**
- 28 built-in analysis features: extremes, ranking, statistical references, thresholds, ranges, and events.
- Example: Annotate charts with contributions (e.g., "East region: 36.2%").

**Workflow**
- Input: Raw data (CSV, JSON) or AI-generated responses.
- Output: Interactive `report.html` with embedded charts/tables (no build step).
- Reuse: Apply themes across projects (e.g., `Default`, `Dark`, `Academic`).

**Technical Details**
- Built on AntV’s G2, G6, and T8 libraries.
- MIT-licensed, open-source (GitHub: [antvis/GPT-Vis](https://github.com/antvis/GPT-Vis)).
- Supports React, Vue, Markdown, and shadcn/ui.

## Links

- [GPT-Vis GitHub Repository](https://github.com/antvis/GPT-Vis) : The main GitHub repository for GPT-Vis, an open-source project by AntV that enables turning AI answers into interactive charts. It includes documentation, examples, and the source code for the project.
- [GPT-Vis Chart Visualization Skill](https://github.com/antvis/GPT-Vis/tree/ai/skills/chart-visualization) : A specific skill for GPT-Vis that allows AI agents to generate and render 26 different types of visualizations (e.g., charts, tables, summaries) directly from AI responses. This is the core functionality highlighted in the provided content.
- [GPT-Vis Release Notes](https://github.com/antvis/GPT-Vis/releases) : Official release notes for GPT-Vis, detailing updates, new features, and bug fixes. This is useful for tracking the project's evolution and understanding its latest capabilities.
- [AVA AI Data Analysis Tool](https://ava.antv.vision/ai/) : AVA is an AI-powered data analysis tool integrated with GPT-Vis. It demonstrates how GPT-Vis can be used to visualize insights from data analysis, such as identifying trends, extremes, and contributions in datasets.


## Topics

![[topics/Concept/Agent Skills]]

![[topics/Library/GPT Vis]]

![[topics/Library/AntV G2]]

![[topics/Library/AntV G6]]

![[topics/Library/AntV T8]]

![[topics/Concept/Theme Configuration]]

![[topics/Dataset/revenue csv]]

![[topics/Dataset/regional sales csv]]