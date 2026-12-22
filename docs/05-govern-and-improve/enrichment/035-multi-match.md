---
layout: cluedin
title: Multi-match enrichment
parent: Enrichment
grand_parent: Govern & improve
nav_order: 35
permalink: /govern/enrichment/multi-match
content_type: how-to
redirect_from: ["/preparation/enricher/multi-match"]
---

## On this page
{: .no_toc .text-delta }
- TOC
{:toc}

This article explains how to review and process multiple enrichment candidates for the same golden record.

## About multi-match enrichment

Some enrichers can return more than one possible match for a golden record. Instead of immediately applying a candidate, CluedIn stores the candidates as matches for review. Multi-match enrichment lets you compare those candidates with the enriched record and decide which matches to approve, reject, or revoke.

{:.note}
If an enricher returns only one match for a golden record, that match does not appear on the **Matches** tab. Instead, the enriched data appears directly on the **Preview** tab.

## Review matches

1. On the navigation pane, go to **Preparation** > **Enrich**.

1. Open the required enricher and select the **Matches** tab.

1. In the **Enriched records** list, select the record whose candidates you want to review.

   The matches table displays the candidates for the selected enriched record.

   ![Matches tab of a Companies House enricher: Enriched records list with statuses on the left, and the matches table with Compare links, Status and Comparison score for the selected record]({{ "/assets/images/preparation/enricher/multi-match/multi-match-table.png" | relative_url }})
   {: .documentation-screenshot}

1. Review the values returned by each candidate. Use **Compare** to open the comparison view, where you can inspect the source and candidate values side by side.

   ![Comparison view for ABF Grain Products Ltd: candidate cards with scores at the top, and source and match values side by side for Identifier, Name and Address]({{ "/assets/images/preparation/enricher/multi-match/multi-match-comparison-view.png" | relative_url }})
   {: .documentation-screenshot}

