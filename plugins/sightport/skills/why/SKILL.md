---
name: why
description: Check whether an instruction (a rule from CLAUDE.md, AGENTS.md, a rules file or a skill) actually reaches Claude Code and the other coding agents, and why not. Use when the user says an agent ignored, forgot or never saw a rule, or asks whether a rule is loaded.
argument-hint: "<rule text>"
---

# Does this rule reach each agent?

The user wants to know whether this instruction is sent to the agents in this repository: $ARGUMENTS

1. Take the rule text from the arguments. If there are none, ask the user which rule was ignored, or use the one they named earlier in the conversation. Pass it as written; a leading bullet or trailing punctuation is fine.
2. Call the Sightport `why` tool with `text` set to the rule. Add `path` only if the agent is started from a subfolder.
3. If the `why` tool isn't available, run `npx -y @sightport/cli why "<rule text>"` in the project folder instead (Node 22 or later).
4. Report the result per agent in a few lines: whether the text is sent at session start, only on demand, or not at all, and the reason Sightport gives. Name the file and line it was found in.
5. If an agent never gets the text, suggest the concrete fix the reason points to (for example: move the rule into a file that agent reads, import it with `@AGENTS.md`, rename the file, or fix the path glob). Don't edit files unless the user asks.
6. If the text wasn't found, show the close matches Sightport suggests and ask which one they meant.

Sightport shows what each agent is sent, not whether the model follows it. If the rule does reach the agent, say so plainly: the problem is then how the rule is worded or where it sits in the file, not loading. To check what this session itself loaded, use the `session` tool.
