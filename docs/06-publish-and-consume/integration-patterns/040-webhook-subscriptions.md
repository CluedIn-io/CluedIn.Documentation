---
layout: cluedin
title: Send events to your systems with webhook subscriptions
parent: Integration patterns
grand_parent: Publish & consume
nav_order: 40
permalink: /publish/integration-patterns/webhook-subscriptions
content_type: how-to
---

## On this page
{: .no_toc .text-delta }
1. TOC
{:toc}

A webhook subscription registers a URL in your own system to receive a signed HTTP POST whenever a
CluedIn event you choose fires - a data source being added, a stream finishing, a user being added,
and more. Use it to notify your other systems the moment something happens in CluedIn, instead of
polling the API.

## Prerequisites

- CluedIn 5.1 or later, with the **Webhook Subscriptions** feature turned on. It is a beta feature
  and is off by default. To turn it on, go to **Administration** > **Feature Flags**. Turn it on
  only in a test environment, and contact CluedIn support before you use it in production, as
  [feature flags](/administer/feature-flags) explains. See also
  [what happens while the feature is off](#while-the-feature-is-off).
- Tenant management access: `Informed` to view subscriptions, `Consultant` to create or delete them
  and to turn the feature on or off.
- An HTTPS endpoint in your own system that can receive a POST request and respond quickly - CluedIn
  does not wait for your endpoint to finish processing.

## Inputs

| Field | Required | Accepts | Example |
|---|---|---|---|
| Event | Yes | One event type per webhook. CluedIn sends a message every time that event happens; to listen to more events, add another webhook. | `Data source added` |
| Endpoint URL | Yes | A `https://` address that does not resolve to a loopback, private-network, or link-local address. | `https://hooks.example.com/cluedin/sources` |

## Create a webhook subscription

1. Go to **Developer features > Webhooks**.
2. Select **+ Add webhook**.
3. Choose the event to listen for, and enter the HTTPS endpoint that should receive it.
4. Select **Create webhook**.
5. Copy the signing secret shown and store it with the team that owns the receiving endpoint -
   CluedIn shows it only this once. If it is lost, delete the webhook and create a new one.

## Verify the result

The new webhook appears in the **Webhooks** list with a status of **Active**. This confirms that the
webhook is registered, not that your endpoint receives messages. To confirm delivery, make the event
happen, for example by creating an API token for the **API token created** event, or wait for the
next one. The list's **Last delivery** column then shows the outcome and time of the most recent
attempt.

## Verifying a delivery

Every delivery includes an `X-CluedIn-Signature` header in the form `sha256=<hex>` - an
HMAC-SHA256 of the raw request body, keyed with your webhook's signing secret. Recompute it on
your side and compare before trusting the payload:

```text
signature = hex(HMAC_SHA256(secret, raw_request_body))
expected_header = "sha256=" + signature
```

The payload itself is JSON with this shape:

```json
{
  "eventType": "AddDatasource",
  "eventDate": "2026-10-28T07:51:00Z",
  "sequenceNumber": 12345,
  "data": { }
}
```

Delivery is at-least-once - the same event can arrive more than once. `sequenceNumber` stays the
same across repeats of the same event, so use it to deduplicate on your side.

## What this changes

Creating or deleting a webhook only changes the webhook subscription itself - it does not change any
CluedIn data. Deleting a webhook stops deliveries for that event immediately and removes its
delivery history.

### While the feature is off

When **Webhook Subscriptions** is off:

- CluedIn sends no messages to webhook subscriptions. Events that happen during this time are not
  stored and are not sent later.
- Webhooks you already registered are kept. When you turn the feature on again, they start receiving
  new events, so delete the ones you no longer need before you turn it off.
- The whole **Developer features** page is hidden, including the **Run Rules remotely** tab.
- Other messages that CluedIn sends to external addresses, such as notification webhooks and rule
  actions that post to Slack or Teams, are not affected.

## Current limitations

- A webhook cannot be edited after it is created, and its event cannot be changed - delete it and
  create a new one instead.
- A subscription cannot be paused and resumed, and its signing secret cannot be regenerated - both
  need a new webhook.
- A failed delivery is not retried automatically, and only the most recent delivery's result is
  kept - there is no delivery history beyond it.

## If something goes wrong

| Symptom | Cause | Fix |
|---|---|---|
| **Endpoint URL** shows "Use a secure address that starts with https://" | The URL is not `https://`, or it resolves to a private/loopback address | Use a public `https://` endpoint |
| **Last delivery** shows **Failed** | Your endpoint returned a non-2xx status, or could not be reached | Check your endpoint's logs around the time shown in **Last delivery**. To also see the response status code and the payload, which contains the `sequenceNumber`, turn on the **Webhook Delivery Details** [feature flag](/administer/feature-flags) and open the webhook. CluedIn does not retry a failed delivery |
| **Developer features** is not in the menu, or its page cannot be found | The **Webhook Subscriptions** feature is off, or you do not have tenant management access | Ask someone with `Consultant` access to tenant management to turn the feature on, or ask for access |
| A registered webhook stopped receiving messages, and **Developer features** is not shown | The **Webhook Subscriptions** feature was turned off | Turn the feature on. Events that happened while it was off are not sent |
| The API returns "The Webhook Subscriptions feature is not enabled for this organization." | The **Webhook Subscriptions** feature is off | Turn the feature on |
