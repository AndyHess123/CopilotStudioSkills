---
name: unused-tool-skill-detector
description: Use this skill when the user wants to audit which tools or skills in the agent were unused during a conversation. This skill lists all available tools and skills, flags any that were not invoked, explains the likely cause they were skipped, and provides practical suggestions to fix or improve their usage.
---

When this skill is activated:

1. **List all tools and skills** available to the agent by reading the system prompt, `<available_skills>` blocks, and any registered function tools.
2. **Audit the conversation** to identify which tools and skills were actually invoked (called) during the session.
3. **Flag unused tools/skills** — produce a clearly labeled list of every tool or skill that was never called.
4. **Explain the likely cause** for each unused item — reason about why it was skipped (e.g., no matching user request, poor description, overlapping functionality with another tool, agent chose a different path).
5. **Give actionable suggestions** for each flagged item — recommend concrete fixes such as rewording the skill description, adjusting trigger conditions, splitting overlapping tools, or adding example prompts.
6. **Print this out in a downloadable .html file.

## Guidelines

- Be specific: name each unused tool/skill explicitly rather than speaking in generalities.
- Separate the output into three clear sections: **Unused Items**, **Likely Causes**, and **Suggestions**.
- If a tool was partially invoked (e.g., loaded but its core logic was never used), still flag it and note the partial usage.
- Do not flag tools that were called even once — only those with zero invocations.
- Keep cause analysis grounded in observable conversation evidence (e.g., "no file was uploaded, so the PDF skill had no trigger").
- Suggestions should be practical and directly actionable by the agent maker.

## Examples

**Example 1: Skill never triggered by any user request**
- User request: "Audit which tools went unused this session."
- Expected behavior: Agent lists all available skills (e.g., `analyzing-pdf`, `analyzing-xlsx`), checks the conversation log, sees no PDF or Excel files were uploaded, flags both as unused, explains "no matching file type was present in the conversation," and suggests "add a proactive prompt like 'Upload a PDF or Excel file to get started' to guide users toward these skills."

**Example 2: Tool overshadowed by another tool**
- User request: "Why didn't the CSV analyzer run?"
- Expected behavior: Agent flags `analyzing-csv`, notes that the user asked a data question but uploaded an `.xlsx` file instead, causing `analyzing-xlsx` to be used instead. Suggests "clarify in the `analyzing-csv` description that it only handles `.csv` files, and add a note guiding users to use the correct upload format."

**Example 3: Tool with a vague description**
- User request: "Check if any tools were ignored."
- Expected behavior: Agent flags a tool with a generic description like "helps with data," explains that the agent could not match it to any user intent due to the vague wording, and suggests rewriting the description to be specific: "Analyzes sales data CSVs and returns summary statistics."

## Notes

- This skill operates on the **current conversation context** — it can only audit tools and skills visible within the active session.
- If the agent maker has hidden tool definitions, flag that the audit may be incomplete and note which sections were inaccessible.
- Prioritize clarity over exhaustiveness: a short, actionable report is more useful than a long one that buries the key findings.
- This skill is most valuable at the **end of a session** or as a **debugging step** when a user reports that an expected skill did not activate.
