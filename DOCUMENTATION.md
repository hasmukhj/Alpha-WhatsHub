# Alphanso WhatsSynk documentation

Alphanso WhatsSynk lets Claude read, search, summarize and reply to the chats of one WhatsApp number that you choose.

- [Before you start](#before-you-start)
- [Connect WhatsApp](#connect-whatsapp)
- [Use it](#use-it)
- [Fix a problem](#fix-a-problem)
- [Disconnect](#disconnect)
- [Data and safety](#data-and-safety)
- [Get help](#get-help)

## Before you start

You need:

- A Claude account, with the Alphanso WhatsSynk plugin added
- An account in the [WhatsSynk console](https://whatsapp-mcp.alphanso-ai.in/), with your WhatsApp number linked under **Numbers**

If your number is not listed, link it in the console or ask your workspace admin for access.

## Connect WhatsApp

### claude.ai and Claude Desktop

1. Open the plugin. Under **Connectors**, add WhatsApp and select **Continue**.
2. The box may start on **API key** or **No sign-in**. Open **Sign-in method** and choose **OAuth**. In an organization, do not enter an API key here: everyone who uses the connector would share it. On a personal account, you can paste your own `wmc_` key instead and skip steps 3 and 4 after you select **Add**.
3. Select **Add**, then **Connect**. The WhatsSynk sign-in page opens.
4. Sign in with your email code, pick one number and its permissions, and allow access.
5. Start a new chat and ask: "What came in on WhatsApp today?"

**On a Team or Enterprise plan,** an organization owner does steps 1 and 2 and selects **Add**, once. Each member then selects **Connect** and signs in with their own account.

### Claude Code

1. In the console, open **Numbers** > your number > **MCP connections** > **New connection** and create a header token. The `wmc_` key is shown once.
2. Install the plugin from `/plugin` and paste the key when asked. To enter it later, run `/plugin configure alphanso-whatssynk@alphanso`.
3. Restart Claude Code.

WhatsApp is not added until a key is saved.

## Use it

Ask in your own words:

- "What came in on WhatsApp today?"
- "Summarize the project group from today"
- "Find the message where Ravi sent the office address"
- "Reply to Priya that I will be 10 minutes late"

In Claude Code, `/alphanso-whatssynk:recent` summarizes the last 24 hours and lists the chats that need a reply.

The plugin instructs Claude to show you every message and wait for your approval before sending it. Check the recipient and the text before you approve.

## Fix a problem

| What you see | What to do |
|---|---|
| **Not available to org members**, or a message to contact an owner | An organization owner has to add the connector first |
| It says **Connected**, but Claude cannot read chats | The connector was added with **No sign-in**. Remove it and add it again with **OAuth**. In an organization, an owner does this |
| Your number is not on the sign-in page | Link it in the console, or ask your workspace admin for access |
| Claude says that WhatsApp is disconnected | Sign in again, or enter a new key in Claude Code. If the number was unlinked, link it again in the console |
| A timeout or a temporary error | Wait a few minutes and try again |

## Disconnect

- **claude.ai and Claude Desktop:** disconnect WhatsApp in your connectors. This affects only you.
- **Claude Code:** delete the key in the console under the number's **MCP connections**, then uninstall the plugin.
- **Unlink the number itself:** remove the device on your phone under **Linked devices**.

## Data and safety

- The plugin connects to one server, `whatsapp-mcp.alphanso-ai.in`, run by Alphanso Technology. Your sign-in or key, your requests, and the chats, contacts and media needed to answer them pass through it. The results are shown to Claude in your conversation.
- The plugin itself runs nothing on your computer and stores no messages.
- Never share a `wmc_` key or paste it into a chat. Anyone who has it can read that number's chats and send from it. If a key is exposed, delete it in the console and create a new one.
- WhatsApp may restrict or ban accounts that use linked automation or send bulk messages. Do not use this plugin for bulk or unwanted messaging.

See the [Privacy Policy](https://whatsapp-mcp.alphanso-ai.in/privacy-policy).

## Get help

Open an issue on this repository's **Issues** page. Issues can be public: do not include keys, phone numbers, or messages.
