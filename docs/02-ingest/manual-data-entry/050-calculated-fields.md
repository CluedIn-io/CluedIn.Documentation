---
layout: cluedin
title: Calculated fields
parent: Manual data entry
grand_parent: Ingest
nav_order: 50
permalink: /ingest/manual-data-entry/calculated-fields
content_type: reference
last_modified: 2026-11-30
---

## On this page
{: .no_toc .text-delta }
- TOC
{:toc}

A **Calculated (formula)** form field takes its value from the other fields of the record, through a formula written as in Microsoft Excel. For example, a **Display name** field with the formula `=[Name] & " (" & UPPER([City]) & ")"` shows `Harbour Supplies (BRISBANE)`.

The value is shown, read-only, in the **Form** and **Tabular** views of a session as soon as the fields it uses have values, and on [remote links](/ingest/manual-data-entry/remote-links). When the records are added to CluedIn, the value is computed again, so it always matches the formula: a value typed in or pasted for a calculated field is ignored. A calculated field can't be required and has no validation rules.

To add one, create a form field, select **Calculated (formula)** as its **Form Field Type**, and then enter the **Formula**. The formula is checked as you type it, and the list of fields and functions you can use is shown under it.

![The Formula of a calculated Notes field, =[Name] & " (" & UPPER([City]) & ", " & TEXT([Founded], "yyyy") & ")", with the fields and functions that can be used listed below it]({{ "/assets/images/integration/manual-data-entry/manual-data-entry-calculated-field.png" | relative_url }})

## Writing a formula

| Part | Example | Notes |
|--|--|--|
| Another field | `[First name]`, `[contact.email]` | The field's label or its vocabulary key, in square brackets, ignoring case. A calculated field can use another one, but not itself. |
| Text | `"Pty Ltd"` | In double quotes. Write `""` for a quote inside text. |
| Number, true/false | `12.5`, `TRUE`, `FALSE` | |
| Join text | `[First name] & " " & [Last name]` | Or `CONCAT(...)`. |
| Arithmetic | `[Quantity] * [Price]`, `2 ^ 3` | `+`, `-`, `*`, `/`, `^`. |
| Compare | `[Country] = "Australia"`, `[Age] >= 18` | `=`, `<>`, `<`, `<=`, `>`, `>=`. Text compares ignoring case; numbers as numbers. |

The `=` at the start is optional. As in Excel, an empty field is `""` in text and `0` in arithmetic. Dates are written `YYYY-MM-DD`, as date fields hold them.

If the formula fails for a record—for example, a field holds text where a number is expected—the field shows the Excel error (`#VALUE!`, `#DIV/0!`, `#NAME?`, `#REF!`, `#N/A`) and its message, and the record gets an empty value. Use `IFERROR` to give another value instead.

## Functions

| Function | What it returns |
|--|--|
| `CONCAT(a, b, ...)`, `CONCATENATE(a, b, ...)` | The values joined together. |
| `TEXTJOIN(separator, ignore_empty, a, b, ...)` | The values joined with a separator, leaving out empty ones when `ignore_empty` is `TRUE`. |
| `LEFT(text, [count])`, `RIGHT(text, [count])` | The first or last characters (one by default). |
| `MID(text, start, count)` | `count` characters from position `start` (the first is 1). |
| `LEN(text)` | The number of characters. |
| `UPPER(text)`, `LOWER(text)`, `PROPER(text)` | The text in capitals, in lower case, or with each word capitalized. |
| `TRIM(text)` | The text without spaces at either end, and single spaces between words. |
| `SUBSTITUTE(text, old, new, [instance])` | The text with `old` replaced by `new` (every time, or only the given occurrence). |
| `REPLACE(text, start, count, new)` | The text with `count` characters from `start` replaced by `new`. |
| `FIND(find, text, [start])`, `SEARCH(find, text, [start])` | The position of `find` in the text: `FIND` matches case, `SEARCH` ignores it. |
| `EXACT(a, b)` | Whether two texts are the same, matching case. |
| `REPT(text, count)` | The text repeated. |
| `TEXT(value, format)` | A number or date as text: number formats such as `0`, `0.00`, `#,##0.00`, `0%`, and date formats made of `yyyy`, `yy`, `mm`, `m`, `dd`, `d` (for example `dd/mm/yyyy`). |
| `VALUE(text)` | The text as a number. |
| `IF(condition, value_if_true, [value_if_false])` | One value or the other. |
| `IFS(condition1, value1, condition2, value2, ...)` | The value of the first condition that is true. |
| `IFERROR(value, value_if_error)` | The value, or another one when it fails. |
| `AND(...)`, `OR(...)`, `NOT(value)` | Logic. |
| `ISBLANK(value)`, `ISNUMBER(value)`, `ISTEXT(value)` | Whether a value is empty, a number, or text. |
| `SUM(...)`, `AVERAGE(...)`, `MIN(...)`, `MAX(...)` | Totals and extremes of the values. |
| `ROUND(number, [digits])`, `ROUNDUP(...)`, `ROUNDDOWN(...)`, `INT(number)` | Rounding. |
| `ABS(number)`, `MOD(number, divisor)` | The absolute value, and the remainder. |
| `TODAY()`, `NOW()` | Today's date (`YYYY-MM-DD`), and the date and time. |
| `DATE(year, month, day)` | A date (`YYYY-MM-DD`). |
| `YEAR(date)`, `MONTH(date)`, `DAY(date)` | Parts of a date. |

## Examples

| Formula | Result |
|--|--|
| `=TEXTJOIN(", ", TRUE, [Street], [City], [Postal code])` | `12 Wharf St, Brisbane, 4000` |
| `=PROPER([First name]) & " " & UPPER([Last name])` | `Ada LOVELACE` |
| `=IF([Country] = "Australia", "AU", LEFT(UPPER([Country]), 2))` | `AU` |
| `=TEXT([Quantity] * [Unit price], "#,##0.00")` | `1,234.50` |
| `=YEAR(TODAY()) - YEAR([Founded])` | The company's age in years |
