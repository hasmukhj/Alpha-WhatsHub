# Alpha WhatsHub by Alphanso (Unofficial): documentation

Made by Alphanso Technology. Not made, endorsed or supported by WhatsApp, Meta or Anthropic.

Alpha WhatsHub lets Claude read, search, summarize and reply to the chats of one WhatsApp number that you choose.

- [Before you start](#before-you-start)
- [Before you link a number](#before-you-link-a-number)
- [Connect WhatsApp](#connect-whatsapp)
- [Use it](#use-it)
- [Fix a problem](#fix-a-problem)
- [Disconnect](#disconnect)
- [Data and safety](#data-and-safety)
- [Get help](#get-help)

## Before you start

You need:

- A Claude account, with the Alpha WhatsHub plugin added
- An account in the [Alpha WhatsHub console](https://whatsapp-mcp.alphanso-ai.in/), with your WhatsApp number linked under **Numbers**
- Your own API key. Create your own `wmc_` key in the [Alpha WhatsHub console](https://whatsapp-mcp.alphanso-ai.in/) under **Numbers** > your number > **MCP connections** > **New connection**.

If your number is not listed, link it in the console or ask your workspace admin for access.

## Before you link a number

A number can be connected in two ways:

- **Meta Cloud API:** WhatsApp's official API for businesses.
- **QR code (linked device):** this is not an official WhatsApp API. WhatsApp may restrict or ban a number that is used this way. Use it only if you accept that risk, and only with your own number.

## Connect WhatsApp

### claude.ai and Claude Desktop

1. Open the plugin. Under **Connectors**, add WhatsApp and select **Continue**.
2. Do not keep **No sign-in**. Open **Sign-in method**, choose **API key**, enter the `wmc_` key, and under **Send as** choose **Authorization: Bearer**. Then select **Add**. In an organization choose **OAuth** instead, because everyone who uses the connector would share the key.
3. With OAuth, select **Connect**. The Alpha WhatsHub sign-in page opens.
4. With OAuth, sign in with your email code, pick one number and its permissions, and allow access.
5. Start a new chat and ask: "What came in on WhatsApp today?"

**On a Team or Enterprise plan,** an organization owner does steps 1 and 2 and selects **Add**, once. Each member then selects **Connect** and signs in with their own account.

### Claude Code

1. Install the plugin from `/plugin`. It asks for your API key.
2. Enter your `wmc_` key.
3. Run `/mcp` and check that **alphanso-whatshub** is connected.

To change the key later, open the plugin in `/plugin` and configure it again.

## Use it

Ask in your own words:

- "What came in on WhatsApp today?"
- "Summarize my unread chats"
- "Find the message where Ravi sent the office address"
- "Reply to Priya that I will be 10 minutes late"

The plugin instructs Claude to show you every message and wait for your approval before sending it. Check the recipient and the text before you approve.

Only direct chats stored in Alpha WhatsHub are available. Groups, photos and files, bulk sending and deleting messages are not supported.

## Fix a problem

| What you see | What to do |
|---|---|
| **Not available to org members**, or a message to contact an owner | An organization owner has to add the connector first |
| It says **Connected**, but Claude cannot read chats | The connector was added with **No sign-in**. Remove it and add it again with **API key** or **OAuth**. In an organization, an owner does this |
| Your number is not on the sign-in page | Link it in the console, or ask your workspace admin for access |
| Claude says that WhatsApp is disconnected | If the number is offline, reconnect it in the console. Otherwise sign in again. In Claude Code, enter a new API key from `/plugin` |
| A timeout or a temporary error | Wait a few minutes and try again |

## Disconnect

- **claude.ai and Claude Desktop:** disconnect WhatsApp in your connectors. This affects only you.
- **Claude Code:** uninstall the plugin, and delete the key in the console.
- **Unlink the number itself:** remove the device on your phone under **Linked devices**.

## Data and safety

- The plugin connects to one server, `whatsapp-mcp.alphanso-ai.in`, run by Alphanso Technology. Your sign-in, your requests, and the chats, contacts and media needed to answer them pass through it. The results are shown to Claude in your conversation.
- The plugin itself runs nothing on your computer and stores no messages, but the server does: it stores your account details, contacts, chats and messages so that it can show and search them. Messages have no automatic expiry unless a retention period is set for your workspace. The Privacy Policy explains retention and deletion.
- Never share a `wmc_` key or paste it into a chat. Anyone who has it can read that number's chats and send from it. If a key is exposed, delete it in the console and create a new one.
- WhatsApp may restrict or ban accounts that use linked automation or send bulk messages. Do not use this plugin for bulk or unwanted messaging.

See the [Privacy Policy](https://whatsapp-mcp.alphanso-ai.in/privacy-policy) and [Terms of Service](https://whatsapp-mcp.alphanso-ai.in/terms-of-service).

## Get help

See [Support](https://whatsapp-mcp.alphanso-ai.in/support), or open an issue on this repository's **Issues** page. Issues can be public: do not include keys, phone numbers, or messages.
