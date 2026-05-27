<!-- Parent: prompt-builder/SKILL.md -->
# Merge field syntax

Current `GenAiPromptTemplate` syntax — do **not** copy older `{!variableName}` patterns from pre-Spring '24 docs.

## Prefix-based references

| Prefix | Source | Example |
|--------|--------|---------|
| `$Input:` | Template input (SObject or primitive) | `{!$Input:TargetAccount.Name}` |
| `$Apex:` | Apex `templateDataProviders` output | `{!$Apex:CurrentDate.Prompt}` |
| `$Flow:` | Flow `templateDataProviders` output | `{!$Flow:MyFlow.outputVar}` |
| `$Label:` | Custom label | `{!$Label:WelcomeMessage}` |
| `$Organization` | Org info | `{!$Organization.Name}` |
| `$User` | Running user info | `{!$User.FirstName}` |

## Input traversal patterns

For an input declared as `SOBJECT://Account` with reference name `Input:TargetAccount`:

| Need | Syntax |
|------|--------|
| Direct field | `{!$Input:TargetAccount.Name}` |
| Parent lookup field | `{!$Input:TargetAccount.Owner.Name}` |
| Related list | `{!$Input:TargetAccount.Opportunities}` |
| Custom field | `{!$Input:TargetAccount.Custom_Field__c}` |
| Whole record | `{!$Input:TargetAccount}` (rarely useful — verbose) |

## Primitive inputs

For an input declared as `primitive://String` with reference name `Input:notes`:

```text
Notes provided: {!$Input:notes}
```

## Escaping in XML content

Inside `<content>` (XML), HTML-style escapes are required for literal `<`, `>`, `&`, `"`:

| Need to write | XML escape |
|--------------|------------|
| `<` | `&lt;` |
| `>` | `&gt;` |
| `&` | `&amp;` |
| `"` | `&quot;` |
| `'` | `&apos;` |

Example: instructing the LLM to flag activity older than 90 days:

```xml
<content>
- If days since last activity is &gt; 90, flag as a gap.
- Use the &quot;exact values&quot; — do NOT round.
</content>
```

## Apex provider reference structure

Apex `templateDataProviders` typically expose a `Prompt` property the LLM consumes:

```text
{!$Apex:CurrentDate.Prompt}
```

The Apex class itself returns a `Prompt` string property by convention (verified in the `Get_Event_Info` sample).

## Common mistakes

| Mistake | Fix |
|---------|-----|
| `{!Account.Name}` (no prefix) | `{!$Input:TargetAccount.Name}` |
| `{!Input.TargetAccount.Name}` (period instead of colon) | `{!$Input:TargetAccount.Name}` |
| Using the Apex class name in content but no `templateDataProviders` block | Add `<templateDataProviders>` |
| Forgetting to escape `&` in instructions | Use `&amp;` |
