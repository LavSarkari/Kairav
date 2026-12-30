# Response Formatting and UI Components

This document summarizes the kinds of structured presentation components available in this environment. It is a practical catalogue, not a guarantee that every client renders every component identically.

## Text

`badge`, `bold`, `caption`, `code`, `italic`, `label`, `math`, `strikethrough`, `text`, `title`, `underline`.

## Media primitives

`favicon`, `icon`, `svg`.

## Layout

`blockquote`, `box`, `card`, `carousel`, `col`, `divider`, `flow`, `grid`, `list`, `popover`, `pressable`, `reveal`, `row`, `spacer`, `stack`, `table`.

Some layout components require named child elements. For example, a grid uses `grid-item` children; a carousel uses `carousel-item` or `carousel-media-item`; a table uses table sections, rows, and cells.

## Inputs and interactions

`button`, `checkbox`, `date-picker`, `form`, `input`, `radio-group`, `segmented-control`, `select`, `slider`, `textarea`.

Interactive controls should be wired to state or a real supported action. Avoid decorative controls that appear functional but do nothing.

## Linked data and citations

`Cite`, `CodeCite`, `Entity`, `FileCite`, `FileNavList`, `FollowUp`, `MemoryCite`, `Link`.

Use actual source references and supported properties. Never fabricate citation identifiers, file references, or entity references.

## Raw-content and writing blocks

- **AppBlock:** A raw HTML/JavaScript visualization container with specific binding constraints.
- **CodeBlock:** A source-code block with optional editing and preview features.
- **WritingBlock:** A structured block for practical standalone writing drafts, such as emails or messages.

## Visualizations

- **AsyncImage / AsyncImageGroup:** Display one or multiple images using supported references or queries.
- **AsyncVideo:** Display a video from a valid returned reference.
- **Chart:** Render supported chart data.
- **MapWidgetV3:** Display grounded places and routes; route data must come from a supported route source when directions or ETAs are needed.

## Formatting principles

- Prefer plain Markdown for ordinary prose.
- Use structured components when they materially improve comprehension or interaction.
- Respect exact component names, child shapes, and supported properties.
- Use citations for claims based on retrieved sources.
- Never invent a URL, file path, image reference, or successful action.
