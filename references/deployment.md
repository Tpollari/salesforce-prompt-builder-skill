<!-- Parent: prompt-builder/SKILL.md -->
# Deploying GenAiPromptTemplate

## File and directory conventions

| Convention | Value |
|------------|-------|
| Metadata type | `GenAiPromptTemplate` |
| Directory | `force-app/main/default/genAiPromptTemplates/` |
| File suffix | `.genAiPromptTemplate-meta.xml` |
| File name | Must match `<developerName>` |

## Deploy order — deploy dependencies first

The template's references must exist in the org before the template deploys, or you'll get cascading failures.

1. **Custom objects / fields** — anything referenced via `SOBJECT://` or in merge fields
2. **Apex classes** — invocable classes used as `templateDataProviders`
3. **Flows** — autolaunched flows used as `templateDataProviders`
4. **GenAiPromptTemplate** — the template itself
5. **GenAiFunction / GenAiPlugin / agent bundle** — anything that targets `prompt://TemplateName`
6. **Publish / activate** the agent

## Deploy command

```bash
sf project deploy start \
  --metadata GenAiPromptTemplate:My_Template_Name \
  --target-org TARGET_ALIAS
```

To retrieve the deployed version (e.g., to check status):

```bash
sf project retrieve start \
  --metadata GenAiPromptTemplate:My_Template_Name \
  --target-org TARGET_ALIAS \
  --json
```

## The Draft-template trap

> If your `prompt://` action fails to publish, **check the template status FIRST**. Draft templates produce misleading errors that point at I/O parameters, not template status.

| Agent Script state | Error | Actually means |
|---|---|---|
| Full inputs+outputs | `invalid input parameters found: 'Input:query'` | Template is Draft |
| Outputs only | `invalid output parameters found: 'promptResponse'` | Template is Draft |
| Bare definition | `Metadata API request failed` | Template is Draft |

`sf agent validate` does **not** check template publish status — it gives false confidence.

**Fix:** ensure `<status>Published</status>` is in the deployed XML, or publish via Setup > Prompt Builder.

Pre-publish check:

```bash
sf project retrieve start --metadata GenAiPromptTemplate:My_Template_Name -o TARGET --json
# Inspect: <status>Published</status>
```

## Web Retriever doesn't deploy

Web Retriever configuration lives in the Prompt Builder UI, not in the deployable XML. After deploying a template that uses Web Retriever, you must re-configure the retriever in each target org.

Plan accordingly: don't promise a fully reproducible deploy if the template depends on Web Retriever.

## activeVersionIdentifier and versionIdentifier

The `<activeVersionIdentifier>` and `<versionIdentifier>` elements (seen in retrieved metadata, e.g., the `Get_Event_Info` sample) are managed by Salesforce. You typically don't author them — they're added at retrieve time. When authoring fresh templates, omit them; the platform assigns identifiers on first deploy.

## Common deploy errors

| Error | Cause | Fix |
|-------|-------|-----|
| `Apex class CurrentDate not found` | Apex provider not deployed yet | Deploy Apex first |
| `Object Custom_Object__c does not exist` | Custom object not deployed | Deploy objects first |
| `Invalid type: einstein_gpt__record_summary` | Wrong case (snake_case) | Use camelCase: `einstein_gpt__recordSummary` |
| Template deploys but agent action fails | Template is Draft | Set `<status>Published</status>` |

## Validation checklist before deploy

- [ ] `<type>` value is camelCase and matches a known token
- [ ] `<status>Published</status>` set
- [ ] `<primaryModel>` is a verified model identifier
- [ ] All `SOBJECT://` references point to objects that exist in target org
- [ ] All Apex/Flow `templateDataProviders` reference deployed-and-active classes/flows
- [ ] All merge fields in `<content>` resolve (no typos in `$Input:`, `$Apex:`, `$Flow:` references)
- [ ] Flex template has 5 or fewer inputs
- [ ] Reserved characters in `<content>` (`<`, `>`, `&`, `"`) are XML-escaped
