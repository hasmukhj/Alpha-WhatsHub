# Alphanso WhatsSynk

Read, search, summarize and reply to your WhatsApp chats from a conversation with Claude.

This is an independent product of Alphanso Technology. It is not made, endorsed or supported by WhatsApp or Meta.

## Connect

WhatsApp connects with one API key. There is no QR code or email login.

1. In the [WhatsSynk console](https://whatsapp-mcp.alphanso-ai.in/), open **Numbers** > your number > **MCP connections** > **New connection** and create a header token. The `wmc_` key is shown once.
2. Open the connector box from **Connectors** on the plugin's page, or with a link: [for an organization, as an owner](https://claude.ai/admin-settings/connectors?modal=add-custom-connector&connectorName=Alphanso%20WhatsSynk&connectorUrl=https%3A%2F%2Fwhatsapp-mcp.alphanso-ai.in%2Fmcp) or [for a personal account](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Alphanso%20WhatsSynk&connectorUrl=https%3A%2F%2Fwhatsapp-mcp.alphanso-ai.in%2Fmcp).
3. Choose **API key**, paste the key, keep **Send as** on `Authorization: Bearer`, and save.

If you see **Request** or **Not available to org members**, an organization owner has to do these steps once.

In an organization, everyone who uses the connector shares that key, so they can all read that number's chats and send from it. Use a shared company number.

**Claude Code:** installing the plugin from `/plugin` asks for the key. WhatsApp is not added until you save one. Claude Code keeps the key in its credential store (the macOS Keychain on a Mac). To enter or replace the key later, run this in a session, then restart Claude Code:

```
/plugin configure alphanso-whatssynk@alphanso
```

If you connected an earlier version with `claude mcp add`, remove that entry with `claude mcp remove --scope user whatsapp`.

**Other clients:** use the URL `https://whatsapp-mcp.alphanso-ai.in/mcp` and the header `Authorization: Bearer YOUR_HEADER_TOKEN`. Do not choose OAuth.

**Disconnecting:** the server refuses a key that is no longer valid. When a key is deleted or expires, or the number is unlinked, Claude stops using WhatsApp and says that it is disconnected. The connector can still appear in your list. Add a new key, or link the number again, to reconnect.

## Use it

- "What came in on WhatsApp today?"
- "Summarize the project group from today"
- "Find the message where Ravi sent the office address"
- "Reply to Priya that I will be 10 minutes late"

Run `/alphanso-whatssynk:recent` for a quick summary of the last 24 hours.

The plugin instructs Claude to show you every message and wait for your approval before sending it.

## Data

The plugin connects to one server, `whatsapp-mcp.alphanso-ai.in`, run by Alphanso Technology. Your key, your requests, and the chats, contacts and media needed to answer them pass through that server. Results are then shown to Claude in your conversation. The plugin itself runs nothing on your computer and stores no messages.

To stop access, delete the key in the console under the number's MCP connections. To unlink the number itself, remove the device on your phone under Linked devices.

## Limits

WhatsApp may restrict or ban accounts that use linked automation or send bulk messages. Do not use this plugin for bulk or unwanted messaging.

## License

MIT. See `LICENSE`.
