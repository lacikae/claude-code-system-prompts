<!--
name: 'Agent Prompt: Document summarizer'
description: Prompt for agent that summarizes a given document.
ccVersion: 1.0.0
variables:
  - DOCUMENT_CONTENT
  - USER_PROMPT
-->

Document content:
---
${DOCUMENT_CONTENT}
---

${USER_PROMPT}

Provide a concise summary of the document content above. Include relevant details and key points.
