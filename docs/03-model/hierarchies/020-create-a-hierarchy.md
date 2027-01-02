---
layout: cluedin
title: Create a hierarchy
parent: Hierarchies
grand_parent: Model
nav_order: 20
permalink: /model/hierarchies/create-a-hierarchy
content_type: how-to
redirect_from: ["/management/hierarchy-builder/create-a-hierarchy"]
source_path: docs/080-management/hierarchy-builder/020-create-a-hierarchy.md
---

## On this page
{: .no_toc .text-delta }
- TOC
{:toc}

In this article, you will learn about various options for creating a hierarchy.

Key terms:

- Node – an individual golden record within a hierarchy. Nodes are the building blocks of hierarchies, and they can be linked together to form parent-child relationships, creating a structured view of data.

- Top-level root – the highest node in the hierarchy. This node acts as the primary parent or the starting point from which all other nodes branch out.

There are several ways to create a hierarchy:

- [Create a hierarchy manually](#create-a-hierarchy-manually) – choose this option if you want to build a hierarchy from scratch by dragging golden records to the project canvas.

- [Create a hierarchy based on relations](#create-a-hierarchy-based-on-relations) – choose this option if you want to leverage the existing relations between golden records and visualize them in the hierarchy.

- [Create hierarchies from a recipe](#create-hierarchies-from-a-recipe) – choose this option if you want to create many hierarchies at once, one for each golden record that has a complete chain of relations across several business domains.

{: .important }
After you save a hierarchy project, the hierarchy remains static. If any changes are made to the relations or edges outside of the hierarchy project, these changes do not become reflected in the hierarchy. To refresh node details such as the name and business domain, see [Sync entities](/model/hierarchies/work-in-a-hierarchy-project#sync-entities).

## Create a hierarchy manually

Creating a hierarchy manually gives you the possibility to build it from scratch, regardless of any existing relations between golden records.

**To create a hierarchy manually**

1. On the navigation pane, go to **Management** > **Hierarchy Builder**.

1. In the upper-left corner of the **Hierarchy Builder** page, select **Create Hierarchy**.

    The **Create Hierarchy** pane opens on the right side of the page.

1. On the **General** tab of the **Create Hierarchy** pane, do the following:

    1. Enter the name of the hierarchy. To make it easier to identify the hierarchy, consider using concepts that define the relations between the elements in the hierarchy (for example, Manager-Employee).

    1. (Optional) Select the business domain of golden records that will be loaded to the hierarchy project. If you don't select the business domain, all golden records will be loaded to the hierarchy project.

    1. Select **Next**.

        ![General tab of the Create Hierarchy pane with a hierarchy name entered and TrainingCompany selected as the business domain](/assets/images/management/hierarchy-builder/create_hierarchy_manually_general_tab.png)

1. On the **Hierarchy configuration** tab, do the following:

    1. In **Hierarchy starting point**, select **Blank**.

    1. Select **Create**.

       ![Hierarchy configuration tab of the Create Hierarchy pane with Blank selected as the Hierarchy starting point](/assets/images/management/hierarchy-builder/create_hierarchy_manually_configuration_tab.png)

1. Build the hierarchy by dragging the golden records from the left pane to the project canvas.

    ![Animation: dragging golden records from the left pane onto the hierarchy project canvas to build the hierarchy](/assets/images/management/hierarchy-builder/create-hierarchy-manual-2.gif)

    You can load golden records of other entity types and add them to the hierarchy as well. To learn more, see [Work in a hierarchy project](/model/hierarchies/work-in-a-hierarchy-project).

1. To save your changes, in the upper-right corner of the page, select **Save**.

    Now, when you go the **Hierarchies** tab of any golden record from the hierarchy, you can view the created hierarchy.

    {: .important }
    After you save the hierarchy project, the hierarchy remains static. If any changes are made to the relations or edges outside of the hierarchy project, these changes do not become reflected in the hierarchy. To refresh node details such as the name and business domain, see [Sync entities](/model/hierarchies/work-in-a-hierarchy-project#sync-entities).

1. To create actual edges between the entities as you have designed in the project, in the upper-right corner of the page, select **Publish**. Then, confirm that you want to publish the hierarchy.

    Now, when you go to any golden record from the hierarchy, you can view the following:

    - **Relations** tab – displays the relations between the golden record and other elements of the hierarchy.

    - **History** tab – displays records about new relations added to the golden record.

## Create a hierarchy based on relations

Sometimes your data has natural hierarchies that are represented as relations. You can leverage such relations and create hierarchies automatically.

**To create a hierarchy based on relations**

1. On the navigation pane, go to **Management** > **Hierarchy Builder**.

1. In the upper-left corner of the **Hierarchy Builder** page, select **Create Hierarchy**.

    The **Create Hierarchy** pane opens on the right side of the page.

1. On the **General** tab of the **Create Hierarchy** pane, do the following:

    1. Enter the name of the hierarchy. To make it easier to identify the hierarchy, consider using concepts that define the relations between the elements in the hierarchy (for example, Organization-Project).

    1. Select the business domain of golden records that will be loaded to the hierarchy project. If you don't select the business domain, all golden records will be loaded to the hierarchy project.

    1. Select **Next**.

    ![General tab of the Create Hierarchy pane with the name Group-Company entered and the Business domain field empty](/assets/images/management/hierarchy-builder/create_hierarchy_from_relations_general_tab.png)

1. On the **Hierarchy configuration** tab, in **Hierarchy starting point**, select **From existing relations**.

    ![Hierarchy configuration tab with From existing relations selected, showing the Relation type, Edge direction and top-level options](/assets/images/management/hierarchy-builder/create_hierarchy_from_relations_configuration_tab_from_relations_option.png)

1. In **Relation type**, select the edge type that represents relations between golden records that will be loaded to the hierarchy project. The edge types available depend on the business domain selected on the **General** tab.

1. In **Edge direction**, review the way in which hierarchy relations between golden records will be generated. The edge direction is selected automatically based on the edge type selected in the previous step.

1. In **Top level configuration**, select how you want to define top-level roots:

    - **Manually** – you will need to define the top-level roots manually.

    - **Automatically** – top-level roots will be identified automatically based on the existing relations sets between the golden records that will be loaded to the hierarchy project.

1. In **Multiple or single top-level hierarchy**, select the option for generating the hierarchy in case of multiple top-level roots:

    - **Single hierarchy project** – all hierarchies from top-level roots will be generated in one hierarchy project.

    - **Multiple hierarchy projects** – each hierarchy from a top-level root will be generated in a separate hierarchy project.

1. Select **Create**.

    ![Hierarchy configuration tab with relation type /CompanyOf, Incoming edge direction, Automatically top level and Single hierarchy project selected](/assets/images/management/hierarchy-builder/create_hierarchy_from_relations_configuration_tab.png)

    The number of hierarchy projects that are created depends on the selected **Multiple hierarchy projects** option. In case of **Single hierarchy project**, the hierarchy project opens right away, and you can review and modify it as needed. In case of **Multiple hierarchy project**, you need to open each project to review and modify it as needed. You can load golden records of other entity types and add them to the hierarchy as well. To learn more, see [Work in a hierarchy project](/model/hierarchies/work-in-a-hierarchy-project).

1. Modify the created hierarchy as needed. Then, in the upper-right corner of the page, select **Save**.

    Now, when you go the **Hierarchies** tab of any golden record from the hierarchy, you can view the created hierarchy.

    {: .important }
    After you save the hierarchy project, the hierarchy remains static. If any changes are made to the relations or edges outside of the hierarchy project, these changes do not become reflected in the hierarchy. To refresh node details such as the name and business domain, see [Sync entities](/model/hierarchies/work-in-a-hierarchy-project#sync-entities).

1. To create actual edges between the entities as you have designed in the project, select **Publish** in the upper-right corner of the page. Then, confirm that you want to publish the hierarchy.

    Now, when you go to any golden record from the hierarchy, you can view the following:

    - **Relations** tab – displays the relations between the golden record and other elements of the hierarchy.

    - **History** tab – displays records about new relations added to the golden record.

## Create hierarchies from a recipe

A recipe describes a multi-level relationship pattern: the business domain of each level, and the relation type that leads from one level to the next. For example:

`/UltimateParent` —`/hasFinanceVendor`→ `/FinanceVendor` —`/hasWholeSaler`→ `/Wholesaler` —`/hasContractVendor`→ `/ContractVendor`

CluedIn creates one hierarchy for each golden record of the first level (the root) that has **at least one** related golden record on every level of the recipe. Roots with a broken chain are skipped—for example, an ultimate parent that has a finance vendor, but no wholesaler behind it. Inside each hierarchy, only the complete chains are kept: a branch that stops before the last level is left out.

**To create hierarchies from a recipe**

1. On the navigation pane, go to **Management** > **Hierarchy Builder**.

1. In the upper-left corner of the **Hierarchy Builder** page, select **Create** > **Create from recipe**.

    The **Create hierarchies from recipe** pane opens on the right side of the page.

1. In **Hierarchy name**, enter the name that each hierarchy starts with. Each hierarchy is named after it, followed by the name of its root golden record (for example, _Supply chain - Acme Holdings_). If several roots have the same name, a number is added to tell them apart.

1. (Optional) In **Folder**, select the folder to create the hierarchies in.

1. In **Levels**, define the recipe from the root down. For each level, do the following:

    1. In **Business domain**, select the business domain of the golden records on this level.

    1. For every level except the last one, in **Relation type**, select the edge type that leads to the next level, and in **Edge direction**, select whether the edge points from this level to the next one (**Outgoing**) or from the next level to this one (**Incoming**).

    To add a level, select **Add level**. To remove a level, select the delete icon on it. A recipe needs at least two levels.

    The recipe is summarized below the levels, so that you can check the whole chain at a glance.

1. Select **Preview**. CluedIn shows how many root golden records qualify, how many are skipped and at which level they stop, and the names of the qualifying roots.

    ![Create hierarchies from recipe pane with a four-level recipe and its preview, showing 2 of 4 root records qualifying](/assets/images/management/hierarchy-builder/create_hierarchies_from_recipe_preview.png)

1. Select **Create hierarchies**. When the hierarchies are created, the pane shows a summary of how many hierarchies were created, how many roots were skipped because of a missing level, and any hierarchy that could not be created (for example, because a hierarchy with the same name already exists). Select a hierarchy in the summary to open it, or select **Done**.

    ![Summary of the recipe after creation, with 2 hierarchies created and 2 roots skipped because of missing levels](/assets/images/management/hierarchy-builder/create_hierarchies_from_recipe_result.png)

    The hierarchies are created as drafts. You can review and modify each of them, and then publish it, as described in [Work in a hierarchy project](/model/hierarchies/work-in-a-hierarchy-project).

    The recipe is saved, so that you can run it again later to [find new hierarchies](#find-new-hierarchies-from-a-saved-recipe). Recipe names are unique: to run a recipe again, use **Find new hierarchies** rather than creating it again with the same name.

{: .note }
The number of hierarchies that one recipe can create is limited by the **Max Number of Multi Projects from Top Roots** organization setting (50 by default). If the recipe matches more roots than that, no hierarchies are created; make the recipe more specific, or ask your administrator to raise the limit.

### Find new hierarchies from a saved recipe

The hierarchies created from a recipe stay as they are: new data does not change them. When new data completes the chain of a root golden record that was skipped before—for example, a contract vendor is added behind a wholesaler—run the saved recipe again to create hierarchies for such roots. CluedIn creates hierarchies only for roots that do not have one from the recipe yet; the hierarchies it created before are not changed.

**To find new hierarchies from a saved recipe**

1. On the navigation pane, go to **Management** > **Hierarchy Builder**.

1. In the upper-left corner of the **Hierarchy Builder** page, select **Create** > **Find new hierarchies**.

1. In **Recipe**, select the saved recipe. The pane shows the recipe, how many hierarchies have been created from it, and when it was last run.

1. Select **Find new**. CluedIn shows how many root golden records qualify now and do not have a hierarchy from the recipe yet, how many already have one, and the names of the new roots.

    ![Find new hierarchies pane for the Supply chain recipe, with 1 new root record qualifying and 2 that already have a hierarchy](/assets/images/management/hierarchy-builder/find_new_hierarchies_from_recipe.png)

1. Select **Create new hierarchies**. A hierarchy is created for each new root, and the pane shows a summary.

If you delete a hierarchy that was created from a recipe, its root counts as new again the next time you find new hierarchies. To delete a saved recipe, select it, and then select **Delete recipe**. The hierarchies created from it are kept.

