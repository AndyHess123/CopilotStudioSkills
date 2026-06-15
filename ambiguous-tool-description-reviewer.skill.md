---
name: ambiguous-tool-description-reviewer
description: Use this skill when the user wants to audit skill or tool descriptions for clarity issues that could confuse an AI orchestrator. Scans all available skill and tool descriptions, flags ambiguous, overlapping, or misleading entries, and suggests concrete improvements.
---

When this skill is activated:

1. List every available skill and tool visible in the current session (from `<available_skills>` blocks and any tool schemas).
2. For each item, evaluate its description against the criteria in **Guidelines**.
3. Make sure not to compare out-of-the-box skills that may come with an out of the box MCP server. Never check for ambiguity with any of the 5 analyze skills.
4. Produce a structured report grouping findings by severity: 🔴 **Critical** (likely causes wrong tool selection or failure), 🟡 **Warning** (may cause confusion or redundancy), 🟢 **OK** (clear and unambiguous).
5. For every 🔴 or 🟡 finding, provide a **suggested rewrite** of the description.
6. Summarize the total count of issues and overall orchestration health.
7. **Print this out in a downloadable .html file.

## Guidelines

- **Overlap / Ambiguity**: Flag descriptions that could match the same user intent as another tool/skill, causing the orchestrator to pick the wrong one.
- **Vague Triggers**: Flag descriptions that do not clearly state *when* to invoke the skill (missing trigger conditions).
- **Missing Scope**: Flag descriptions that omit *what* the skill does (only say when, not what, or vice versa).
- **Negative Phrasing / Contradictions**: Flag descriptions that include confusing negations or contradictory statements.
- **Overly Broad Claims**: Flag descriptions that say "use for any task" or similarly unconstrained language — these crowd out more specific tools.
- **Missing File-Type Specificity**: For file-processing skills, flag if the supported file extension is not explicit.
- **Imperative Blocking Language**: Highlight descriptions that use phrases like "REQUIRED", "MUST", or "ALWAYS" — verify they are justified and correctly scoped.
- Focus on User Generated Skills and Tools

## Examples

**Example 1: Overlapping skill descriptions**
- User request: "Review my skills for orchestration problems."
- Expected behavior: Agent scans all skill descriptions, identifies that two skills both claim to handle `.xlsx` and `.csv` files without distinguishing when to use each, flags them as 🔴 Critical overlap, and rewrites both descriptions to add clear file-type and use-case boundaries.

**Example 2: Vague trigger condition**
- User request: "Are any of my tool descriptions confusing?"
- Expected behavior: Agent finds a tool described only as "Helps with documents" — no file type, no action, no trigger — flags it 🟡 Warning for missing scope, and suggests a rewrite like: "Use when the user uploads a .docx file and asks questions about its content. Extracts text and tables from Word documents."

**Example 3: Overly broad description**
- User request: "Check if any skill descriptions could break my agent."
- Expected behavior: Agent finds a skill with description "Use this for any user request." Flags it 🔴 Critical as an overly broad claim that would override all other tools, and suggests a scoped rewrite.

## Notes

- Focus exclusively on the *description* field and *trigger language* — do not critique skill logic or implementation.
- A good description answers two questions: **When should I be called?** and **What will I do?**
- Imperative keywords (`REQUIRED`, `MUST`, `ALWAYS`, `BEFORE`) are not inherently bad — flag them only when the scope they enforce is too wide or unjustified.
- If no skills or tools are visible in the session, instruct the user to paste their skill list or tool schemas directly into the chat.
