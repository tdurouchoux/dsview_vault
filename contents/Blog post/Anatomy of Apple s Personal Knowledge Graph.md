---
already_read: true
date: '2026-12-23'
link: https://8rank.ai/game/apple-intelligence-personal-knowledge-graph
read_priority: 0
relevance: 5
source: Data Elixir
tags:
- Large_Language_Model
- Data_Quality
- AI_regulation
type: Content
upload_date: '2026-12-23'
---

https://8rank.ai/game/apple-intelligence-personal-knowledge-graph

## Summary

macOS includes a hidden, always-updated knowledge graph that records who you are, who you know, how you interact, and where you go, all stored locally in plaintext SQLite databases.

**What it is**
- A pair of daemons (`knowledgeconstructiond` and `intelligenceplatformd`) build and maintain the graph.
- Data is stored in `~/Library/IntelligencePlatform/` as 51 SQLite databases, including `graph.db` (triple store) and `ontology.db` (schema).
- The graph models 181 entity classes (e.g., person, place, event, activity) and 278 predicates (relationships like employer, family member, or location).
- Each edge in the graph has a confidence score, timestamp, and source tracking.

**Data sources**
- Aggregates data from Contacts, Calendar, Photos (faces), Messages, Mail, Family Sharing, Health, Screen Time, location history, and app usage.
- Includes behavioral signals: Wi-Fi, Bluetooth, charging, ambient light, and a `ContextualUnderstanding.PhysicalSocial` log (potentially tracking nearby people).
- Captures communication metadata (who, when, app, direction) but not message content.

**Inference methods**
- Uses rule-based copying (e.g., names from Contacts), embedding models (e.g., deduplicating people), and ML classifiers.
- Two XGBoost models (`EntityTagging_Family.mlmodelc` and `EntityTagging_FamilyAndFriends.mlmodelc`) infer family relationships from 144 features (e.g., shared last name, home address, iCloud Family flag, communication patterns, photo co-occurrence).
- Photos analyzes face clusters to infer relationships (partner, parent, child) based on co-occurrence in trips/holidays.
- Apple’s on-device LLM (if Apple Intelligence is active) suggests names and relationships for unnamed faces using Messages text.

**Key observations**
- The graph retains deleted data in an `expired_stable_graph` table for ~48 hours.
- Relationships are inferred even without explicit user input (e.g., family ties from behavior).
- The system tracks sensitive details: sleep patterns (from quiet hours), workplaces, group memberships, and even installed apps (including password managers).
- Data is protected by TCC Full Disk Access but remains locally queryable by LLMs and other services.

**Tools provided**
- **iKnow**: A local Python dashboard to browse your own graph (read-only, no data leaves the machine).
- Open-source manual for agents to query the databases directly (intended for self-hosted LLMs).

**Privacy implications**
- No official documentation or user-facing controls to inspect/correct inferences.
- Graph includes data about *your contacts* (family, friends, acquaintances) without their consent.
- Potential single point of failure: if compromised, the graph could enable highly targeted attacks (e.g., extortion, social engineering).

## Links

- [iLEAPP Forensics Tool for Apple Intelligence Platform Knowledge Graph](https://github.com/abrignoni/iLEAPP) : A forensics tool designed to read and analyze the Apple Intelligence Platform's knowledge graph on iOS devices, including the graph.db and ontology.db databases. This tool is relevant for understanding how the knowledge graph is structured and accessed on Apple devices.
- [Apple Intelligence Platform Knowledge Graph Blog Post](https://leapps.org/blog-post?post=apple-intelligence-platform-knowledge-graph) : A detailed blog post explaining the Apple Intelligence Platform's knowledge graph, its structure, and its implications for privacy and data collection. This post provides insights into how the graph is built and used on Apple devices.
- [Personal Knowledge Graph Built by Apple: A User's Experience](https://dev.to/niclydon/i-built-a-personal-knowledge-graph-apple-had-already-built-one-on-my-laptop-54l8) : A firsthand account of discovering and analyzing Apple's personal knowledge graph on a user's laptop. This post discusses the user's experience and findings, providing a practical perspective on the graph's functionality and data collection.
- [iKnow: Local Dashboard for Apple's Personal Knowledge Graph](https://github.com/8rank/iKnow) : An open-source local dashboard tool (iKnow) designed to help users inspect and understand their personal knowledge graph on macOS. The tool provides a user-friendly interface to explore the graph.db database and related data without leaving the device.
- [Apple's Research Paper on Knowledge Graph Construction Techniques](https://arxiv.org/pdf/2305.09464) : A research paper published by Apple in 2023 detailing the techniques behind the construction of their personal knowledge graph. This paper provides technical insights into the methods used for graph construction and data inference.


## Topics

![[topics/Platform/macOS]]

![[topics/Platform/iOS]]

![[topics/Model/CoreML]]

![[topics/Tool/iKnow]]

![[topics/Dataset/graph db]]

![[topics/Dataset/ontology db]]

![[topics/Model/EntityTagging_Family mlmodelc]]

![[topics/Library/SQLite]]

![[topics/Model/XGBoost]]

![[topics/Concept/Knowledge Graph]]