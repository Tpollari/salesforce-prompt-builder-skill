# Salesforce Prompt Builder — Claude Code Skill

A [Claude Code](https://docs.claude.com/en/docs/claude-code) skill for authoring Salesforce **GenAiPromptTemplate** metadata: choosing between Prompt Builder template types (Flex, Field Completion, Sales Email, Record Summary, Answer Questions with Knowledge), and designing record-grounded prompts for Agentforce actions.

## What this skill covers

- **Decision tree** for which template type to use (`einstein_gpt__flex` vs `recordSummary` vs `fieldCompletion` vs `salesEmail`)
- **Order of preference** — Prompts > Flows > Apex; only escalate when the simpler tool can't do the job
- **Canonical Flex template XML** as a copy-paste starting point
- **Limits** (5 inputs in Flex, 5 related list / Apex / Flow merge fields, 50 total merge fields, 128k char body)
- **Merge field syntax** cheatsheet (`{!$Input:...}`, `{!$Apex:...}`, `{!$Flow:...}`, `{!$Label:...}`, etc.)
- **Grounding patterns** — direct SObject input, related list traversal, Web Retriever, Apex/Flow `templateDataProviders`
- **Agent Script wiring** — quoted `"Input:Name"` bindings, `promptResponse` output, `is_displayable: False` + `is_used_by_planner: True`
- **Deployment order** and the Draft-template trap (a known cause of misleading agent publish errors)

## Install

Clone into your local Claude Code skills directory:

```bash
git clone https://github.com/Tpollari/salesforce-prompt-builder-skill.git \
  ~/.claude/skills/prompt-builder
```

Or as a git submodule if you manage your skills directory in source control:

```bash
git submodule add https://github.com/Tpollari/salesforce-prompt-builder-skill.git \
  ~/.claude/skills/prompt-builder
```

Claude Code auto-discovers skills under `~/.claude/skills/`. Restart your session and the skill becomes invocable as `prompt-builder` via the `Skill` tool, or by saying "use the prompt-builder skill" in a conversation.

## Layout

```
prompt-builder/
├── SKILL.md                       ← entry point, decision tree, canonical examples
├── references/
│   ├── template-types.md          ← deeper comparison of each template type
│   ├── grounding-patterns.md      ← SObject grounding, related lists, data providers
│   ├── merge-field-syntax.md      ← full merge field reference
│   └── deployment.md              ← deploy order, Draft-template trap, troubleshooting
└── README.md                      ← this file
```

## When this skill activates

Claude invokes this skill automatically when working on:

- `*.genAiPromptTemplate-meta.xml` files
- Agentforce actions that target `prompt://...` or `generatePromptResponse://...`
- Architecture decisions about whether to use a Prompt Template, Flow, or Apex for an agent action
- Salesforce Prompt Builder questions

You can also invoke it explicitly via the Skill tool.

## Verified against

- Salesforce CLI sample templates shipped with `salesforce.salesforcedx-vscode-core` extension (`Get_Event_Info` and others)
- Local `sf-ai-agentscript` skill assets

Some details are flagged as **Verify before relying on these** in `SKILL.md` — confirm against the current `meta_genaiprompttemplate.htm` Atlas docs before authoring production templates.

## Contributing

If you spot something stale or wrong, open a PR or an issue. Particularly welcome: corrections to type tokens, limits, or merge field syntax that have shifted between Salesforce releases.

## License

MIT — see [LICENSE](LICENSE).
