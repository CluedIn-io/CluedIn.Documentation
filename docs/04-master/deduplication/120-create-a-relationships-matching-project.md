---
layout: cluedin
title: Create a Relationships matching project
parent: Deduplication
grand_parent: Master
nav_order: 120
permalink: /master/deduplication/create-a-relationships-matching-project
content_type: how-to
---

## On this page
{: .no_toc .text-delta }
- TOC
{:toc}

Create a Relationships matching project when records should be connected, but your data has no reliable key to connect them with. The project compares records using matching rules, and creates a relationship (an edge) between the records that match.

A Relationships matching project runs in one of two matching modes:

- **Pairwise** compares each source record with the records of a target business domain, and links it to the ones it matches. For example, you can link each Transaction to the Product that has the same **Name**, even when the Transaction's SKU doesn't match the Product's SKU.
- **Householding** groups the source records that share the same values under a rule, and links every record in a group to one record of the target business domain. For example, if several People share the same **Address**, you can link each of them to one House record. When no House record exists for that address yet, the project can create one.

## Prerequisites

- The **Deduplication Project Management** claim, which covers creating and editing a Relationships matching project. See [Claims](/administer/users-and-roles/claims#management).
- Source records with the values your rules compare on, such as an address vocabulary key on your People.

## Inputs

The project:

| Field | Required | What it accepts | Example |
|--|--|--|--|
| **Name** | Required | A name that helps you find the project later. | `People to House` |
| **Description** | Optional | A description of the project. | `Group people who live at the same address` |
| **Folder** | Optional | A folder to organize the project in. | `Householding` |
| **Source business domain** | Required | One or more business domains whose records the project evaluates. | `/Person` |
| **Target business domain** | Required | The business domain of the records to link to. | `/House` |
| **Matching mode** | Required | **Pairwise** or **Householding**. | **Householding** |
| **Minimum group size** | Householding only | The smallest number of records that share the same values to form a group, from 1 to 1000. Groups with fewer records get no relationship. The default, 2, links only records that share their values with another record; 1 links every record. | `2` |
| **Create the target record when none exists** | Householding only | When no existing target record matches a group, create one from the group's values. Off by default. | On |
| **Matching strategy** | Required | **Deterministic** (exact matches only), **Probabilistic** (matches above a confidence threshold), or **AI-assisted** (Pairwise only). In Householding mode, the strategy only decides how a group is matched to an existing target record, and defaults to **Deterministic**. | **Deterministic** |
| **Relationship edge type** | Required | The type of the relationship to create. | `/LivesAt` |
| **Create relationships automatically** | Optional | Create the relationship as soon as a run finds an unambiguous match, instead of waiting for someone to approve it. See [Verify the result](#verify-the-result) for which matches count as unambiguous. | On |

Each rule:

| Field | Required | What it accepts | Example |
|--|--|--|--|
| Rule name | Required | A name for the rule. | `Same address` |
| Source field | Required | The vocabulary key or property to read from the source record. | `person.address` |
| Target field | Required | The vocabulary key or property to compare with on the target record. | `house.address` |
| **Comparison function** | Required | One of the [matching functions](/master/deduplication/deduplication-reference#matching-functions). | **Equals (ignore case)** |
| **Normalization** | Optional | Normalization functions to apply to both values before they are compared. | **Remove punctuation** |

## How Householding groups records

In Householding mode, each run:

1. Reads the rule's source fields from every record in the source business domain. It applies the rule's normalization functions, trims the values, collapses repeated spaces, and ignores letter case. For example, `1 Main St`, `1 main st` and `1  MAIN ST` (with extra spaces) all belong to the same group. Records are grouped only when these values are equal: the rule's comparison function isn't used for grouping, only for finding an existing target record.
1. Keeps only the groups that have at least the **minimum group size** records. A record that is missing a value the rule needs doesn't join any group under that rule.
1. Finds the group's target record. The project first looks for existing records in the target business domain that match the rule, using the rule's comparison function and the matching strategy. If more than one matches, the group is ambiguous: every record in it is flagged against each of them, and the matches wait for review. If none matches, the project looks for a target record it created for the same values on an earlier run. If neither exists and **Create the target record when none exists** is on, it creates one, named after the group's values and with the values copied to the rule's target fields.
1. Flags every record in the group as a match against its target record.

When a project has more than one rule, the rules are applied in order. A record joins at most one group: the first rule that puts it in a large enough group wins.

Running the project again reuses the target records it created earlier, so it never creates a second House for the same address. A record that is alone with its values, or a run where no group is large enough, creates no relationships.

If linking one group fails, for example because its target record can't be created, the run leaves that group's records unlinked and carries on with the other groups. If you cancel a run, it stops before its next group.

## Create a Relationships matching project

1. On the navigation pane, go to **Management** > **Relationships matching projects**.

1. Select **Create relationships matching project**.

1. Enter a name, and optionally a description and folder.

1. Select the source business domain and the target business domain.

1. In **Matching mode**, select **Householding** or **Pairwise**. For Householding, set the minimum group size, and choose whether to create the target record when none exists.

1. Select a matching strategy and enter the relationship edge type.

1. Choose whether to **Create relationships automatically**, and then select **Create relationships matching project**.

    ![The Householding settings of a Relationships matching project](/assets/images/management/deduplication/relationships-matching/householding-edit-panel.png)

1. On the project's **Matching rules** tab, add one or more rules: choose the source field and the target field, choose a comparison function and any normalization, and then save the rule.

1. Select **Run project**.

## Verify the result

The project's **Configuration** tab shows the matching mode and its settings.

![The configuration of a Householding project](/assets/images/management/deduplication/relationships-matching/householding-configuration.png)

After a run completes, the **Review** tab shows how many records the run evaluated, and lists the matches it found. With **Create relationships automatically** on, unambiguous matches already have the **Approved** status, and the relationships exist on the records. Otherwise, select the matches to approve, and then select **Approve selected** to create their relationships. You can also reject a match, or revert an approved match to remove its relationship.

![The matches a Householding run found and approved automatically](/assets/images/management/deduplication/relationships-matching/householding-review.png)

{:.note}
**Create relationships automatically** only approves unambiguous matches: the record has exactly one target record that qualifies. A Householding group that matches more than one existing target record, and a Pairwise match the AI picked among several, still wait for review. So does any match for a pair of records that was already approved, rejected or reverted in an earlier run, so a run never undoes a reviewer's decision. Every match that isn't approved automatically waits on the **Review** tab for someone to approve it.
