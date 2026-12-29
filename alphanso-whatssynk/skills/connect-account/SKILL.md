---
name: connect-account
description: Connect, check or disconnect the user's WhatsApp account. Use when the user wants to connect WhatsApp, add or replace a key, change the number, fix a dropped connection, or disconnect.
---

# Connect a WhatsApp account

WhatsApp connects with one API key: a `wmc_` key for one number, made in the [console](https://whatsapp-mcp.alphanso-ai.in/). There is no QR code, email login or phone code in this flow.

## Check first

Call a WhatsApp tool that lists chats or conversations, if one is available. If it works, list the chats, say that WhatsApp is connected, and stop. Otherwise continue below.

## Ask about the token

If WhatsApp is not connected, ask one question before giving any steps: "Do you already have a header token from the WhatsSynk console?" Offer these answers, with the question tool if there is one. Ask only whether they have it, never for the token itself.

- **Yes, I have it:** go to **Connect**.
- **No, create one:** give the steps in **Create a token**, wait until the user says it is done, then go to **Connect**.
- **I had one but lost it:** a token is shown only once. The user deletes the old one in the console and creates a new one.

## Create a token

1. Open the [console](https://whatsapp-mcp.alphanso-ai.in/) and sign in. This is the console's own sign-in, not a sign-in for Claude.
2. Open **Numbers**. If no number is listed, link one there first, or ask the workspace admin for access.
3. Open the number > **MCP connections** > **New connection** and create a header token.
4. Copy the `wmc_` token straight away. It is shown once.

Claude cannot create the token for the user.

## Connect

Give only the steps that fit where the user is.

**claude.ai or Claude Desktop**

1. Open the connector box from **Connectors** on the plugin's page, or with a link: [for an organization, as an owner](https://claude.ai/admin-settings/connectors?modal=add-custom-connector&connectorName=Alphanso%20WhatsSynk&connectorUrl=https%3A%2F%2Fwhatsapp-mcp.alphanso-ai.in%2Fmcp) or [for a personal account](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Alphanso%20WhatsSynk&connectorUrl=https%3A%2F%2Fwhatsapp-mcp.alphanso-ai.in%2Fmcp).
2. Choose **API key**, paste the key, keep **Send as** on `Authorization: Bearer`, and save.
3. Start a new chat.

In an organization, tell the owner before they save: everyone who uses the connector shares this key, so they can all read that number's chats and send from it. A member who sees **Request** or **Not available to org members** cannot connect until an owner does these steps once.

**Claude Code**

The plugin asks for the key when it is installed from `/plugin`. Until a key is saved, the WhatsApp server is not added, so it has no tools and does not appear in `/mcp`. To enter the key later, the user runs this in a Claude Code session, pastes the key in the dialog, and restarts Claude Code. If the plugin came from another marketplace, they use the name shown in `/plugin`.

```
/plugin configure alphanso-whatssynk@alphanso
```

**Other clients**

Use the server URL `https://whatsapp-mcp.alphanso-ai.in/mcp` with the header `Authorization: Bearer YOUR_HEADER_TOKEN`.

In every client, choose the API key or header option. Do not choose OAuth or no sign-in.

Never ask for a key, password or code in the chat. If the user pastes a key, do not repeat it, and suggest that they revoke it in the console and make a new one. Do not use `wa_request_number_verification` or `wa_verify_number_otp`; they belong to an older way to connect.

## Disconnected

Treat WhatsApp as disconnected as soon as any WhatsApp tool reports one of these. Stop at once: make no further WhatsApp calls for the request, including sends that were already approved.

| What the tool reports | What to say | What fixes it |
|---|---|---|
| 401, unauthorized, invalid or expired token | "WhatsApp is disconnected: the key was deleted or has expired." | A new key, starting from **Ask about the token** |
| The number is logged out, unlinked or not connected | "WhatsApp is disconnected: the number is no longer linked." | Link the number again in the [console](https://whatsapp-mcp.alphanso-ai.in/). The key may still work after that |

- Do not retry, and do not try another tool or an older way to connect to get around it.
- Do not present chats read earlier in the conversation as current.
- Stay disconnected until the user says they have reconnected. Then check once with the tool that lists chats.
- To replace a key, the connector's owner updates it in Claude's connector settings, or removes the connector and adds it again. In Claude Code, run the `/plugin configure` command above and enter the new key. If they connected an earlier version with `claude mcp add`, they also run `claude mcp remove --scope user whatsapp` in their terminal, so the old key is not used.
- A timeout, a 5xx error or a rate limit is not a disconnection. Report it as a temporary problem.

## Disconnect

Delete the key in the console under the number's **MCP connections**. This stops access for everyone who uses that key. Then remove the connector in Claude.

## Any other error

Report it in one plain sentence. Do not retry more than once.
