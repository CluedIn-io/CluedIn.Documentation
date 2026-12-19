---
layout: cluedin
title: Rules reference
parent: Rules
grand_parent: Govern & improve
nav_order: 40
permalink: /govern/rules/rules-reference
content_type: reference
redirect_from: ["/management/rules/rules-reference"]
source_path: docs/080-management/rules/040-rules-reference.md
tags: ["management", "rules"]
last_modified: 2026-12-19
---

## On this page
{: .no_toc .text-delta }
- TOC
{:toc}

In this article, you will find reference information to help you understand the actions associated with each type of rule.

## Actions in data part rules

The following table contains a list of actions that you can use within data part rules.

| Action | Description |
|--|--|
| Add Alias | Adds an alias to the record. You need to specify the alias that you want to add. |
| Add Tag | Adds a tag to the record. You need to specify the tag that you want to add. |
| Add Value | Adds a value to the vocabulary key. You can select the existing value or create a new value. Use this action when the vocabulary key doesn't contain any value. |
| Add Value with CluedIn AI | Adds a value to the property or vocabulary key according to your prompt. For example, you can check if the email address in the record is a personal address or business address. |
| Change Business Domain | Changes the business domain of the record. You can select the existing business domain or create a new business domain. |
| Copy Value | Copies the value from one field (source field) to another (target field). |
| Delete Data Part | Deletes a data part from the golden record that the record belongs to. Use this action when a source system sends a flag telling CluedIn that a record should no longer contribute to the golden record. Leave **Data Part ID or Origin Entity Code** empty to delete the data part that matched the rule (every version of that record), or enter a data part ID or an origin entity code. Every deletion is recorded in a separate audit log. For details, see [Delete Data Part action](#delete-data-part-action). |
| Delete Value | Deletes the value that you select. |
| Evaluate Regex | Finds values that match a regular expression and replaces them with the needed value. |
| Formula Action (Power Fx) | Runs a Power Fx expression in the rule to compute values, evaluate conditions, or call CluedIn custom functions (for example, AddTag, GetVocabularyKeyValue, SetEntityProperty, SetVocabularyKeyValue). Use this to set vocabulary keys, transform strings, perform type conversions, and make decisions. |
| Mask Value | Applies a mask to the value. You can use this action to hide sensitive data. Note that this action will be deprecated in future releases; therefore, use the [mask action](/administer/access-control/access-control-reference#) in access control policy rules instead. |
| Move Value | Moves the value from one field (source field) to another (target field). |
| Normalize Date | Converts the values of the vocabulary key to ISO 8601 format (YYYY-MM-DDT00:00:00+00:00). You can enter the culture or input format to tell CluedIn that you expect dates for the specified vocabulary key to be in a certain way. If you don't enter the culture or input format, CluedIn will analyze the values and determine their date format on its own before converting them to ISO 8601 format. This action gives you more control over how dates are interpreted before they are converted to ISO 8601 format.<br> **Important!** To use this action, the **Date Time** option must be disabled in **Administration** > **Settings** > **Processing Property Data Type Normalization**. For dates that have already been converted when the **Date Time** option was enabled, the Normalize Date rule action has no effect at all because the dates are already normalized. |
| Remove Alias | Removes alias from the record. You need to specify the alias that you want to remove. |
| Remove All Tags | Removes all tags from the record. |
| Remove line breaks | Removes line breaks from the value. By default, line breaks are replaced with spaces, but you can specify other replacement options. |
| Remove Tag | Removes a tag from the record. You need to specify the tag that you want to remove.|
| Replace | Replaces one value with another. You need to provide both the value you want to replace and its corresponding replacement value. |
| Set Value | Changes the value of the vocabulary key. You can select the existing value or create a new value. Use this action when the vocabulary key contains a value and you want to change this value to another one. |
| Set Value with CluedIn AI | Changes the value of the property or vocabulary key according to your prompt. |
| To CamelCase | Changes the value to camel case and removes all spaces. |
| To LowerCase | Changes the value to lower case. |
| To TitleCase | Changes the value to title case. |
| To UpperCase | Changes the value to upper case. |
| Trim WhiteSpace | Removes white space from the value. |
| Unmask Value | Removes the mask from the value. |

## Actions in survivorship rules

The following table contains a list of actions that you can use within survivorship rules.

| Action | Description |
|--|--|
| Best Quality | The value from the source with the highest quality wins. |
| Latest Manual | The value from the record that was the last to be modified in CluedIn wins. |
| Latest Matching Condition | The value from the most recently modified data part that matches the condition you define wins. The condition can use Power Fx, which allows you to express more complex survivorship logic based on the values and properties on each data part. |
| Latest Modified Date | The value from the record that was the last to be modified in the external system wins. |
| Maximum Value | The highest value found across the matching data parts wins. This is useful for numeric, date, or other comparable values where the greatest value should survive. |
| Minimum Value | The lowest value found across the matching data parts wins. This is useful when the smallest numeric, date, or other comparable value should survive. |
| Most Frequent Value | The value that occurs most often in the records. |
| Most Properties | The value from the record that has the most properties wins. |
| Oldest Modified Date | The value from the record that was the first to be modified in the external system wins. |
| Provider Definition | The value from the record that has the specified provider definition wins. |


### Use Latest Matching Condition for advanced survivorship logic

Use **Latest Matching Condition** when recency alone is not enough to decide which data part should provide the winning value.

With this action, CluedIn evaluates a condition against the candidate data parts. From the data parts that satisfy the condition, the most recently modified matching data part is selected.

The condition can be written using [Power Fx](/govern/rules/power-fx-formulas), which makes it possible to base survivorship on business logic rather than only on source priority or timestamps.

For example, suppose a customer golden record contains data parts from several systems, but you only want the value to survive from a data part where the `customer.status` vocabulary key is set to `Active`.

You can use a Power Fx condition such as:

```powerfx
GetVocabularyKeyValue(DataPart, "customer.status") = "Active"
```

CluedIn evaluates the formula against each candidate data part. Only data parts where `customer.status` is `Active` are considered, and the latest matching data part supplies the winning value.

You can also combine multiple checks. For example, prefer the latest data part where the customer is active and the source has marked the record as verified:

```powerfx
GetVocabularyKeyValue(DataPart, "customer.status") = "Active" &&
Lower(GetVocabularyKeyValue(DataPart, "customer.verified")) = "true"
```

Another example is to select from data parts belonging to a particular business process or source classification:

```powerfx
GetVocabularyKeyValue(DataPart, "customer.sourceTier") = "Authoritative"
```

This pattern is useful for survivorship requirements such as:

- Use the latest value only from data parts that have passed a validation check.
- Prefer the latest data part with a particular status, classification, or approval flag.
- Select values only from data parts where a required vocabulary key is populated with a specific value.
- Combine several conditions to model more complex source-governance rules.

The condition is evaluated against the data part being considered for survivorship. It receives two variables: `DataPart`, the candidate data part, and `GoldenRecord`, the golden record it belongs to. There is no `Entity` variable in this condition. Vocabulary values are text, so compare them with text such as `"true"` rather than the Boolean `true`. See [Power Fx formulas](/govern/rules/power-fx-formulas#the-context-variables).

{:.important}
If no candidate data part matches the condition, the **Latest Matching Condition** action cannot select a matching data part. Design the rule conditions so that the expected records can satisfy the expression, or use additional survivorship rules to provide an appropriate fallback.

## Actions in golden record rules

The following table contains a list of actions that you can use within golden record rules.

| Action | Description |
|--|--|
| Add Alias | Adds an alias to the record. You need to specify the alias that you want to add. |
| Add Tag | Adds a tag to the record. You need to specify the tag that you want to add. |
| Add Value | Adds a value to the vocabulary key. You can select the existing value or create a new value. Use this action when the vocabulary key doesn't contain any value. |
| Add Value with CluedIn AI | Adds a value to the property or vocabulary key according to your prompt. For example, you can check if the email address in the record is a personal address or business address. |
| Change Business Domain | Changes the business domain of the record. You can select the existing business domain or create a new business domain. |
| Delete Data Part | Deletes a data part from the golden record. You need to enter the data part ID or the origin entity code of the data part to delete. Every deletion is recorded in a separate audit log. For details, see [Delete Data Part action](#delete-data-part-action). |
| Mask Value | Applies a mask to the value. You can use this action to hide sensitive data. Note that this action will be deprecated in future releases; therefore, use the [mask action](/administer/access-control/access-control-reference#) in access control policy rules instead. |
| Normalize Date | Converts the values of the vocabulary key to ISO 8601 format (YYYY-MM-DDT00:00:00+00:00). You can enter the culture or input format to tell CluedIn that you expect dates for the specified vocabulary key to be in a certain way. If you don't enter the culture or input format, CluedIn will analyze the values and determine their date format on its own before converting them to ISO 8601 format. This action gives you more control over how dates are interpreted before they are converted to ISO 8601 format.<br> **Important!** To use this action, the **Date Time** option must be disabled in **Administration** > **Settings** > **Processing Property Data Type Normalization**. For dates that have already been converted when the **Date Time** option was enabled, the Normalize Date rule action has no effect at all because the dates are already normalized. |
| Remove Alias | Removes alias from the record. You need to specify the alias that you want to remove. |
| Remove All Tags | Removes all tags from the record. |
| Remove Tag | Removes a tag from the record. You need to specify the tag that you want to remove. |

## Delete Data Part action

The **Delete Data Part** action removes a data part from a golden record when a rule matches. A typical use is a source system that sends a flag, such as a `deleted` value of `true`, when a record must no longer contribute to the golden record. Instead of calling the REST API to delete the data part, you create a data part rule whose condition checks the flag and whose action is **Delete Data Part**.

### Choose the data part to delete

The action has one setting, **Data Part ID or Origin Entity Code**. It decides which data part is deleted:

| Value | Data part that is deleted |
|--|--|
| Empty | In a data part rule, every data part that comes from the same record as the data part that matched the rule, that is, every data part with the same origin entity code. Golden record rules require a value. |
| A whole number, such as `42` | Only the data part with that data part ID. |
| Any other text, such as `/Customer#Salesforce:0015g00000ABC` | Every data part whose origin entity code is exactly this value. Codes are case-sensitive. Merge data parts are never matched this way. |

You can use tokens in the value, for example to build the origin entity code from a vocabulary key of the record that sent the flag.

The action only deletes data parts that can also be deleted manually. It never deletes a merge data part, the last data part that carries the golden record's origin entity code, or a data part whose removal would leave a merge data part with fewer than two references.

### When the data part is deleted

The data part is not deleted while the rule runs. Once CluedIn has saved the golden record that the rule matched, it starts a job named **Delete data part by rule** for that golden record, and the job deletes the data part. This means the deletion also works for the record that brought the flag in: it is first added to the golden record, then deleted together with the other data parts of the same record. If that record is not part of any other golden record, it becomes a golden record of its own, and its only data part cannot be deleted, so the audit log shows `NotAllowed`.

Only processing that saves the golden record deletes anything. Rule previews, the explain log, and the checks that CluedIn runs before reprocessing a golden record never delete a data part or write to the audit log.

### Data part deletion audit log

Each time the job runs, CluedIn writes an entry to the data part deletion audit log for every data part that it deleted or could not delete. The deletion is recorded there and not in the golden record's **History**, so the entry remains after the data part is gone. Each entry contains:

| Field | Description |
|--|--|
| `CreatedAt` | When the outcome was recorded. |
| `EntityId` | The golden record. Empty if no golden record contained the record that matched the rule when the job was started. |
| `DataPartIdentifier` | The data part ID or origin entity code that the action resolved, after tokens are replaced. |
| `DataPartId` and `DataPartOriginEntityCode` | The data part that the outcome is about, when a data part matched. |
| `RuleId` and `RuleName` | The rule that triggered the action. |
| `RuleActionName` | The action, `Delete Data Part`. |
| `Status` | `Succeeded`: the data part was deleted. `Failed`: the golden record could not be saved without the data part. `NotFound`: no data part matched, or the golden record no longer existed, for example because it was merged into another golden record, and nothing was deleted. `NotAllowed`: the data part cannot be deleted, for one of the reasons above, and nothing was deleted. |
| `Message` | Why the data part was not deleted, or confirmation that it was. |

To read the audit log, call `GET /api/datapartdeletionauditlog` as a user that has access to the rule builder. The newest entries come first. You can filter the entries with the `entityId`, `ruleId` and `status` query parameters, and page through them with `page` (zero-based) and `take` (at most 500 entries).

```bash
curl "https://<organization>.<domain>/api/datapartdeletionauditlog?entityId=0f8fad5b-d9cb-469f-a165-70867728950e&take=20" \
  -H "Authorization: Bearer <access token>"
```

The response contains the page of entries in `Items` and the number of entries that match the filters in `Total`:

```json
{
  "Items": [
    {
      "Id": "8f4a4b63-715c-4836-bf56-2d10524265ea",
      "CreatedAt": "2026-12-19T06:09:35.1225544+00:00",
      "EntityId": "0f8fad5b-d9cb-469f-a165-70867728950e",
      "DataPartIdentifier": "/DemoCustomer#erp:911",
      "DataPartId": 9,
      "DataPartOriginEntityCode": "/DemoCustomer#erp:911",
      "RuleId": "a43174a3-5fb5-4c5a-bed2-6a08a6369efa",
      "RuleName": "Delete flagged ERP records",
      "RuleActionName": "Delete Data Part",
      "Status": "Succeeded",
      "Message": "Deleted the data part"
    }
  ],
  "Total": 1
}
```

{:.important}
If the record with the flag stays in the golden record after the other data part is deleted, the rule matches again each time the golden record is processed. Each of these runs writes a `NotFound` entry, because the data part is already gone. To avoid this, leave **Data Part ID or Origin Entity Code** empty so that the record with the flag is deleted together with its other versions.

