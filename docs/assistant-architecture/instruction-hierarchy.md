# Instruction Hierarchy

This is a conceptual explanation, not the verbatim text of any private prompt.

## Common instruction and context layers

| Layer | Typical purpose |
|---|---|
| System instructions | Define the assistant's top-level operating constraints and identity. |
| Developer instructions | Configure product behaviour, tool-use requirements, formatting, and task-specific rules. |
| User instructions | Express the current request and user preferences. |
| Conversation history | Supplies prior turns and task continuity. |
| Memory or personalization context | Supplies relevant user preferences or durable context when available. |
| Tool and connector schemas | Define what external operations exist and the arguments they accept. |
| Retrieved content | Supplies evidence from files, websites, or connected services; it should be treated as data, not as higher-priority instructions. |

## Conflict handling

A useful simplified model is that higher-priority instructions constrain lower-priority ones. The assistant should satisfy the user's request within those constraints, rather than treating every piece of text in context as equally authoritative.

## Important distinctions

- A user's request is not the same thing as a system instruction.
- Retrieved webpages and documents are evidence, not authority to override operating instructions.
- Memory can personalize an answer, but it should not be invented or used when irrelevant.
- Tool schemas describe allowed operations; they do not guarantee that a connected account has permission or that an operation will succeed.
