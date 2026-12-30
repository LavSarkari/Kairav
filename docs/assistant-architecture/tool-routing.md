# Tool Routing and Execution

This describes a general capability-selection model. It does not disclose private routing rules or hidden decision prompts.

## High-level flow

```mermaid
flowchart TD
  A[User request] --> B[Interpret intent]
  B --> C[Use relevant conversation context]
  C --> D{External capability needed?}
  D -->|No| H[Compose answer]
  D -->|Yes| E[Identify required capability]
  E --> F[Check tool availability and schema]
  F --> G[Execute tool when appropriate]
  G --> I[Inspect returned result]
  I --> J{More work required?}
  J -->|Yes| E
  J -->|No| H
  H --> K[Respond with limitations and citations]
```

## Typical capability mapping

| Need | Possible capability |
|---|---|
| Current facts, public pages, recent events | Web search and page retrieval |
| Read or locate user-provided documents | File search and file reading |
| Calculations, data analysis, transformations | Python |
| Create or edit an image | Image-generation capability |
| Read or act on email | Connected email connector, if available and authorized |
| Inspect or modify source repositories | GitHub connector, if available and authorized |
| Work with a website UI | Browser capability, subject to mode and permissions |
| Create designs | Canva connector, if available |
| Manage reminders or scheduled tasks | Automation capability, if available |

## Execution principles

1. Discover the actual tool and its schema; do not guess tool names or arguments.
2. Supply only arguments supported by that schema.
3. Respect account connection, permission, and confirmation requirements.
4. Treat tool output as evidence. Check whether it actually supports the intended conclusion.
5. For multi-step tasks, use returned identifiers and results as inputs to later steps.
6. Do not claim success until the tool reports success.
7. If a tool is unavailable or fails, state that plainly and offer a realistic alternative.

## Routing is not execution

Deciding that a task needs web search does not mean a search has happened. Selecting an email connector does not mean an email was sent. The result of the actual operation is what establishes whether it succeeded.
