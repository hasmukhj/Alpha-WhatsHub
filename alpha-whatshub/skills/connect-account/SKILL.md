---
name: connect-account
description: Connect, check or disconnect the user's WhatsApp account. Use when the user wants to connect WhatsApp, sign in, change the number, fix a dropped connection, or disconnect.
---

# Connect a WhatsApp account

Each person connects with their own Alpha WhatsHub account and picks one WhatsApp number.

In Claude Code the plugin asks for an API key (`wmc_`). In claude.ai and Claude Desktop the user chooses **API key** or **OAuth**. Create your own `wmc_` key in the [Alpha WhatsHub console](https://whatsapp-mcp.alphanso-ai.in/) under **Numbers** > your number > **MCP connections** > **New connection**.

## Official API numbers only

This plugin works only with numbers connected through WhatsApp's official Meta Cloud API. Before any other WhatsApp tool, call `wa_list_numbers`, and `wa_get_number` if the provider is not shown. Continue only if the provider is `meta_cloud`.

If the provider is anything else, such as a number linked with a QR code, or cannot be confirmed, stop. Do not list, read or send anything. Say: "This number is not connected through the official WhatsApp Business API, so this plugin cannot use it." The user can connect a Meta Cloud API number in the console.

## Check first

Call `wa_list_numbers`, if it is available. If it works, check the provider as described above, report the number and its real status, and stop. If the number is offline, follow **Disconnected**. Otherwise continue below.

If the only WhatsApp tools available are `wa_list_verifiable_numbers`, `wa_request_number_verification` and `wa_verify_number_otp`, the user is not signed in. In Claude Code, go to **Connect in Claude Code**. In claude.ai or Claude Desktop, the connector was probably added with **No sign-in**. Do not call them. Say: "WhatsApp was added without a sign-in, so it cannot read your chats." The person who added the connector (in an organization, an owner) removes it, because its sign-in cannot be changed after it is added, and adds it again with **API key** or **OAuth**.

Then go to the section for where the user is. If you cannot tell, ask.

## Connect in claude.ai or Claude Desktop

**Set up once.** In an organization an owner does this; on a personal account the user does.

1. On the plugin's page, open **Connectors** and add the connector that the plugin lists.
2. Do not keep **No sign-in**. Open **Sign-in method**, choose **API key**, enter the `wmc_` key, and under **Send as** choose **Authorization: Bearer**. Then select **Add**. In an organization choose **OAuth** instead, because everyone who uses the connector would share the key.

**With OAuth, each person then signs in.**

1. Open the connector and select **Connect**. The Alpha WhatsHub sign-in page opens.
2. Sign in with their own email code, pick one number and its permissions, and allow access.
3. Start a new chat.

A member who sees **Request** or **Not available to org members** needs an owner to do the setup first. If no number is listed on the sign-in page, the user links one in the console, or asks the workspace admin for access to theirs.

Do not suggest **API key** in an organization: everyone who uses the connector would share it.

## Connect in Claude Code

The plugin asks for the API key when it is installed or enabled. If the key is missing or wrong, the user opens the plugin in `/plugin`, configures it with a new key, and restarts Claude Code. The key goes only in that box, never in the chat.

## Keep credentials out of the chat

Never ask for a key, password or code in the chat. If the user pastes a key, do not repeat it, and suggest that they revoke it in the console and make a new one. Do not use `wa_request_number_verification` or `wa_verify_number_otp`; they belong to an older way to connect.

## Disconnected

Treat WhatsApp as disconnected as soon as any WhatsApp tool reports one of these. Do not send anything, including messages that were already approved. If the sign-in is invalid, make no further WhatsApp calls. If only the number is offline, stored chats can still be read.

| What the tool reports | What to say | What fixes it |
|---|---|---|
| 401, unauthorized, invalid or expired token | "WhatsApp is disconnected: the sign-in is no longer valid." | In claude.ai or Claude Desktop, select **Connect** on the connector and sign in again. In Claude Code, enter a new API key from `/plugin` |
| `whatsapp_disconnected`, or the number is logged out, unlinked or offline | "WhatsApp is disconnected: the number is offline, so I cannot send." | Reconnect the number in the [console](https://whatsapp-mcp.alphanso-ai.in/). No new sign-in is needed |

- Do not retry, and do not try another tool or an older way to connect to get around it.
- Do not present chats read earlier in the conversation as current.
- Stay disconnected until the user says they have reconnected. Then check once with `wa_list_numbers`.
- Never try the ids of another number or workspace. Another number needs its own sign-in.
- To change the number in claude.ai or Claude Desktop, the user disconnects the connector, selects **Connect** and picks another number. In Claude Code, they enter the key of the other number from `/plugin`.
- A timeout, a 5xx error or a rate limit is not a disconnection. Report it as a temporary problem.

## Disconnect

In claude.ai or Claude Desktop, the user disconnects the connector in their connectors. This affects only them. In Claude Code, they uninstall the plugin. Deleting the key in the console stops it everywhere.

## Any other error

Report it in one plain sentence. Do not retry more than once.
