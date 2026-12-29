# Alphanso WhatsSynk

Read, search, summarize and reply to your WhatsApp chats from a conversation with Claude.

This is an independent product of Alphanso Technology. It is not made, endorsed or supported by WhatsApp or Meta.

## Connect

Each person signs in with their own WhatsSynk account and picks one WhatsApp number. People in the same organization do not share a sign-in.

**claude.ai and Claude Desktop, set up once.** In an organization, an owner does this.

1. Open the connector box from **Connectors** on the plugin's page, or with a link: [for an organization, as an owner](https://claude.ai/admin-settings/connectors?modal=add-custom-connector&connectorName=Alphanso%20WhatsSynk&connectorUrl=https%3A%2F%2Fwhatsapp-mcp.alphanso-ai.in%2Fmcp) or [for a personal account](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Alphanso%20WhatsSynk&connectorUrl=https%3A%2F%2Fwhatsapp-mcp.alphanso-ai.in%2Fmcp).
2. The box may start on **API key** or **No sign-in**. Open **Sign-in method**, choose **OAuth**, and select **Add**. In an organization, do not enter an API key here: everyone who uses the connector would share it. On a personal account, you can use your own `wmc_` key instead of OAuth.

**Then each person signs in.**

1. Open the connector and select **Connect**. The WhatsSynk sign-in page opens.
2. Sign in with your email code, pick your number and its permissions, and allow access.

If you see **Request** or **Not available to org members**, an organization owner has to do the setup first. If your number is not listed, link it in the [WhatsSynk console](https://whatsapp-mcp.alphanso-ai.in/) or ask your workspace admin for access.

**Without an owner:** in the Claude Desktop app, each person can add WhatsApp alone with their own key. Ask the person who shared this plugin for the Alphanso WhatsSynk extension file (`.mcpb`). Open **Settings** > **Desktop app** > **Extensions** > **Manage**, drag the file onto the page, select **Install**, and paste your key. This does not work on the claude.ai website or a phone.

**Claude Code:** installing the plugin from `/plugin` asks for your own key. To create one, open **Numbers** > your number > **MCP connections** > **New connection** in the console. The `wmc_` key is shown once. WhatsApp is not added until you save one. Claude Code keeps the key in its credential store (the macOS Keychain on a Mac). To enter or replace the key later, run this in a session, then restart Claude Code:

```
/plugin configure alphanso-whatssynk@alphanso
```

If you connected an earlier version with `claude mcp add`, remove that entry with `claude mcp remove --scope user whatsapp`.

**Other clients:** use the URL `https://whatsapp-mcp.alphanso-ai.in/mcp` with OAuth, or with the header `Authorization: Bearer YOUR_HEADER_TOKEN`.

**Disconnecting:** when a sign-in or key is no longer valid, or the number is unlinked, the server refuses requests and Claude says that WhatsApp is disconnected. The connector can still appear in your list. Sign in again, add a new key, or link the number again to reconnect.

## Use it

- "What came in on WhatsApp today?"
- "Summarize the project group from today"
- "Find the message where Ravi sent the office address"
- "Reply to Priya that I will be 10 minutes late"

Run `/alphanso-whatssynk:recent` for a quick summary of the last 24 hours.

The plugin instructs Claude to show you every message and wait for your approval before sending it.

## Data

The plugin connects to one server, `whatsapp-mcp.alphanso-ai.in`, run by Alphanso Technology. Your sign-in or key, your requests, and the chats, contacts and media needed to answer them pass through that server. Results are then shown to Claude in your conversation. The plugin itself runs nothing on your computer and stores no messages.

To stop access, disconnect the connector in Claude, or delete the key in the console under the number's MCP connections. To unlink the number itself, remove the device on your phone under Linked devices.

See the [Privacy Policy](https://whatsapp-mcp.alphanso-ai.in/privacy-policy).

## Limits

WhatsApp may restrict or ban accounts that use linked automation or send bulk messages. Do not use this plugin for bulk or unwanted messaging.

## License

MIT. See `LICENSE`.
