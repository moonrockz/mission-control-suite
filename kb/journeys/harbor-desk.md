---
type: User journey
title: Did Jo get help in time?
description: A customer needs a missing lamp and a product owner has to decide when a bot should answer.
---

# Did Jo get help in time?

Jo ordered two bedside lamps. Only one arrived. Jo opens a chat with
Harbor Desk, the shop's customer support service. The Premium plan promises
a reply from a person within five minutes.

Today every chat goes to a person. As the evening queue grows, Maya, the
product owner, wonders whether an AI bot could help. Imagine one evening
in a trial where the bot answers first.

```mermaid
flowchart TD
    A["9:00 pm · Jo sends the order number and reports a missing lamp"] --> B["9:00:08 pm · Bot says the order arrived"]
    B --> C["Jo asks for a person. The chat history is lost."]
    C --> D["9:05 pm · Still waiting for a person"]
    D --> E["9:07 pm · Sam asks for the order number again"]
    E --> F["Jo repeats the number. Sam tracks the second parcel."]
```

## Jo's chat

> **9:00 pm · Jo** “I ordered two lamps and only got one. Can you find
> the other one? My order number is HD-204.”
>
> **9:00:08 pm · Harbor Desk bot** “Your order was delivered today.”

Jo looks at the box on the kitchen table and taps **Talk to a person**.
Five minutes come and go.

> **9:07 pm · Sam** “Hi, I'm Sam. Could I have your order number?”

Sam can only see that someone requested help. Jo sends the number again.
Sam checks the packing list.

> **Sam** “They shipped separately. The second lamp is due tomorrow.
> Here's the tracking link.”

## What should Maya do?

The morning report says Jo waited **eight seconds**. Jo waited **seven
minutes** for Sam. Both clocks started with Jo's first message. Harbor Desk
missed its promise by two minutes and made Jo repeat the order number.

Maya takes three options to the support team.

| Who answers? | What happens to Jo? | What could go wrong? |
| --- | --- | --- |
| A person, with AI drafting suggestions | Sam checks the packing list before sending a reply. | Jo still waits for someone to be available. |
| A bot first | Jo gets an immediate answer and can ask for a person at any time. | The bot can miss the point and Sam may lose the earlier messages. |
| Jo chooses a bot or a person | Jo can go straight to Sam's queue. | Jo has to guess who can solve a missing delivery. |

Maya chooses to **try drafts with staff first**. Before another customer
trial, she wants Sam to see the whole conversation, Jo to be able to ask
for a person at any time, and the report to show how long people waited
for a human reply. Whether drafts shorten the evening queue is still open.

## About this example

Harbor Desk, the chat and Maya's decision are fictional.
[See what Mission Control can check](../examples/harbor-desk.md) and
which questions still need a real trial.
