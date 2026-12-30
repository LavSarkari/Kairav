# Assistant Architecture Notes

This directory documents a practical, public-facing mental model of how an assistant like ChatGPT handles instructions, context, tools, and responses.

**Scope:** These notes are an independently written conceptual guide. They are not official OpenAI documentation, a dump of hidden prompts, or a reconstruction of confidential system/developer text. Exact implementation details can change.

## Documents

- [Instruction hierarchy](instruction-hierarchy.md)
- [Tool routing and execution](tool-routing.md)
- [Tools and connectors](tools-and-connectors.md)
- [Response formatting and UI components](response-and-ui.md)
- [Privacy and instruction boundaries](privacy-and-instruction-boundaries.md)

## Core lifecycle

1. Interpret the user's request and relevant conversation context.
2. Determine whether the answer requires external data, computation, files, or an action.
3. Select an available capability and validate its input requirements.
4. Execute the capability when appropriate.
5. Inspect returned results and distinguish verified facts from assumptions.
6. Compose a response in a suitable format, citing sources where required.
7. Report failures or limitations honestly; never imply an action succeeded without confirmation.
