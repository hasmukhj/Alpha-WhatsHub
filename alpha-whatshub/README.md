# Alpha WhatsHub by Alphanso (Unofficial)

Read, search, summarize and reply to your WhatsApp chats from a conversation with Claude.

Made by Alphanso Technology. This is an unofficial, independent product. It is not made, endorsed or supported by WhatsApp or Meta.

## Install

**claude.ai:** in [your plugins](https://claude.ai/customize/plugins/yours), select **Add** > **Add marketplace** and enter this repository's URL. Then add **Alpha WhatsHub**.

**Claude Code:**

```
/plugin install alpha-whatshub --marketplace hasmukhj/Alpha-WhatsHub
```

## Before you link a number

A number can be connected in two ways:

- **Meta Cloud API:** WhatsApp's official API for businesses.
- **QR code (linked device):** this is not an official WhatsApp API. WhatsApp may restrict or ban a number that is used this way. Use it only if you accept that risk, and only with your own number.

## Connect

Each person connects with their own API key or sign-in, for one WhatsApp number. Create your own `wmc_` key in the [Alpha WhatsHub console](https://whatsapp-mcp.alphanso-ai.in/) under **Numbers** > your number > **MCP connections** > **New connection**.

**claude.ai and Claude Desktop, set up once.** In an organization, an owner does this.

1. On the plugin's page, open **Connectors** and add the connector that the plugin lists.
2. Do not keep **No sign-in**. Open **Sign-in method**, choose **API key**, enter the `wmc_` key, and under **Send as** choose **Authorization: Bearer**. Then select **Add**. In an organization choose **OAuth** instead, because everyone who uses the connector would share the key.

**With OAuth, each person then signs in.**

1. Open the connector and select **Connect**. The Alpha WhatsHub sign-in page opens.
2. Sign in with your email code, pick your number and its permissions, and allow access.

If you see **Request** or **Not available to org members**, an organization owner has to do the setup first. If your number is not listed, link it in the [Alpha WhatsHub console](https://whatsapp-mcp.alphanso-ai.in/) or ask your workspace admin for access.

**Claude Code:** install the plugin from `/plugin`. It asks for your API key. To change the key later, open the plugin in `/plugin` and configure it again.

**Disconnecting:** when a sign-in is no longer valid, the server refuses requests: sign in again. When the number is offline, stored chats stay readable but nothing can be sent: reconnect the number in the console. The connector can still appear in your list.

## Use it

- "What came in on WhatsApp today?"
- "Summarize my unread chats"
- "Find the message where Ravi sent the office address"
- "Reply to Priya that I will be 10 minutes late"

The plugin instructs Claude to show you every message and wait for your approval before sending it.

## Data

The plugin connects to one server, `whatsapp-mcp.alphanso-ai.in`, run by Alphanso Technology. Your sign-in, your requests, and the chats, contacts and media needed to answer them pass through that server. Results are then shown to Claude in your conversation. The plugin itself runs nothing on your computer and stores no messages, but the server does: it stores your account details, contacts, chats and messages so that it can show and search them. Messages have no automatic expiry unless a retention period is set for your workspace. The Privacy Policy explains retention and deletion.

To stop access, disconnect the connector in Claude. In Claude Code, uninstall the plugin. Delete the key in the console so that it stops working. To unlink the number itself, remove the device on your phone under Linked devices.

See the [Privacy Policy](https://whatsapp-mcp.alphanso-ai.in/privacy-policy) and [Terms of Service](https://whatsapp-mcp.alphanso-ai.in/terms-of-service). For help, see [Support](https://whatsapp-mcp.alphanso-ai.in/support).

## Limits

- One WhatsApp number for each sign-in, and only the direct chats stored in Alpha WhatsHub. Groups cannot be read.
- Text messages only. Meta Cloud API numbers can also send approved templates.
- No bulk sending and no deleting messages.

WhatsApp may restrict or ban accounts that use linked automation or send bulk messages. Do not use this plugin for bulk or unwanted messaging.

## License

MIT. See `LICENSE`.
