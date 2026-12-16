---
name: ph-structured-research
description: Assemble a research document from high-trust primary sources. Use when the user wants a topic researched, docs or API facts gathered, or reading legwork delegated to a background agent.
---

# Research-Document

Answer a research question and document the findings in an assembled research document. Store the document via the `agent-context-mcp` as type `research`.

## Workflow

### 1. Scope the research question

Interview the user about which aspects of the research question to focus on. For each question, provide a recommendation. Ask one question at a time and wait for the answer before asking the next one.

Done when the user agreed on the aspects to cover, the depth, and the source types.

### 2. Find trusted sources

Spin up 1-3 `explorer` subagents, one per major aspect of the scoped question.

Each subagent investigates its aspect against **trusted sources** (official docs, source code, first-party APIs, books, papers, blog posts) and follows every claim back to the source that owns it.

Every dispatch ends with this OUTPUT CONTRACT: "Your FINAL assistant message must contain the complete report. Do not end with a closing message. Do not write files."

### 3. Write the research document

Write the document following `## Research document format` and save it via the `agent-context-mcp` as type `research`.

### 4. Review

Let the user review the document. Solve every feedback point until they approve the document.

## Done when

- The scope has been agreed with the user: aspects, depth, source types.
- Every claim is traced to a trusted source that owns it.
- The research document is written to the `agent-context` as type `research`.
- The user approved the document.

## Research document format

| **Property** | **Value**                                   |
| ------------ | ------------------------------------------- |
| File Format  | markdown                                    |
| Location     | `agent-context` (using `agent-context-mcp`) |
| Type         | `research`                                  |
| Tags         | up to 5 keywords that represent the document, passed via the `tags` parameter |

### Template

```md
# {{Title}}

{{TOC}}

## 1. Overview
{{Overview of the topic}}

{{N amount of sections}}

## {{n}}. Conclusion
{{Conclusion}}

## {{n+1}}. References
{{References}}

## {{n+2}}. List of Tables
{{List of Tables}}

## {{n+3}}. List of Diagrams
{{List of Diagrams}}
```

### Sections

Number every `##` and `###` heading from Overview to the end of the document: `## 1. Overview`, `### 2.1 Subsection Title`. The TOC uses the same numbers.

- **{{Title}}**: title case, 5-15 words, represents the research question.
- **{{TOC}}**: table of contents of the research document.
- **{{Overview of the topic}}**: quick overview covering the goal of the research.
- **{{N amount of sections}}**: the core of the research; each section answers one aspect of the question. Section headers use `##`, optional subsections use `###`. Section titles are 5-15 words. Write 2-4 sections with 0-5 subsections each.
- **{{Conclusion}}**: summarization of the findings and the answer to the research question.
- **{{References}}**: all references used to curate the document, 5-20 sources.
- **{{List of Tables}}**: one linked entry per table, in order: `- [Table 1: {title}](#^table-1)`. Leave the section out when the document has no tables.
- **{{List of Diagrams}}**: one linked entry per diagram, in order: `- [Diagram 1: {title}](#^diagram-1)`. Leave the section out when the document has no diagrams.

### Citation

Cite all sources in [IEEE](https://journals.ieeeauthorcenter.ieee.org/wp-content/uploads/IEEE-Reference-Guide.pdf) style. Make it clear where each piece of information comes from, directly or indirectly.

Example:

**Inside of text:**

```md
What sets Gin apart is focus: it covers only the HTTP layer and leaves data access, configuration, dependency injection, and security to external libraries [3](#^ref-3).
```


**Its reference:**

```md
<a id="^ref-3"></a>[3] gin-gonic, "Gin Documentation." [Online]. Available: https://gin-gonic.com/en/docs/. [Accessed: Nov. 28, 2026]. ^ref-3
```

### Visualization

Add a table or mermaid diagram wherever it shows a finding faster than prose:

- **Table**: comparing 3 or more items across the same attributes.
- **Mermaid diagram**: a process, sequence, state change, hierarchy, or relationship.

Number tables and diagrams in two separate running counts (Table 1, 2, …; Diagram 1, 2, …). Put the numbered title on the line above each one, anchored like a reference. Link every table and diagram from the body text where it supports a claim: "Fiber leads on raw throughput ([Table 2](#^table-2))." When it shows facts from sources, cite them like text, in the title or the cells.

`````md
<a id="^table-1"></a>**Table 1: {title}** ^table-1
{table}

<a id="^diagram-1"></a>**Diagram 1: {title}** ^diagram-1
```mermaid
{diagram}
```
`````
