---
name: prompt-builder
description: Use when authoring Salesforce GenAiPromptTemplate metadata, choosing between Prompt Builder template types (Flex, Field Generation / Field Completion, Sales Email, Record Summary, Answer Questions with Knowledge), or designing record-grounded prompts for Agentforce actions. Covers merge field syntax, limits, grounding sources, deployment order, and metadata XML patterns.
---

# Prompt Builder

Authoring Salesforce **GenAiPromptTemplate** metadata for use in Prompt Builder, Agentforce actions, Flow, or Apex.

## Order of preference — pick the simplest tool that does the job

> **Prompts > Flows > Apex.** Reach for Apex only when prompts and flows can't.

1. **Prompt template alone** (record-grounded via `SOBJECT://` input) — handles formatting, summarization, gap detection, narrative.
2. **Add a Flow merge field** (`templateDataProviders`) — when you need conditional record lookup, filtering, or aggregation that the LLM should not be guessing at.
3. **Add an Apex merge field** (`templateDataProviders`) — when complex SOQL, transforms, or external API calls are required.

## Decision tree — which template type to use

```
User wants the LLM to:
├── Compose a structured summary/response from CRM data
│   ├── Single record, on its detail page → einstein_gpt__recordSummary
│   ├── Generate a single field value (e.g., a description) → einstein_gpt__fieldCompletion
│   └── Multi-record reasoning, custom assistant, multi-input → einstein_gpt__flex
├── Draft an outbound email
│   └── einstein_gpt__salesEmail
├── Answer questions from internal knowledge base
│   └── Answer Questions with Knowledge (verify exact <type> token in current docs)
└── Custom multi-step reasoning with mixed data sources
    └── einstein_gpt__flex (combine SObject + Flow + Apex + Web Retriever)
```

## Template types

| Type | XML `<type>` value | Inputs | Best for |
|------|-------------------|--------|----------|
| **Flex** | `einstein_gpt__flex` | Up to 5 inputs (any combination of SObject, primitive, Apex provider, Flow provider) | Most versatile — multi-record reasoning, custom assistants, agent actions |
| **Record Summary** | `einstein_gpt__recordSummary` | Single record context (`TargetRecord`) | Summarizing one record on its detail page |
| **Field Completion** | `einstein_gpt__fieldCompletion` | Single record context | Generating a single field value |
| **Sales Email** | `einstein_gpt__salesEmail` | Recipient (Contact/Lead) + related Opp/Account | Drafting outbound sales emails |
| **Answer Questions w/ Knowledge** | (verify) | Knowledge article context | RAG-style Q&A on knowledge base |

> **camelCase, not snake_case.** The token is `recordSummary`, not `record_summary`. Verified against local Salesforce CLI templates.

## Limits

| Limit | Value |
|-------|-------|
| Flex template inputs | **5 max** |
| Total merge fields per template | 50 (verify against current docs) |
| Flow merge fields | 5 max |
| Apex merge fields | 5 max |
| Related list merge fields | 5 max |
| Template body | 128,000 characters |

## Canonical Flex template — copy-paste starting point

```xml
<?xml version="1.0" encoding="UTF-8"?>
<GenAiPromptTemplate xmlns="http://soap.sforce.com/2006/04/metadata">
    <description>What this template does</description>
    <developerName>My_Template_Name</developerName>
    <masterLabel>My Template Name</masterLabel>
    <type>einstein_gpt__flex</type>
    <templateVersions>
        <content>You are an assistant doing X for Y.

Account: {!$Input:TargetAccount.Name}
Industry: {!$Input:TargetAccount.Industry}

Related Opportunities:
{!$Input:TargetAccount.Opportunities}

Additional notes:
{!$Input:AdditionalNotes}

Rules:
- Use exact values, do not invent.
- Flag gaps explicitly.
- End with one actionable nudge.
</content>

        <inputs>
            <apiName>TargetAccount</apiName>
            <definition>SOBJECT://Account</definition>
            <masterLabel>Target Account</masterLabel>
            <referenceName>Input:TargetAccount</referenceName>
            <required>true</required>
        </inputs>

        <inputs>
            <apiName>AdditionalNotes</apiName>
            <definition>primitive://String</definition>
            <masterLabel>Additional Notes</masterLabel>
            <referenceName>Input:AdditionalNotes</referenceName>
            <required>false</required>
        </inputs>

        <primaryModel>sfdc_ai__DefaultGPT4Omni</primaryModel>
        <status>Published</status>
    </templateVersions>
    <visibility>Global</visibility>
</GenAiPromptTemplate>
```

