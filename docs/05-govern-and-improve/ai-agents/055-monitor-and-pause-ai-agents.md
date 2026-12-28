---
layout: cluedin
title: Monitor and pause AI agents
parent: AI agents
grand_parent: Govern & improve
nav_order: 55
permalink: /govern/ai-agents/monitor-and-pause-ai-agents
content_type: how-to
tags: ["management", "ai agents", "ai ops"]
---

## On this page
{: .no_toc .text-delta }
- TOC
{:toc}

The control room shows all AI agents on one page: what they are working on, which of them need attention, and what they cost. Use it to keep an eye on your agents, and to pause an agent or stop a run when something looks wrong.

## Prerequisites

- To view the control room: at least Informed access to the **management.aiagents** claim.
- To pause and resume agents and to stop runs: at least Consultant access to the **management.aiagents** claim.

## Open the control room

1. On the navigation pane, go to **AI agents**.

1. In the upper-right corner, select **Control room**.

    ![Control room with tiles for all, working, paused and needing-attention agents, and a table in which one agent is paused and has a warning about rejected results]({{ "/assets/images/management/ai-agents/ai-ops/control_room.png" | relative_url }})

1. To show only some of the agents, select a tile, for example **Need attention**.

The page updates every few seconds. To see what an agent did in a run, select the name of the job, which opens the [timeline of the run](/govern/ai-agents/see-what-an-ai-agent-did-in-a-run).

## Pause and resume agents

1. In the row of the agent, select **Pause**. To pause all agents, select **Pause all** above the table, and then confirm.

1. To let the agent work again, select **Resume** in its row, or **Resume all** above the table.

While an agent is paused:

- None of its jobs start, whether by hand, on schedule, or by an event.
- Its run in progress finishes the batches it is working on, and then waits. When you resume the agent, the run goes on where it was.
- Other agents can't ask it questions.
- You can still test its jobs, so that you can improve them before you resume the agent. If one of its runs waits, stop that run before you test the same job.

## Stop a run

1. In the **Working on** column, select the stop button next to the run.

1. Confirm that you want to stop the run.

A stopped run can't be continued. The results it has proposed until then are kept.

## Alerts

An agent needs attention when at least one of these applies:

| Alert | When it is shown |
|---|---|
| Budget running out | The agent has spent 80% or more of its daily or monthly budget. It is urgent when the whole budget is spent. |
| Unusual cost | The agent has cost at least three times as much today as on a usual day of the last 14 days. It needs costs on at least three earlier days. |
| Failed runs | The last run failed, which is urgent. Or at least two runs failed in the last 7 days, and these were at least 25% of all runs. |
| Rejected results | People rejected at least half of the results they decided on in the last 30 days. It needs at least 10 decisions. |

CluedIn also sends a notification when a run ends and the budget, cost or rejected results need attention. Each of these is sent at most once a day. A failed run always sends its own notification.

Costs are only known for models with token costs. To set them, see [Configure a deployment](/govern/ai-agents/prerequisites-to-using-ai-agents#configure-a-deployment).

## Verify the result

- **Agent paused**: its status is **Paused**, with who paused it and when. Its run, if it has one, is **Paused** too.
- **Agent resumed**: its status is **Working** or **Idle**.
- **Run stopped**: the run moves to the **Last run** column with the outcome **Stopped**. This can take a few seconds.

## What this changes

- Pausing and resuming an agent changes no golden records, and is recorded in the audit log of the agent.
- Runs that would have started while the agent was paused are skipped. They are not made up for when you resume the agent.

## If something goes wrong

- **A paused agent still works for a moment.** The batches that the model is working on are finished first.
- **A job does not start, and says that the agent is paused.** Resume the agent in the control room.
- **An agent made changes you don't want.** Pause it, and then [undo the run](/govern/ai-agents/view-and-revert-changes-made-by-ai-agent#undo-one-run).
