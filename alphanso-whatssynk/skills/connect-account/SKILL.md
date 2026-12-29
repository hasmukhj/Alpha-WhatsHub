---
name: connect-account
description: Connect, check or disconnect the user's WhatsApp account. Use when the user wants to connect WhatsApp, sign in, add or replace a key, change the number, fix a dropped connection, or disconnect.
---

# Connect a WhatsApp account

Each person connects with their own WhatsSynk account and picks one WhatsApp number.

- **claude.ai and Claude Desktop:** sign in with OAuth. No key is needed.
- **Claude Code and other clients that send headers:** a `wmc_` key for one number, made in the [console](https://whatsapp-mcp.alphanso-ai.in/).

## Check first

Call a WhatsApp tool that lists chats or conversations, if one is available. If it works, list the chats, say that WhatsApp is connected, and stop. Otherwise continue below.

If the only WhatsApp tools available are `wa_list_verifiable_numbers`, `wa_request_number_verification` and `wa_verify_number_otp`, the connector was probably added with **No sign-in**. Do not call them. Say: "WhatsApp was added without a sign-in, so it cannot read your chats." The person who added the connector (in an organization, an owner) removes it, because its sign-in cannot be changed after it is added, and adds it again with **OAuth**.

Then go to the section for where the user is. If you cannot tell, ask.

## Connect in claude.ai or Claude Desktop

**Set up once.** In an organization an owner does this; on a personal account the user does.

1. Open the connector box from **Connectors** on the plugin's page, or with a link: [for an organization, as an owner](https://claude.ai/admin-settings/connectors?modal=add-custom-connector&connectorName=Alphanso%20WhatsSynk&connectorUrl=https%3A%2F%2Fwhatsapp-mcp.alphanso-ai.in%2Fmcp) or [for a personal account](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Alphanso%20WhatsSynk&connectorUrl=https%3A%2F%2Fwhatsapp-mcp.alphanso-ai.in%2Fmcp).
2. The box may start on **API key** or **No sign-in**. Open **Sign-in method**, choose **OAuth**, and select **Add**. If an **OAuth client** choice appears, keep automatic registration.

On a personal account only, a user who already has a `wmc_` key can keep **API key**, paste the key in the box and select **Add** instead. They then skip the sign-in below.

**Each person signs in.**

1. Open the connector and select **Connect**. The WhatsSynk sign-in page opens.
2. Sign in with their own email code, pick one number and its permissions, and allow access.
3. Start a new chat.

A member who sees **Request** or **Not available to org members** needs an owner to do the setup first, or can add WhatsApp alone in the desktop app: see **Connect without an owner**. If no number is listed on the sign-in page, the user links one in the console, or asks the workspace admin for access to theirs.

Do not suggest **API key** in an organization: everyone who uses the connector would share that key, and could read that number's chats and send from it.

## Connect without an owner

This works only in the Claude Desktop app on a computer, not on the claude.ai website or a phone. Each person adds it for themselves with their own key.

1. Create a key: see **Create a token**.
2. Get the Alphanso WhatsSynk extension file, which ends in `.mcpb`, from the person who shared this plugin.
3. In Claude Desktop, open **Settings** > **Desktop app** > **Extensions** > **Manage**, drag the file onto the page and select **Install**.
4. Paste the key in the **WhatsSynk API key** box, save, and start a new chat.

If the app says the extension is not allowed in the organization, an owner has to allow it. To replace a key, the user changes it in the extension's settings.

## Connect in Claude Code

Ask one question first: "Do you already have a header token from the WhatsSynk console?" Ask only whether they have it, never for the token itself. If they do not, or lost it, give the steps in **Create a token** and wait until the user says it is done.

The plugin asks for the key when it is installed from `/plugin`. Until a key is saved, the WhatsApp server is not added, so it has no tools and does not appear in `/mcp`. To enter the key later, the user runs this in a Claude Code session, pastes the key in the dialog, and restarts Claude Code. If the plugin came from another marketplace, they use the name shown in `/plugin`.

```
/plugin configure alphanso-whatssynk@alphanso
```

**Other clients:** use the server URL `https://whatsapp-mcp.alphanso-ai.in/mcp` with OAuth, or with the header `Authorization: Bearer YOUR_HEADER_TOKEN`. Do not choose no sign-in.

## Create a token

1. Open the [console](https://whatsapp-mcp.alphanso-ai.in/) and sign in. This is the console's own sign-in, not a sign-in for Claude.
2. Open **Numbers**. If no number is listed, link one there first, or ask the workspace admin for access.
3. Open the number > **MCP connections** > **New connection** and create a header token.
4. Copy the `wmc_` token straight away. It is shown once.

Claude cannot create the token for the user.

## Keep credentials out of the chat

Never ask for a key, password or code in the chat. If the user pastes a key, do not repeat it, and suggest that they revoke it in the console and make a new one. Do not use `wa_request_number_verification` or `wa_verify_number_otp`; they belong to an older way to connect.

## Disconnected

Treat WhatsApp as disconnected as soon as any WhatsApp tool reports one of these. Stop at once: make no further WhatsApp calls for the request, including sends that were already approved.

| What the tool reports | What to say | What fixes it |
|---|---|---|
| 401, unauthorized, invalid or expired token | "WhatsApp is disconnected: the sign-in or key is no longer valid." | In claude.ai or Claude Desktop, select **Connect** on the connector and sign in again. In Claude Code or the desktop extension, enter a new key |
| The number is logged out, unlinked or not connected | "WhatsApp is disconnected: the number is no longer linked." | Link the number again in the [console](https://whatsapp-mcp.alphanso-ai.in/). The sign-in or key may still work after that |

- Do not retry, and do not try another tool or an older way to connect to get around it.
- Do not present chats read earlier in the conversation as current.
- Stay disconnected until the user says they have reconnected. Then check once with the tool that lists chats.
- To change the number in claude.ai or Claude Desktop, the user disconnects the connector, selects **Connect** and picks another number. To replace a key in Claude Code, run the `/plugin configure` command above and enter the new key. If they connected an earlier version with `claude mcp add`, they also run `claude mcp remove --scope user whatsapp` in their terminal, so the old key is not used.
- A timeout, a 5xx error or a rate limit is not a disconnection. Report it as a temporary problem.

## Disconnect

In claude.ai or Claude Desktop, the user disconnects the connector in their connectors. This affects only them. In Claude Code, they delete the key in the console under the number's **MCP connections**.

## Any other error

Report it in one plain sentence. Do not retry more than once.
