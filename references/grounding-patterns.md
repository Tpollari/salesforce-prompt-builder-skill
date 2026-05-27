<!-- Parent: prompt-builder/SKILL.md -->
# Grounding patterns

How to feed real CRM data into a prompt template. Listed in order of simplicity — start with #1, only escalate when needed.

## 1. Direct SObject input — the default

Pass an SObject by ID; the runtime hydrates the record:

```xml
<inputs>
    <apiName>TargetAccount</apiName>
    <definition>SOBJECT://Account</definition>
    <masterLabel>Target Account</masterLabel>
    <referenceName>Input:TargetAccount</referenceName>
    <required>true</required>
</inputs>
```

In `<content>`:

```text
Account: {!$Input:TargetAccount.Name}
Industry: {!$Input:TargetAccount.Industry}
Owner: {!$Input:TargetAccount.Owner.Name}
```

Field traversal works — including parent lookups (`Owner.Name`).

## 2. Related list traversal

Pass a single SObject and let the LLM reason over its related lists:

```text
Open Opportunities (related list):
{!$Input:TargetAccount.Opportunities}

Key Contacts (related list):
{!$Input:TargetAccount.Contacts}

Recent Tasks:
{!$Input:TargetAccount.Tasks}
```

The runtime serializes the related list into a structured form the LLM consumes. Keep prompts explicit about what to do with the list (filter, summarize, count, etc.) — the LLM doesn't have schema knowledge beyond what you give it.

**Limit:** 5 related list merge fields per template.

## 3. Web Retriever

Pulls from configured external URLs to ground responses in web content. Configured in the Prompt Builder UI, **not** in the deployable XML — meaning it doesn't migrate between orgs through deploy/retrieve.

Use for: external product docs, public knowledge, third-party content.
Don't use for: anything that needs to be reproducible across orgs without manual setup.

## 4. Flow data provider

When you need conditional record lookup, filtering, or aggregation that the LLM should not be guessing at:

```xml
<templateDataProviders>
    <definition>flow://My_Aggregator_Flow</definition>
    <parameters>
        <definition>primitive://String</definition>
        <isRequired>true</isRequired>
        <parameterName>accountId</parameterName>
        <valueExpression>{!$Input:TargetAccount.Id}</valueExpression>
    </parameters>
    <referenceName>Flow:MyAggregator</referenceName>
</templateDataProviders>
```

Reference in content:

```text
Aggregated metrics:
{!$Flow:MyAggregator.aggregatedSummary}
```

(Verify `flow://` scheme against current docs — pattern is inferred from the Apex provider sample, not directly verified.)

**Limit:** 5 Flow merge fields per template.

## 5. Apex data provider

When complex SOQL, transforms, or external API calls are required:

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

Reference in content:

```text
Current date: {!$Apex:CurrentDate.Prompt}
```

The Apex class must be invocable and return a structured value the merge field can resolve. (Verified pattern from `Get_Event_Info` sample.)

**Limit:** 5 Apex merge fields per template.

## When to escalate from #1 → #4/#5

- **Need filtering the LLM can't do reliably?** Move filter to Flow.
  Example: "Only opportunities where StageName matches a custom picklist value AND Account is in a specific account team" — easier to filter declaratively than to instruct the LLM.

- **Need aggregation across many records?** Move aggregation to Apex.
  Example: "Sum amounts grouped by stage, weighted by probability" — Apex returns one summary string.

- **Need real-time external data?** Apex with HTTP callout.

- **Need cross-object SOSL?** Apex.

## Anti-pattern: pre-compute everything in a Flow

Older designs pre-computed every value in a Flow and passed long strings to the prompt:

```xml
<inputs>
    <apiName>activitySummary</apiName>
    <definition>primitive://String</definition>
    ...
</inputs>
```

This loses the LLM's ability to reason over structured data. **Prefer:** pass the SObject directly via `SOBJECT://`, traverse related lists in-template. Only pre-compute when there's a specific reason the LLM can't do it (filtering, aggregation, callouts).