1. Select one or more candidates and choose **Approve**, **Reject**, or **Revoke**.

   - **Approve** accepts the selected match or matches.
   - **Reject** marks the selected match or matches as unsuitable.
   - **Revoke** removes a previous approval or rejection and returns the match to review.

   Rejecting or revoking a candidate also removes that candidate's data from the **Preview** tab.

   Removing that data doesn't start a new enrichment of the golden record, so the same candidates don't come straight back for review. To look for new candidates for the record, [trigger enrichment](/govern/enrichment/add-enricher#trigger-enrichment).

{:.note}
Only enrichers with **Allow Select Multiple Matches** enabled in their settings allow multiple candidates for the same golden record to be selected.

## Enriched record statuses

The status shown in the **Enriched records** list summarizes the statuses of all candidates for that record.

| Status            | Description                                                                                              |
| ----------------- | -------------------------------------------------------------------------------------------------------- |
| **Needs review**  | The enriched record has candidates that still require a manual decision.                                 |
| **Auto-selected** | At least one candidate was auto-selected. You can still review and change the decisions.                 |
| **Approved**      | All reviewed candidates were approved.                                                                   |
| **Rejected**      | All reviewed candidates were rejected.                                                                   |
| **Reviewed**      | The enriched record has a mixture of decisions, or both reviewed and pending candidates.                 |
| **Conflicted**    | The enriched record has conflicting selected candidates. Review the candidates and resolve the conflict. |

## Match statuses

Each candidate in the matches table has its own status.

| Status            | Description                                                                                                                                       |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| **New**           | The candidate has not yet been reviewed.                                                                                                          |
| **Auto-selected** | CluedIn selected the candidate automatically. You can still review and change the decision.                                                       |
| **Approved**      | The candidate was approved.                                                                                                                       |
| **Rejected**      | The candidate was rejected and is not auto-selected again, even if it matches an auto-select condition.                                           |
| **Conflicted**    | More than one candidate was selected where the enricher does not allow multiple selected matches. Review the candidates and resolve the conflict. |

## Filter enriched records

Use the filter above the **Enriched records** list to find records by their aggregate status.

1. Select the filter icon next to the **Search enriched record** field.

1. Under **Group status**, select one or more statuses to show only the matching enriched records.

   The number next to each status shows how many enriched record groups have that status. **Needs review** excludes enriched records with auto-selected candidates; use **Auto-selected** to view those records.

1. Select **Reset** to clear the status filters and show all enriched records again.

![Animation: filtering the Enriched records list by status, such as Needs review or Auto-selected, and then selecting Reset to show all records]({{ "/assets/images/preparation/enricher/multi-match/multi-match-enriched-records-filter.gif" | relative_url }})
{: .documentation-screenshot}

## Compare candidates

The **Comparison** column opens the comparison view for a candidate. The comparison view shows the source values and candidate values that CluedIn used to evaluate the match.

When AI comparison is enabled for the enricher, the matches table also shows a **Comparison score**. This score is an AI-generated indication of how closely the candidate matches the enriched record. Use it as review guidance, not as the only basis for an approval decision.

![Animation: selecting Compare in the matches table to open the comparison view for a candidate, with its Comparison score]({{ "/assets/images/preparation/enricher/multi-match/multi-match-comparison.gif" | relative_url }})
{: .documentation-screenshot}

## Process all matches

To process matches for all enriched records, select the More menu next to Enriched records. If you [filter enriched records](#filter-enriched-records) by status or enter text in **Search enriched record**, the action affects only the enriched records that the list shows, including those on other pages.

![Animation: opening the More menu next to Enriched records and processing all matches, after which the records and candidates show Rejected]({{ "/assets/images/preparation/enricher/multi-match/multi-match-bulk-process.gif" | relative_url }})
{: .documentation-screenshot}

## Process all matches for an enriched record

To process all candidates for one enriched record, select the **More** menu next to that record in the **Enriched records** list. These actions apply only to the candidates for that enriched record. They do not affect candidates that belong to another enriched record.

![Animation: opening the More menu next to one enriched record and processing all of its candidates at once]({{ "/assets/images/preparation/enricher/multi-match/multi-match-process-by-record.gif" | relative_url }})
{: .documentation-screenshot}

## Purge matches

Purging permanently deletes matches from the **Matches** tab, so they no longer wait for review. Use it to clear the review queue, for example after an enrichment run returned unsuitable candidates.

1. Select the **More** menu next to **Enriched records**, and then select **Purge all**.

   ![More menu next to Enriched records with Approve all, Reject all, Revoke all and Purge all]({{ "/assets/images/preparation/enricher/multi-match/multi-match-purge-menu.png" | relative_url }})
   {: .documentation-screenshot}

1. Review what will be purged, and then select **Confirm**.

   - If no status filter is selected and **Search enriched record** is empty, the matches of every enriched record are purged.
   - If you [filter enriched records](#filter-enriched-records) by status or enter text in **Search enriched record**, only the matches of the enriched records that the list shows are purged, including those on other pages.
   - In both cases, enriched records that have approved or auto-selected matches, or records in **Preview**, are skipped.

   ![Purge confirmation: Are you sure you want to purge all matches? It says that enriched records with approved or auto-selected matches, or records in Preview, are skipped]({{ "/assets/images/preparation/enricher/multi-match/multi-match-purge-confirm.png" | relative_url }})
   {: .documentation-screenshot}

   The purge runs in the background, and a progress bar next to **Enriched records** shows how it is going. You can keep working on the page while it runs.

   ![Progress bar next to Enriched records showing Purging matches 0%]({{ "/assets/images/preparation/enricher/multi-match/multi-match-purge-progress.png" | relative_url }})
   {: .documentation-screenshot}

   When it finishes, a message tells you that the purge is done and reminds you that enriched records with approved or auto-selected matches, or records in **Preview**, are never purged. The purged records disappear from the **Enriched records** list. If you leave or reload the page while the purge runs, the progress bar shows again when you come back. If you stop the purge, the matches purged before it stopped stay deleted.

   ![Message: Purge finished. Enriched records that have approved or auto-selected matches, or records in Preview, are never purged.]({{ "/assets/images/preparation/enricher/multi-match/multi-match-purge-finished.png" | relative_url }})
   {: .documentation-screenshot}

To purge the matches of a single enriched record, select the **More** menu next to that record in the **Enriched records** list, select **Purge all**, and then select **Confirm**. Only that record's matches are purged, whatever status filter is selected. This purge runs immediately, and a message shows how many matches were purged.

Purging deletes only the matches; it doesn't change golden records. Purged matches cannot be restored. They don't come back on their own: only a new enrichment of the records can produce matches again, for example when you [trigger enrichment](/govern/enrichment/add-enricher#trigger-enrichment) or when a golden record changes. Each purge that deletes matches is recorded in the enricher's audit log.

Enriched records that have approved or auto-selected matches, or records in the enricher's **Preview** tab, are skipped. The data of an approved match is in **Preview** and in your golden records, and purging the match would leave that data there without the match that brought it. A purge of all or filtered matches purges the other enriched records and skips those ones. For a single enriched record, **Purge all** is unavailable while it has approved or auto-selected matches, or records in **Preview**; point to it to see why. **Purge all** next to **Enriched records** is unavailable when only the **Auto-selected** filter or only the **Approved** status filter is selected, because every record listed then has matches that are never purged.

To purge the matches of a skipped record, [revoke](#review-matches) its approved or auto-selected matches first. Revoking removes their data from **Preview** and from the golden record without starting a new enrichment, so the matches don't come back. Once the records are gone from **Preview**, purge again. Deleting the records from **Preview** yourself isn't enough: it doesn't remove their data from the golden record.

![More menu of an enriched record with Purge all unavailable, and the tooltip: This enriched record has approved or auto-selected matches. Revoke them first to purge its matches.]({{ "/assets/images/preparation/enricher/multi-match/multi-match-purge-record-approved.png" | relative_url }})
{: .documentation-screenshot}

![More menu next to Enriched records with the Auto-selected filter selected: Purge all is unavailable, and the tooltip says that only enriched records with approved or auto-selected matches are listed]({{ "/assets/images/preparation/enricher/multi-match/multi-match-purge-all-filtered.png" | relative_url }})
{: .documentation-screenshot}

{:.important}
Enrichment that is already running when you purge can still add matches after the purge finishes. If matches come back right after a purge, wait for the enrichment to finish and purge again.

You also can't purge matches while matches of the enricher are being approved, rejected, revoked, or purged for all enriched records, and you can't approve, reject, or revoke matches, whether all of them or only some, while they are being purged; wait for that process to finish.

{:.note}
**Purge all** is available only to users who can edit the enricher, that is, users with at least the Consulted access level for the **Enrichment** claim. See [Claims](/administer/users-and-roles/claims).

## Configure multi-match settings

To configure multi-match behavior, open the enricher and select the settings icon on the **Matches** tab.

| Setting                            | Description                                                                                                                                                                                                                                                                          |
| ---------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Allow Select Multiple Matches**  | Allows users to select more than one candidate for the same golden record. Leave this disabled when only one candidate can be approved.                                                                                                                                              |
| **Auto-select Matches**            | Enables rule-based automatic selection of the best matching candidate.                                                                                                                                                                                                               |
| **Auto-select Matches Conditions** | Defines the rules a candidate must satisfy before CluedIn automatically selects it. This setting is available when **Auto-select Matches** is enabled. For details, see [Configure Auto-select Matches Conditions](#configure-auto-select-matches-conditions).                       |
| **Auto-select Matches using AI**   | Uses an AI model to evaluate the available candidates and select the most likely match. AI evaluation also provides the comparison content and score shown in the matches table. For details, see [Configure Auto-select Matches using AI](#configure-auto-select-matches-using-ai). |
| **Endpoint**                       | Selects the AI endpoint that evaluates the candidates. This setting is available when **Auto-select Matches using AI** is enabled.                                                                                                                                                   |
| **Prompt**                         | Provides instructions for the AI evaluation, including the important fields and selection criteria. This setting is available when **Auto-select Matches using AI** is enabled.                                                                                                      |

Auto-selected candidates can still be reviewed and changed in the **Matches** tab. Configure the rules or prompt carefully and use the comparison view to validate the results before relying on automatic selections.

## Configure Auto-select Matches Conditions

Use **Auto-select Matches Conditions** to define the rules a candidate must meet before CluedIn selects it automatically.

1. In **Matches Settings**, enable **Auto-select Matches**.

1. Under **Auto-select Matches Conditions**, add the conditions that identify a suitable candidate.

1. Save the settings.

CluedIn evaluates the conditions for the available candidates and automatically selects the best matching candidate when the conditions are met. Review auto-selected candidates in the **Matches** tab and adjust the decision when needed.

![Matches Settings with Auto-select Matches turned on and three or conditions on companyNumber and companies2.regNumber; Auto-select Matches using AI is off]({{ "/assets/images/preparation/enricher/multi-match/multi-match-auto-select-condition-settings.png" | relative_url }})
{: .documentation-screenshot}

### Example Auto-select Conditions

- Auto-select when the Matches `companyNumber` column equals `00079590`.

![Auto-select condition: Match Column companyNumber Equals the literal value 00079590]({{ "/assets/images/preparation/enricher/multi-match/multi-match-auto-select-condition-3.png" | relative_url }})
{: .documentation-screenshot}

- Auto-select when the Matches `companyNumber` column equals the golden record's `companies2.regNumber` value.

![Auto-select condition: Match Column companyNumber Equals the golden record vocabulary key companies2.regNumber]({{ "/assets/images/preparation/enricher/multi-match/multi-match-auto-select-condition-2.png" | relative_url }})
{: .documentation-screenshot}

- Auto-select when the golden record's `companies2.regNumber` value equals the Matches `companyNumber` column.

![Auto-select condition: Vocabulary companies2.regNumber Equals the value {column:companyNumber}]({{ "/assets/images/preparation/enricher/multi-match/multi-match-auto-select-condition-1.png" | relative_url }})
{: .documentation-screenshot}

## Configure Auto-select Matches using AI

Use **Auto-select Matches using AI** when an AI model should evaluate the available candidates and select the most likely match.

1. In **Matches Settings**, enable **Auto-select Matches using AI**.

1. Select the AI **Endpoint** to use for the evaluation. To reduce repeat AI requests and associated costs, choose an endpoint with a longer cache duration when you expect to evaluate the same records more than once.

1. Enter a **Prompt** that describes how the AI should compare the source record and candidates. Include the fields that matter most and any selection criteria.

1. Save the settings.

AI evaluation produces comparison content and a comparison score for the candidate. Use the score as review guidance and verify the result in the comparison view before relying on an automatic selection.

![Matches Settings with Auto-select Matches using AI turned on, the CluedIn-Mini Balanced endpoint selected, and a prompt setting matching priority and field mappings]({{ "/assets/images/preparation/enricher/multi-match/multi-match-auto-select-ai-settings.png" | relative_url }})
{: .documentation-screenshot}

### Example AI Prompt for Companies House

This prompt tells the AI how to map golden record properties to Matches columns when comparing a source record with a candidate.

```text
The matching priority is:
1. CompanyNumber
2. CompanyName
3. Address

Field name mappings between Source and Matches:
- {Vocabulary:companies2.regNumber}: companyNumber
- {Vocabulary:companies2.debtorName}: companyName
- Address group:
  - Source: {Vocabulary:companies2.addr1}, {Vocabulary:companies2.addr2}, {Vocabulary:companies2.addr3}, {Vocabulary:companies2.addr4}, {Vocabulary:companies2.postcode}
  - Candidate: address+registeredOfficeAddressLine1,address+registeredOfficeAddressLine2,address+registeredOfficeLocality,address+registeredOfficePostalCode
```

## Recommended review workflow

1. Enable the enricher and trigger the enrichment.

1. Review the **Matches** tab and enable **Auto-select Matches** if needed.

1. When available, review the comparison score and the properties used for comparison to confirm that the evaluation is appropriate.

1. Approve the appropriate candidate or candidates, and reject unsuitable candidates.

1. Use **Revoke** when a previous decision needs to be reconsidered.
