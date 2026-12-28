---
layout: cluedin
title: See what an AI agent did in a run
parent: AI agents
grand_parent: Govern & improve
nav_order: 45
permalink: /govern/ai-agents/see-what-an-ai-agent-did-in-a-run
content_type: how-to
tags: ["management", "ai agents", "ai ops"]
---

## On this page
{: .no_toc .text-delta }
- TOC
{:toc}

The timeline of a run shows, step by step, what the AI agent read, which tools it used, what it tried, what it decided, and why. Use it when the results of a run are not what you expected, or when you want to check how an agent works before you trust it with more data. To review the results themselves, see [Review the results returned by an AI agent](/govern/ai-agents/review-the-results-returned-by-an-ai-agent).

## Prerequisites

- An AI agent job that has been run or tested. See [Create, configure, and run an AI agent](/govern/ai-agents/create-configure-and-run-an-ai-agent).
- At least Consultant access to the **management.aiagents** claim, which is what you need to open a job.

## Open the timeline of a run

1. On the navigation pane, go to **AI agents**.

1. Select the needed agent in the list. Then, select the needed job.

1. On the job page, go to the **Runs** tab, and then select the needed run.

1. Above the results, select **Timeline**.

1. Select a batch to open or close it. An agent works on the data in batches, and each batch has its own steps.

    ![Batch 1 of a run, with the steps: read 21 records, chose Fix Data Quality Issues with 3 proposals, checked its proposal again and kept it, and saved 3 results]({{ "/assets/images/management/ai-agents/ai-ops/run_timeline_batch.png" | relative_url }})

## Read the timeline

At the top, you can see how the run went, who started it, how long it took, how many of its results were approved or rejected, and the model and prompt it used.

| Outcome | What it means |
|---|---|
| **Running** | The agent is working. The timeline updates by itself. |
| **Paused** | The agent has been [paused](/govern/ai-agents/monitor-and-pause-ai-agents). The run goes on once the agent is resumed. |
| **Stopping** | Somebody stopped the run, and it is finishing its last work. |
| **Completed** | The run has finished. |
| **Completed with errors** | The run has finished, but at least one batch failed. The first error is shown. |
| **Failed** | The run could not finish. |
| **Stopped** | The run was stopped, or replaced by a newer run of the same job. |

The steps of a batch can be:

| Step | What it means |
|---|---|
| Read records | The golden records or other data the agent was given. |
| Looked at earlier decisions | Results that people approved or rejected before, which the agent learns from. |
| Used a tool | A tool of an MCP server, with what the agent asked and what the tool answered. |
| Explained what it was doing | What the model said about its work. Not all models do this. |
| Tried something that did not pass the checks | CluedIn turned down the proposal, for example because it used a vocabulary key that does not exist. The reason is shown, and the agent got the chance to correct it. |
| Chose a skill | The proposal that passed the checks. |
| Checked its proposal again | The agent is asked to check its work, and kept its proposal. |
| Decided that nothing has to change | With the reason, when the model gave one. |
| Had it reviewed by a second model | Only for agents with a validator endpoint. |
| Saved results | The results you can review. Changes that the agent had proposed before are left out. |

## What this changes

Nothing. The timeline only shows what happened. The **Undo this run** button on it does change golden records, see [Undo one run](/govern/ai-agents/view-and-revert-changes-made-by-ai-agent#undo-one-run).

## If something goes wrong

- **A batch says that its steps were not recorded.** The run is from before CluedIn recorded the steps. Run the job again to get a timeline.
- **There are fewer batches than you expect.** All batches with results are kept, but only the first ones without results.
- **Values are masked.** Your [access control policies](/administer/access-control) don't allow you to see them.
