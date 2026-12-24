# Alphanso WhatsSynk: publish કરવાની માર્ગદર્શિકા

આ file તમારા માટે છે. તેને plugin folder કે GitHub repo માં મૂકવાની જરૂર નથી.

## 1. હમણાં test કરો (Claude Code)

```bash
unzip alphanso-whatssynk.zip
claude plugin validate ./alphanso-whatssynk
claude --plugin-dir ./alphanso-whatssynk
```

Session માં `/mcp` લખીને `whatsapp` server connected છે કે નહીં તે જુઓ. પછી લખો: "Connect my WhatsApp".

Token કોઈ file માં ન લખો. Plugin તે user પાસેથી માગે છે (`userConfig`).

## 2. Server માં કરવાના ફેરફાર

### OAuth 2.0

Directory માં login વાળા remote server માટે OAuth 2.0 ફરજિયાત છે. હાલનો `wmn_` token Claude Code માટે ચાલે, public listing માટે નહીં. Cowork token માગતું નથી, એટલે ત્યાં આ connector load નહીં થાય.

OAuth તૈયાર થાય પછી:

1. `.mcp.json` માંથી આખો `headers` ભાગ કાઢી નાખો
2. `plugin.json` માંથી `userConfig` કાઢી નાખો
3. README અને `connect-account/SKILL.md` માં token ની વાત બદલો
4. `version` વધારો

### Tool annotations

દરેક tool ને `title` અને લાગુ પડતા hints આપો. આ મારી ભલામણ છે; તમારા code પ્રમાણે ચેક કરો.

| Tool | readOnlyHint | destructiveHint |
| --- | --- | --- |
| `get_connection_status` | true | false |
| `list_chats` | true | false |
| `get_chat_messages` | true | false |
| `get_unread_messages` | true | false |
| `search_messages` | true | false |
| `list_contacts` | true | false |
| `get_contact_details` | true | false |
| `summarize_chat` | true | false |
| `summarize_unread_chats` | true | false |
| `connect_whatsapp` | false | false |
| `generate_qr_code` | false | false |
| `disconnect_whatsapp` | false | true |
| `send_message` | false | true |
| `send_media_message` | false | true |
| `reply_to_message` | false | true |

કોઈ read tool message ને "read" (blue tick) કરી દેતું હોય, તો તે read-only નથી. તેને `readOnlyHint: false` આપો.

### Data

- ફક્ત જરૂરી messages જ process કરો
- Conversation નો વધારાનો data log ન કરો
- User disconnect કરે ત્યારે તેનું session કાઢી નાખો

## 3. Submit પહેલાં તૈયાર રાખો

- [ ] Privacy policy ની URL: શું store થાય, કેટલો સમય, કોની સાથે share થાય, contact. પછી `plugin.json` માં `"privacyPolicyUrl": "https://..."` ઉમેરો
- [ ] README ના Data ભાગમાં server કેટલો સમય data રાખે છે તે ઉમેરો
- [ ] Documentation ની URL અને support email
- [ ] Icon: ચોરસ PNG, 512 થી 2048 px, 2 MB થી નાનો, `.claude-plugin/icon.png` તરીકે. પહેલી વાર submit કરતાં પહેલાં મૂકો, પછી બદલાતો નથી
- [ ] Reviewer માટે data ભરેલું test account
- [ ] દરેક tool જાતે ચલાવીને test કરેલું
- [ ] WhatsApp API ની permission નો જવાબ (નીચે જુઓ)

## 4. WhatsApp નું મુખ્ય જોખમ

QR code થી linked device તરીકે જોડાવું એ સામાન્ય રીતે WhatsApp ની official API નથી. Submission form પૂછે છે કે API તમારી છે, partner ની permission થી છે, કે એવી third party ની છે જેના પર તમારો control નથી. સાચો જવાબ આપો.

- આ કારણે submission reject થઈ શકે
- Users ના WhatsApp account પર પ્રતિબંધ આવી શકે
- વધુ સલામત રસ્તો Meta ની official WhatsApp Business Platform છે, પણ તે business number માટે છે અને personal chats વાંચવાનું કામ તેમાં આ રીતે નહીં થાય

Development માં વધુ ખર્ચ કરતાં પહેલાં mcp-review@anthropic.com ને પૂછી લો.

## 5. GitHub પર મૂકો

```bash
cd alphanso-whatssynk
git init -b main
git add .
git commit -m "Add Alphanso WhatsSynk plugin"
git remote add origin https://github.com/YOUR-ORG/alphanso-whatssynk.git
git push -u origin main
```

Publish થતાં પહેલાં repo public હોવી જોઈએ.

## 6. Submit કરો

https://claude.ai/directory/manage પર બે submission કરો:

1. **MCP connector**: `https://whatsapp-mcp.alphanso-ai.in/mcp`
2. **Plugin bundle**: GitHub repo ની URL

Team plan માં Owner જ submit કરી શકે. બંને submission એક જ organization માંથી કરો.
