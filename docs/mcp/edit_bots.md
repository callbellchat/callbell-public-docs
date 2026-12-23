---
sidebar_position: 6
---

# Edit bots with an AI assistant

With bot access, the assistant can read your bots and automations and prepare changes to them. For example:

- "Which of our bots are enabled, and what does the welcome bot do?"
- "In the welcome bot, ask for the order number before assigning the chat to the Support team."
- "Add a message to the welcome bot for customers who write outside our opening hours."
- "Why can't the sales bot be published? Fix what you can."

The assistant never changes a live bot. It saves its changes in a draft of the bot that only you see, and you decide in Callbell whether to publish it.

## Before you start

- Your Callbell user needs access to bots.
- When you connect the AI app, tick **Allow ... to manage bots** on the Callbell consent page. This works with read-only access too: bot access doesn't let the assistant send messages or change contacts.
- If the app is already connected without bot access, disconnect it and connect it again (see [Manage connections](./manage_connections.md)).

## How it works {#how-it-works}

1. Ask the assistant for the change in your AI app. It reads the bot, then saves its changes in your draft of the bot.
2. Open the bot in Callbell. A **New version of this bot** window tells you that the app built a newer version than the one you see:
    - **Display** opens the draft in the bot editor.
    - **Discard** deletes the draft.
    - **Not now** closes the window and keeps the draft for later.
3. Review the bot in the editor. To go back to your version, click **Undo**.
4. Click **Publish draft**. If the bot isn't enabled yet, enable it as usual (see [Getting started](../bot/getting_started.md)).

When you publish the version you displayed, Callbell deletes the assistant's draft. If the assistant changed the draft again in the meantime, Callbell offers the newer version the next time you open the bot.

Each Callbell user has their own drafts: your teammates don't see the changes the assistant prepared for you, and you don't see theirs. If someone publishes the bot after the assistant started your draft, the window tells you that the draft was started from an older version and doesn't include what was published since.

## Checks on every change

The assistant follows the same rules as the bot editor. A change that breaks one of them is refused, and your draft stays as it was. The assistant also sees the errors that block publishing, the same ones the bot editor shows, so it can fix them or tell you about them.

## Credentials {#credentials}

Callbell hides the credentials it finds in a bot, such as API keys and tokens in webhook actions, before the assistant reads it. The assistant sees a placeholder such as `HIDDEN_SECRET_1a2b3c4d` instead, and Callbell puts the real value back when it saves the draft. The assistant can keep or remove a hidden credential, but it never sees its value.

:::tip
To add a new credential to a bot, type it in the bot editor rather than in the chat: everything you write in the chat is sent to the AI app.
:::

## What the assistant can't do

- Create, rename or delete a bot.
- Publish a draft, or enable or disable a bot.
- Edit a bot built in an older format, or a bot larger than 1 MB.
- Start or stop the bot in a conversation.

Do these in Callbell directly.