## Input definition URIs

| Need | Definition example | Notes |
|------|--------------------|-------|
| String | `primitive://String` | |
| Integer / Number | `primitive://Integer` (verify) | |
| Boolean | `primitive://Boolean` (verify) | |
| Date / DateTime | `primitive://Date`, `primitive://DateTime` (verify) | |
| Record (any object) | `SOBJECT://Account` (uppercase) | API name; standard or `Custom_Object__c` |
| Apex data provider | `apex://ClassName` | Goes in `<templateDataProviders>`, not `<inputs>` |
| Flow data provider | `flow://FlowName` | Goes in `<templateDataProviders>` (verify) |

> **`SOBJECT://` is uppercase**, verified against local Salesforce CLI sample.

## Apex / Flow data providers — separate block

Data providers do **not** go in `<inputs>`. They live in their own `<templateDataProviders>` block inside `<templateVersions>`:

```xml
<templateDataProviders>
    <definition>apex://CurrentDate</definition>
    <parameters>
        <definition>primitive://String</definition>
        <isRequired>true</isRequired>
        <parameterName>Event_Type</parameterName>
        <valueExpression>{!$Input:Event_Type}</valueExpression>
    </parameters>
    <referenceName>Apex:CurrentDate</referenceName>
</templateDataProviders>
```

The merge field in `<content>` then references it via `{!$Apex:CurrentDate.Prompt}`.

## Merge field syntax cheatsheet

| Source | Syntax |
|--------|--------|
| Input record field | `{!$Input:resourceName.FieldName}` |
| Input record related list | `{!$Input:resourceName.RelatedListName}` |
| Input primitive | `{!$Input:resourceName}` |
| Apex provider output | `{!$Apex:ClassName.PropertyName}` |
| Flow provider output | `{!$Flow:FlowName.OutputVariableName}` |
| Custom label | `{!$Label:LabelName}` |
| Org info | `{!$Organization.Name}` |
| User info | `{!$User.FirstName}`, `{!$User.Email}` |

> **Note:** older examples use bare `{!variableName}` without the `$Input:` / `$Apex:` / `$Flow:` prefix. Do not copy that pattern — current `GenAiPromptTemplate` syntax requires the prefix.

## Models (`<primaryModel>`)

Verified values seen in current Salesforce CLI samples:

- `sfdc_ai__DefaultAnthropic` — Claude (default for many record-grounded templates)
- `sfdc_ai__DefaultOpenAIGPT4OmniMini` — GPT-4o mini
- `sfdc_ai__DefaultGPT4Omni` — GPT-4o

## Web Retriever grounding

Web Retriever pulls from configured external URLs. **Important: Web Retriever configuration is set up in the Prompt Builder UI and is not part of the deployable `GenAiPromptTemplate` metadata XML.** This means it doesn't move between orgs via standard deploy/retrieve — a known gotcha.

## Common pitfalls

1. **Wrong template type** — `recordSummary` and `fieldCompletion` only take a single record; if you need 5 inputs, use Flex.
2. **Hitting 5-related-list limit** — if you need more, fall back to a Flow data provider that aggregates.
3. **String inputs vs SObject inputs** — anti-pattern: pre-compute everything in a Flow and pass strings. Preferred: pass the SObject directly via `SOBJECT://`, let the LLM reason over related lists in-template.
4. **Forgetting to publish** — `<status>Published</status>` must be set, or downstream agent actions can't bind. Draft templates produce misleading "invalid input parameters" errors at agent publish time.
5. **Visibility mismatch** — `<visibility>Global</visibility>` for org-wide use; `<visibility>Local</visibility>` for managed packages.
6. **Bare merge fields** — `{!Account.Name}` is wrong in current syntax; use `{!$Input:TargetAccount.Name}`.
7. **Putting Apex providers in `<inputs>`** — they go in `<templateDataProviders>`.
8. **Web Retriever doesn't deploy** — re-create that config per org.

