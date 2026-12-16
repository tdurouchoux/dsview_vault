---
already_read: true
date: '2024-11-18'
link: https://simonwillison.net/2024/Nov/7/project-verdad/
read_priority: 2
relevance: 0
source: Data Elixir
tags:
- Natural_Language_Processing
- Development_tool
type: Content
upload_date: '2024-11-18'
---

https://simonwillison.net/2024/Nov/7/project-verdad/

## Summary

The VERDAD project, developed by Public Data Works and journalist Martina Guzmán, aims to track misinformation in Spanish-language radio broadcasts across the USA. The project uses a combination of audio transcription and analysis to identify potential misinformation, which is then reviewed by humans. The technology stack includes Prefect for workflow orchestration, Gemini 1.5 for transcription and misinformation detection, and Whisper for generating timestamps. The project processes around a thousand hours of audio content daily, making it feasible to analyze vast amounts of data that would be impossible to review manually. The prompts used for misinformation detection are complex and have been iterated over multiple months. The project is open to collaboration and is actively seeking conversations with others in the field. The use of new multi-modal LLM tools like Gemini 1.5 Flash has made such projects more affordable and feasible compared to just a year ago.

## Links

- [VERDAD GitHub Repository](https://github.com/PublicDataWorks/verdad/tree/main/prompts) : GitHub repository containing the prompts used by VERDAD for misinformation detection.
- [VERDAD Website](https://verdad.app/) : Official website of the VERDAD project, providing more information and contact details.


## Topics

![[topics/Concept/Prompt Engineering and Optimization]]

![[topics/Model/Whisper]]

![[topics/Tool/Prefect]]

![[topics/Concept/Data Journalism]]

![[topics/Model/Gemini]]