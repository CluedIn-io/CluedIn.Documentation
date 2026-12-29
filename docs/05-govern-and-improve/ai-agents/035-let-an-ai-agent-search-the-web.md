---
layout: cluedin
title: Let an AI agent search the web
parent: AI agents
grand_parent: Govern & improve
nav_order: 35
permalink: /govern/ai-agents/let-an-ai-agent-search-the-web
content_type: how-to
tags: ["management", "ai agents", "web search"]
---

## On this page
{: .no_toc .text-delta }
- TOC
{:toc}

An AI agent can search the web while its jobs run, to find public facts that are not in your data, such as the address, industry, or official name of a company. Use it for jobs that enrich or check records. Without it, the model can only use what it learned in training, which can be outdated or wrong.

## Prerequisites

- An API key for Microsoft Web IQ, from **Profile Management** in the [Web IQ portal](https://webiq.microsoft.ai/profiles), or an API key for Bing Search. If both are set, Web IQ is used. The search service charges your organization for the searches. These costs are not part of the costs and budgets of an agent in CluedIn.
- An administrator who can add the key.
- An AI agent with a job. See [Create, configure, and run an AI agent](/govern/ai-agents/create-configure-and-run-an-ai-agent).
- At least Consultant access to the **management.aiagents** claim.

{:.important}
What an agent searches for is sent to a service outside CluedIn, and can contain values of your records, such as the name of a company. The agent is told to leave personal and confidential data out of its searches, but this is not guaranteed. Don't turn on web search for agents that work on data that must not leave your organization.

## Add the API key

You only have to do this once for your organization.

1. On the navigation pane, go to **Administration** > **Azure Integration**, and then select **Copilot**.

1. In **Microsoft Web IQ API Key**, enter the key. A new key can take a few minutes before the service accepts it.

1. Select **Save**.

## Turn on web search for an agent

1. On the navigation pane, go to **AI agents**, and then select the needed agent.

1. Go to the **Settings** tab.

1. Under **Web search**, select **Let the agent search the web while its jobs run**.

1. Select **Save**.

The setting applies to all jobs of the agent. You can turn it off at any time, which also stops the searches of a run in progress.

## Ask for the facts you need

In the prompt of the job, say what the agent has to look up, and which property the result belongs in. For example:

*For each company, look up its headquarters on the web, and propose the country for the property company.country. Leave it out when you can't find it.*

The agent decides itself when to search. It can search up to 10 times for each batch of records, so a job with many batches can make many searches. If a job needs several searches for each record, use **Sampling**, or fewer records, to see first how far that gets.

## Verify the result

1. Test or run the job, and then go to its **Runs** tab.

1. Select the run, and then select **Timeline**. Each search is a step, with what the agent searched for and the pages it found.

1. Review the results. When a value comes from the web, the agent is asked to name the page in its reason. Open the page to check it.

## What this changes

- Only the settings of the agent. The change is recorded in the audit log.
- Searching the web changes no golden records. The agent makes suggestions, which are reviewed in the same way as those of any other job. If the **Auto-approve AI suggestions** setting is on, values from the web are applied without a review.

## If something goes wrong

- **A job does not start, because no API key is set.** Ask an administrator to add one, or turn web search off for the agent.
- **A run fails, because the key is not accepted.** Check the key in the Web IQ portal, and enter it again. A new key can take a few minutes before it works.
- **A search did not work.** The search service could not be reached or was busy. After two such searches in a row, the agent does the rest of the batch without searching. Run the job again later.
- **The agent does not search.** Say in the prompt that it has to search the web, and check that the setting of the agent is on.
- **The limit of searches is reached.** The rest of the batch was done without searching. Reduce the number of records, or ask for fewer facts at once.
- **The agent used a page about another company with a similar name.** Add more properties to the data source, such as the website or country, so that the agent can tell them apart.