## Agentforce action wiring (Agent Script)

When an Agentforce action targets a prompt template:

```agentscript
actions:
  summarize_account:
    target: "prompt://KPMG_Account_Summary_Prompt"
    description: "Generate an account overview"
    inputs:
      "Input:Account": string
        description: "Salesforce Account ID — runtime resolves to the SObject"
        is_required: True
    outputs:
      promptResponse: string
        is_displayable: False
        is_used_by_planner: True
```

Critical rules:
- Input names with `:` **must be quoted** — `"Input:Account"` not `Input:Account`
- Action input type is `string` even when the prompt input is `SOBJECT://Account` — the agent passes a record ID; Prompt Builder hydrates the SObject context at runtime
- Output is always `promptResponse`
- Use `is_displayable: False` + `is_used_by_planner: True` — `is_displayable: True` on prompt outputs is a known blank-response trap

## Deployment order

Deploy dependencies before the template that needs them:

1. Custom objects / fields
2. Apex classes (data providers and resolvers)
3. Flows (data providers)
4. `GenAiPromptTemplate`
5. `GenAiFunction` / `GenAiPlugin` / `Bot` (or agent bundle)
6. Publish / activate the agent

## Validation checklist before deploy

- [ ] `<type>` uses correct token (camelCase: `einstein_gpt__flex`, `einstein_gpt__recordSummary`, `einstein_gpt__fieldCompletion`, `einstein_gpt__salesEmail`)
- [ ] File lives under `genAiPromptTemplates/` with suffix `.genAiPromptTemplate-meta.xml`
- [ ] Flex template has 5 or fewer inputs
- [ ] Each input has the correct `<definition>` URI (`SOBJECT://` or `primitive://`)
- [ ] Prompt content references inputs with `{!$Input:Name}` (not bare `{!Name}`)
- [ ] `<status>Published</status>` set
- [ ] `<primaryModel>` is a verified model identifier
- [ ] Apex / Flow providers are in `<templateDataProviders>`, not `<inputs>`
- [ ] All `is_required` template inputs are bound by the calling agent action

## Further reading

- [references/template-types.md](references/template-types.md) — deeper comparison of each template type and when to use each
- [references/grounding-patterns.md](references/grounding-patterns.md) — SObject grounding, related list traversal, data providers, Web Retriever
- [references/merge-field-syntax.md](references/merge-field-syntax.md) — full merge field reference
- [references/deployment.md](references/deployment.md) — deploy order, draft-template traps, troubleshooting

## Verified sample locations

Local Salesforce CLI examples (read these before authoring):
- `~/.vscode/extensions/salesforce.salesforcedx-vscode-core-*/dist/templates/project/agent/md/gapt/Get_Event_Info.genAiPromptTemplate-meta.xml` — Flex with Apex data provider
- `~/ClaudeCodeConfig/skills/sf-ai-agentscript/assets/metadata/record-grounded-genai-prompt-template.genAiPromptTemplate-meta.xml` — record-summary template
- `~/ClaudeCodeConfig/skills/sf-ai-agentscript/assets/metadata/basic-genai-prompt-template.genAiPromptTemplate-meta.xml` — minimal Flex starter

## Uncertainties — verify before relying on these

The following details have not been freshly verified against the current Salesforce metadata API documentation. Confirm before authoring production templates:

- Exact `<type>` token for "Answer Questions with Knowledge"
- Whether the 50-merge-field limit is current
- All `primitive://` URIs beyond `String` (e.g., `Integer`, `Boolean`, `Date`, `DateTime`)
- Web Retriever's exact behavior in deploy/retrieve
- Whether Flow data providers use `flow://` scheme in `templateDataProviders`

If you need to verify, the developer.salesforce.com Atlas docs at `meta_genaiprompttemplate.htm` are the authoritative source — fetch them via Playwright (the docs are JS-rendered and often need browser context).
