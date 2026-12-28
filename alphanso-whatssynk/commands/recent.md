---
description: Summarize WhatsApp chats from the last 24 hours and list what needs a reply
---

Use the WhatsApp tools to find the chats active in the last 24 hours and read their messages. Follow the `read-chats` skill to present the result, with chats that need a reply first. If no chat tools are available, or a tool returns 401 or says the account is not connected, stop and use the `connect-account` skill.

Then offer draft replies. Do not send anything without the user's approval.
