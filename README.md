# Shirli Chat

Review customer messages from the channels your business has connected to Shirli. Find requests that need attention, draft an answer in the customer's language or take over a specific conversation. This package has no phone or outbound messaging tools.

## Connect

1. Choose **Connect** in your assistant. If it asks for the server address, use `https://shirli.berma.ai/mcp/chat` over Streamable HTTP.
2. Sign in at Shirli, check the account and select the business. Each channel requires an active Shirli Chat plan and a connected account.
3. Choose which permissions to grant and approve. Return to the assistant using the confirmation link if your browser stays open. If the request expires, start again from **Connect**.
4. Ask “Which Instagram conversations are waiting for me?” Review any suggested reply in Shirli before sending it there.

בוחרים בחיבור מתוך העוזר, נכנסים לשירלי ובוחרים את העסק. מסמנים את ההרשאות הרצויות ומאשרים. אם לא חזרתם אוטומטית לעוזר, לוחצים על הקישור במסך האישור. אפשר לשאול ״מי מחכה לתשובה בוואטסאפ?״. טיוטה נשארת אצלכם עד שתשלחו אותה בעצמכם בשירלי.

## Try these requests

- “Which of my WhatsApp, Instagram and Messenger channels are connected?” This checks status without opening customer messages.
- “Show the WhatsApp conversations that need a human reply.” Choose a single thread from the resulting list.
- “Summarize that thread and draft a short reply in Hebrew.” The suggested text stays in the assistant.
- “I want to take over this conversation. Pause automatic replies for this thread.” This changes one thread. Check the pause status and use the link to reply in Shirli.

If a channel is missing, check its plan and account connection in Shirli. If a permission is missing, reconnect and select that permission. For a sign-in with the wrong account, sign out on the approval page, then use the intended account and business. To report a problem privately, email the support address below with the channel and time, leaving out message text, passwords and sign-in codes.

## Permissions

| Permission | What it lets the assistant do |
| --- | --- |
| `chats:read` | Check connected channels and list conversations, including names and waiting status. |
| `chats:messages` | Read authorized customer messages to summarize or draft a reply. |
| `chats:pause` | Pause automatic replies for one selected conversation when you explicitly ask to take over. |

The assistant receives the business data that you authorize and request. Grant message access when you need the text of a conversation. Drafts stay in your assistant. A takeover can interrupt automatic replies. Check the expiry before leaving the thread. You can revoke the connection in Shirli.

Connecting an assistant does not supply model credits for automatic replies. Your Shirli subscription, channel access and your assistant provider's terms still apply. This package contains instructions and a remote connector configuration. It has no local executable.

## Support

[Connection help](https://shirli.berma.ai/en/integrations/assistants) · [Privacy](https://shirli.berma.ai/privacy/) · [Terms](https://shirli.berma.ai/terms) · [Email Berma](mailto:admin@berma.ai)

Published by BERMA AI TECHNOLOGIES LTD. The MIT license covers this package.
