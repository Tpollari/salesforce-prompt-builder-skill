<!-- Parent: prompt-builder/SKILL.md -->
# Prompt template types — when to use each

The `<type>` element is **camelCase** (e.g., `einstein_gpt__recordSummary`, not `record_summary`). Verified against current Salesforce CLI sample templates.

## einstein_gpt__flex — the workhorse

**Use when:** You need any of: multiple inputs, mixed input types, agent action backing, custom multi-step reasoning over CRM data.

- Up to **5 inputs** of any type combination (SObject, primitive, Apex provider, Flow provider).
- Returns a single `promptResponse` string when invoked from an Agentforce action.
- Most flexible — but with that flexibility comes the cost of designing the prompt content carefully.

**When not to use:** If the task is a single field on a single record, prefer `einstein_gpt__fieldCompletion` for proper Field Generation context (it integrates with the field UI; Flex doesn't).

## einstein_gpt__recordSummary

**Use when:** You're summarizing one record on its detail page (e.g., a sidebar summary on the Account record page).

- Single record context, exposed as `{!$Input:TargetRecord...}` by convention.
- Lower configuration overhead — but inflexible if you need related-list traversal across multiple objects.

## einstein_gpt__fieldCompletion (a.k.a. Field Generation)

**Use when:** You're populating a single field value (e.g., generating an Opportunity description from related data).

- Salesforce wires the prompt response directly to the field's value.
- Single record context.

## einstein_gpt__salesEmail

**Use when:** Drafting an outbound email to a Contact or Lead, optionally referencing a related Opportunity or Account.

- Built-in recipient context.
- Output integrates with the email composer UI.
- Don't use Flex for this — Sales Email has UI integration that Flex doesn't.

## Answer Questions with Knowledge

**Use when:** You're building a RAG-style Q&A grounded on Salesforce Knowledge.

- Pulls from configured Knowledge data category / channel.
- (Verify exact `<type>` token in current docs — not freshly verified here.)

## Verified type tokens (from local samples)

| Token | Source |
|-------|--------|
| `einstein_gpt__flex` | basic-genai-prompt-template, Get_Event_Info |
| `einstein_gpt__recordSummary` | record-grounded-genai-prompt-template |

The other tokens are inferred from naming convention — confirm before deploying production templates.

## Why Flex is usually the right choice for agent actions

Agentforce actions take string inputs and return a single `promptResponse`. Flex is purpose-built for that contract:

- Pass any combination of record IDs and primitive filters
- LLM reasons over the data inside the template
- Output is a single response string

Field Completion, Record Summary, and Sales Email are tied to specific Salesforce UI integrations. They're the right tool when that integration is what you want — they're the wrong tool when you're wiring up a custom agent action.
