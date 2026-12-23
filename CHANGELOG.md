# What's new and feature status

InboxMCP is a hosted service: every update reaches every account as soon as it is live, with nothing to install or upgrade. The current server version is **0.9.0** (13 December 2026). This repository holds InboxMCP's documentation.

Status checked **23 December 2026**. Platform and directory reviews keep the date of their last check. Nothing here implies approval or endorsement by a platform.

## Feature status

### Live now

| Feature | Since | What it gives you |
| --- | --- | --- |
| Your mailboxes, watched for your AI | Beta launch | New mail from QQ Mail, NetEase 163/126, Gmail, Outlook and any IMAP mailbox is collected about every minute. No extra AI account, webhook or file is needed. |
| Your AI remembers what it has handled | 4 Oct | Each AI connection keeps its own progress in InboxMCP, so a scheduled check picks up where the last one stopped and never reports the same email twice. No Notion page or file to look after. |
| Replies only after you confirm | 9 Oct | Your AI drafts; nothing is sent until you confirm the exact email. Sending is its own permission (email:send on the consent page), ticked by default since 6 December and easy to untick. |
| You choose what each AI sees | 10 Oct | Sign in with OAuth: each AI gets only the mailboxes and permissions you tick on the consent page. |
| Sign-in opens as you connect | 10 Oct | Cursor, Grok Bot and Claude open InboxMCP's sign-in as soon as you add the server. |
| Grok Bot | 10 Oct | Add InboxMCP as a custom MCP server from a Bot chat. |
| No duplicate emails | 10 Oct | The same email in several folders or labels reaches your AI once. |
| Large emails read in full | 10 Oct | Quotes and invoices with big attachments reach your AI with their text, not just a subject line. |
| Hard emails never hold up new mail | 10 Oct | Your AI can defer an email it cannot finish yet; new mail keeps coming, and anything that needs you is flagged on the dashboard. |
| Pro plan | 10 Oct | US$10/month for unlimited mailboxes, subject to fair use. |
| Discord community | 11 Oct | [discord.gg/FkRtHzccTq](https://discord.gg/FkRtHzccTq), also linked from the dashboard. |
| Starter prompts | 13 Oct | AI apps that list prompts offer "set up email monitoring" and "check new email" ("keep insurance records" since 3 December). |
| Collection and sending on by default | 13 Oct | A newly added IMAP mailbox starts collecting at once and can send with the login you entered. Existing mailboxes keep their settings and get one-click buttons. |
| Outlook and Microsoft 365 | 17 Oct | **Connect Outlook / Microsoft 365** in the dashboard; no app password. A work account may need its administrator's approval. |
| Change an AI's mailboxes in place | 17 Oct | Tick or untick mailboxes under AI connections; your AI sees the change on its next request, without reconnecting. |
| Search your whole mailbox history | 23 Oct | Your AI finds old emails by keyword, sender and date, opens them without marking them read, and can download an attachment such as a PDF invoice (up to 5 MB). Sent mail is searched too since 3 December. |
| Grok Bot sign-in fix | 28 Oct | Clicking Allow in Grok Bot completes the connection. |
| ChatGPT plugin directory | 29 Oct | Search for InboxMCP under Plugins in ChatGPT. Version 0.8.0 since 7 December: check email, search email history, draft a reply, long-term records and setup, with each email confirmed on a card in the conversation. [ChatGPT guide](https://inboxmcp.ai/support?utm_source=github&utm_medium=docs&utm_campaign=agent_setup#chatgpt-email-assistant). |
| Problems reported once | 29 Oct | Brief mailbox hiccups are retried quietly. You hear about a problem only when it persists, reported once, and again a day later if it is still there. |
| Connections that stay connected | 29 Oct | A connection you use at least once every 30 days stays signed in. |
| Updated Claude directory listing | 30 Oct | Refreshed again on 24 November with a new description. |
| Links to the original email | 30 Oct | Search results link to the original email in InboxMCP, so you open exactly what your AI found. |
| Confirm in your AI chat | 30 Oct | In apps such as Claude Code, the exact email appears in the conversation for you to confirm. On by default, with one switch per connection. |
| Faster new mail | 31 Oct | Each mailbox is checked about every minute, even when many mailboxes are busy. |
| Backups without your email | 31 Oct | Email text, drafts and attachments are never kept in backups, and everything InboxMCP stores is encrypted. |
| Chinese mail read correctly | 5 and 10 Nov | Long Tencent Exmail messages and large Chinese emails are read in full, whatever Chinese encoding (编码) they use. When QQ Mail refuses your authorization code, the dashboard tells you and offers an Update button. |
| Daily check suggestion | 16 Nov | If you only check mail on demand, your AI suggests a daily check once, with steps for your app. |
| Invite a friend | 16 Nov | When a friend joins through your link, adds a mailbox and connects an AI, you both get one more mailbox (up to 2 extra for you). |
| Step-by-step guides | 16 Nov | English and Chinese guides for ChatGPT with QQ Mail, 163 Mail, Outlook and (since 3 December) [Tencent Exmail](https://inboxmcp.ai/guides/chatgpt-tencent-exmail?utm_source=github&utm_medium=docs&utm_campaign=agent_setup), and Grok Bot with Tencent Exmail. |
| Take your time adding a mailbox | 19 Nov | While you fetch an authorization code, your AI's sign-in waits for you, up to 2 hours after each step. |
| A first check with mail in it | 19 Nov | A new account's first check includes up to 10 recent emails from the 72 hours before connecting (catch-up), so you see it working right away. |
| Feedback button and support address | 19 Nov | Feedback from every page and the dashboard, read daily. Support: support@inboxmcp.ai. |
| WeChat Pay prepaid plans | 20 Nov | Plus ¥45/month, ¥240 for 6 months or ¥450/year; Pro ¥75/month, ¥400 for 6 months or ¥750/year. One-time payment, never renews. |
| Confirm in ChatGPT and Claude by default | 22 Nov | The exact email appears in the conversation for you to confirm. |
| Sent folder copies | 23 Nov | Emails your AI sends are saved in your mailbox's Sent folder, as if you had sent them yourself. |
| Undo send | 23 Nov | A confirmed email waits 10 seconds by default (you choose 0–30), so you can still stop it. |
| Signatures and reply threads | 23 Nov | A signature for each mailbox; replies stay in the same conversation. |
| Drafts folder | 23 Nov | Your AI can put a draft in your mailbox's Drafts folder for you to finish in your own mail app. |
| Bounce notices | 23 Nov | If an email bounces, your AI can tell you who didn't get it. |
| Attachments and formatted email | 23 Nov | Your AI can attach a file from an earlier email, you can add your own, and emails can have bold text, lists and links, with a preview. |
| ChatGPT confirmation card | 24 Nov | The exact email shows on a card in your ChatGPT conversation; press **Send** and it goes out, with an undo countdown. |
| What you confirm is what is sent | 24 Nov | Invisible characters are removed from drafts, so the text you confirm is exactly the text your recipients get. |
| Confirm in Cursor | 26 Nov | Cursor shows the exact email in its own dialog: **Submit** sends it, **Cancel** keeps it unsent. |
| Protection from instructions in email | 26 Nov | Text an email hides from people is removed before your AI reads it, and wording aimed at AI assistants is flagged, so your AI won't follow it and tells you. Nothing is hidden from you. |
| ChatGPT dots | 3 Dec | Dots use the InboxMCP plugin from the ChatGPT plugin directory; no custom server is needed. [Dot guide](https://inboxmcp.ai/support.html?utm_source=github&utm_medium=docs&utm_campaign=agent_setup#chatgpt-dot-email-assistant) |
| Muse | 3 Dec | Ask Muse to create a custom connector for https://app.inboxmcp.ai/mcp and choose **Allow** on InboxMCP. [Muse guide](https://inboxmcp.ai/support.html?utm_source=github&utm_medium=docs&utm_campaign=agent_setup#muse-email-assistant) |
| Sharper search in QQ Mail | 3 Dec | Keyword and sender searches, Chinese included, return only the emails that contain your words. |
| Search sent mail | 3 Dec | Your AI finds what you sent someone, a quote, a reply or a file, with each result's recipients. |
| Long-term records | 3 Dec | Your AI keeps your policies, subscriptions, contracts and due dates with the email they came from, reminds you before each is due, and every AI app you connect reads the same records. Insurance template included. Free for 3 months from your first record, then part of Plus and Pro. In ChatGPT since 4 December. |
| Steadier NetEase mail | 4 Dec | Your AI can open many emails in a NetEase mailbox in one go, and a mailbox that only needs a moment is never mistaken for a wrong password. |
| Organize email | 6 Dec | Your AI marks emails read or unread and stars them; nothing is ever deleted or moved. |
| Refund policy | 6 Dec | Monthly payments (and 1- or 6-month prepaid periods) refunded in full within 7 days, annual payments (and 12-month prepaid periods) within 14 days. |
| Sender name | 7 Dec | Recipients see "Your Name <address>" for each IMAP mailbox. |
| Limits against spam | 7 Dec | At most 100 recipients per account in any 24 hours (30 in the first 7 days); 100 drafts a day, 300 on Pro. A mailbox with 5 bounces in a day pauses sending until you resume it. |
| Passwords with accents and symbols | 12 Dec | Mailboxes whose password contains characters such as ä, ö, ü, ß, § or € connect and work. |
| Files your AI makes, up to 10 MB | 13 Dec | AI apps that run commands, such as Claude Code, Cursor and Grok Bot, attach a quote, report or spreadsheet they made through a private upload link. |
| Check each file in the chat | 13 Dec | The confirmation in your AI chat lists every file with its name, size and a link to open it, in the email's language. |
| Other From addresses | 13 Dec | Add an address such as sales@yourcompany.com to an IMAP mailbox, enter the code InboxMCP emails to it, and your AI can send from it. |
| Clearer QQ, 163, Exmail and Gmail codes | 14 Dec | When a code is refused, InboxMCP says where to get the right one: QQ 生成授权码, NetEase 新增授权密码 or Mail Master, the Exmail client-specific password, the Gmail app password. |
| Connect first, add a mailbox later | 14 Dec | ChatGPT and Grok Bot can connect before you add a mailbox: choose **Connect now, add a mailbox later** on the sign-in page. |
| Confirmation card in Claude Duet | 14 Dec | The exact email shows on a card in your Claude Duet conversation; press **Send** and it goes out. |
| One-step confirmation in Claude Code | 23 Dec | In Claude Code in a terminal, a three-line summary shows how many people and files each email has; press **←** then **Enter** and it goes out. |

### In progress or waiting on a platform

| Item | Where it stands | Still needed |
| --- | --- | --- |
| Alipay prepaid plans | WeChat Pay is live (20 November). | Approval of Alipay as a payment method. |
| ChatGPT Dot on each new email | Works today as a private plugin for anyone whose ChatGPT plan has dots; one Pro account handled 537 emails with it from 7 to 13 October. | Phone notifications and long-term reliability, checked on each account. |
| Gmail sign-in with Google | Built, not switched on yet. Gmail works today with an app password; Outlook and Microsoft 365 already use Microsoft sign-in. | Google's app review. |
| Cursor Marketplace | Cursor web and Cursor desktop connect and read mail (18 October). Application resubmitted on 14 November. | Cursor's decision. |
| Grok Bot scheduled checks | The connection works (10 October), and new mail can be pushed to a Grok Routine. | A verified unattended schedule. |
| Meta Muse directory | Muse connects as a custom connector (see above). | Muse's directory review. |
| Claude on each new email | Claude checks your email on a schedule today. | A Claude feature that starts a run when mail arrives. |

### Not currently supported

POP3, attachment analysis (your AI can download an attachment of up to 5 MB), sending from addresses you have not added and verified, and sending without your confirmation.

## Release notes

### 23 December 2026: one-step confirmation in Claude Code

- **One-step confirmation in Claude Code.** When your AI in Claude Code in a terminal sends an email through InboxMCP, a three-line summary shows how many people get it and how many files it carries, then the addresses, subject, files and length. Press **←** then **Enter** and it goes out exactly as drafted; **Esc** keeps it unsent. Your AI shows you the whole email in the chat before it asks.

### 14 December 2026: confirm on a card in Claude Duet

- **Confirm emails on a card in Claude Duet.** When your AI in Claude Duet sends an email through InboxMCP, the exact email shows on a card in the conversation: From, To, Cc, subject, text and each file with an Open button. Press **Send** and it goes out; the card shows the undo countdown, an **Undo** button and the result. It is the same card ChatGPT shows.

### 14 December 2026: connect first, add a mailbox later; clearer codes

- **Connect ChatGPT or Grok Bot before adding a mailbox.** If you have no mailbox in InboxMCP yet, the sign-in page offers **Connect now, add a mailbox later**. The connection completes right away and your AI gets the link to add a mailbox. Add it, tick it for that AI once (InboxMCP asks right after you add it), and your AI reads it from its next request; as your first connection, its first check includes your recent mail too. Cursor gets the same option.
- **Clearer QQ, 163, Exmail and Gmail codes.** When QQ Mail, NetEase 163/126/Yeah, Tencent Exmail or Gmail refuses the code, InboxMCP says where to get the right one: QQ Settings → Account & security → Security settings → 开启服务 / 生成授权码 (changing your QQ password means a new code); NetEase Settings → POP3/SMTP/IMAP → 新增授权密码, or NetEase Mail Master on a phone; the Exmail client-specific password or your company administrator; the Gmail app password. The sign-in page's QQ and NetEase steps show the same paths.

### 13 December 2026 (server 0.9.0): files your AI makes, files in the chat, other From addresses

- **Files your AI makes, up to 10 MB.** AI apps that run commands, such as Claude Code, Cursor and Grok Bot, can attach a quote, report or spreadsheet they made, through a private upload link that works once.
- **Check each file in the chat.** When you confirm an email in your AI chat, every attached file is listed with its name, size and a link to open it (signed in to InboxMCP). Files your AI made are confirmed right there too, and on the ChatGPT card each file has an Open button.
- **The confirmation in the email's language.** A Chinese email is confirmed in Chinese, other emails in English.
- **Other From addresses.** Under Send email, add an address such as sales@yourcompany.com to an IMAP mailbox and enter the 6-digit code InboxMCP emails to it. Your AI can then send an email from that address, and the address shows wherever you confirm. Up to 10 addresses per mailbox.

### 12 December 2026: passwords with accents and symbols

- **Passwords with accents and symbols.** A mailbox whose password contains characters such as ä, ö, ü, ß, § or € now connects, and InboxMCP collects, searches and sends mail with it. Before, adding it stopped with "IMAP connection failed". Nothing to change: add the mailbox again with the same password.

### 8 December 2026: 300 drafts a day on Pro, stars in Sina Mail

- **More drafts on Pro.** On Pro your AI can prepare up to 300 drafts a day (100 on other plans), for example drafts it puts in your Drafts folder for you to send yourself. The sending limit stays the same on every plan.
- **Stars in Sina Mail.** Your AI can star and unstar Sina mail. Sina's own web page and app show only stars set there, so your AI tells you the star appears in your other mail apps.

### 7 December 2026 (ChatGPT plugin 0.8.0): organize email in ChatGPT

- **Organize email in ChatGPT.** ChatGPT marks emails read or unread and stars them in your mailbox, for example to star an invoice or mark handled mail read. Reading and searching still never mark mail read, and nothing is ever deleted or moved.
- **Permission.** New ChatGPT connections include organizing, ticked on the consent page. If you connected before, reconnect once to add it.

### 7 December 2026 (server 0.8.0): sender name and limits against spam

- **Sender name.** Give each IMAP mailbox a name under Send email → Mailbox sending settings, and recipients see "Your Name <address>". The confirmation, the ChatGPT card, the review page and the Sent copy all show it. Gmail and Microsoft mailboxes use the account's own name.
- **Recipient limit.** Each account sends to at most 100 recipients in any 24 hours (To, Cc and Bcc), 30 during its first 7 days. At the limit, your AI tells you which limit it is and when the email can go.
- **Pause after bounces.** When 5 emails from one mailbox bounce within 24 hours, that mailbox pauses sending until you check the recipients and choose **Resume sending**. Receiving is not affected.
- **Dashboard.** The Send email card shows how much of the limit the last 24 hours used.

### 6 December 2026 (server 0.8.0): organize email

- **Mark read, unread and starred.** Your AI marks up to 50 emails at a time read or unread and stars or unstars them in your own mailbox, when you ask or when your saved preferences say so. Only those two marks change: nothing is moved, deleted or sent, and reading never marks mail read.
- **Organize permission.** It starts ticked on the consent page and can be unticked. Connections made before 6 December reconnect once to add it.
- **Sending starts ticked.** Sending (email:send) and its confirmation box start ticked too. Every email is still sent only after you confirm it.
- **Refund policy.** A monthly payment is refunded in full if you ask within 7 days, an annual payment within 14 days; WeChat Pay prepaid periods of 1 or 6 months within 7 days, 12 months within 14 days. Write to support@inboxmcp.ai.
- **Sina Mail.** Folders such as 其它邮件 are now collected, and search no longer fails because of them.

### 4 December 2026 (ChatGPT plugin 0.7.0): long-term records in ChatGPT

- **Long-term records in ChatGPT.** ChatGPT can save your policies, subscriptions, due dates and claim checklists with their source email, and read the same records as your other AI apps.
- **Reminders in the email check.** ChatGPT reminds you of what is coming up when it checks your email.
- **Permissions.** If you connected earlier, reconnect once and tick the two long-term records permissions.

### 4 December 2026 (server 0.7.0): steadier NetEase mail

- **Open many emails at once.** Your AI can open many emails in a NetEase mailbox (163, 126, yeah.net, 188 and NetEase business mail) in one go without getting cut off.
- **The right reason.** When a mailbox only needs a moment, your AI says "retry shortly" instead of asking you to change a password that works. A new code you save in the dashboard is used at once.

### 3 December 2026 (server 0.7.0): search sent mail

- **Search sent mail.** Your AI now searches your Sent folder too, so it can find what you sent someone: last month's quote, a reply to a client or the file you attached.
- **Only what you sent.** Ask for sent mail alone and each result lists its recipients; a name or address finds every email you sent that person.
- **Your usual mailboxes.** Gmail, QQ Mail, Aliyun and other IMAP mailboxes, plus Outlook and Microsoft 365, checked on real mailboxes and in ChatGPT.

### 3 December 2026 (server 0.7.0): long-term records

- **Long-term records.** AI apps forget, and their memory stays inside each app. InboxMCP now keeps long-term records for you: something you hold (an insurance policy, a subscription or a contract), a due date (a premium, renewal or deadline, repeating if you like), a case such as a claim with its checklist, or a note. Each keeps its source, and every AI app you connect with the records permissions reads the same records. Record content is encrypted.
- **Reminders with your email checks.** As a due date nears, your AI reminds you during its regular check: 14 days before by default, then at 7, 3 and 1 days, on the day, and while overdue. Mark a yearly premium paid and it moves to next year.
- **Insurance template.** The built-in insurance guide keeps your AI's answers to the facts in your policies and mail, and lists claim documents as your policy requires.
- **Dashboard.** The **Long-term records** card shows what is coming up, what you hold, cases and notes; correct, export and delete them any time.
- **Plans.** Free for 3 months from your first saved record, then part of Plus and Pro. Reading, reminders, marking done, corrections and deleting always work.
- **Privacy notice and terms** have new sections on long-term records, in English, Chinese and Spanish.

### 3 December 2026 (server 0.6.1)

- **ChatGPT dots use the InboxMCP plugin.** Dots are included in ChatGPT Plus, Pro, Business Standard and Business Premium and use the plugins installed in your ChatGPT account. Install InboxMCP from the ChatGPT plugin directory and ask your dot to check your email every morning. [Dot guide](https://inboxmcp.ai/support.html?utm_source=github&utm_medium=docs&utm_campaign=agent_setup#chatgpt-dot-email-assistant)
- **Guide: ChatGPT with Tencent Exmail.** Six steps, in English and Chinese, from adding your work mailbox to a daily check in ChatGPT. [Guide](https://inboxmcp.ai/guides/chatgpt-tencent-exmail?utm_source=github&utm_medium=docs&utm_campaign=agent_setup)
- **Connect from Muse.** Ask Muse to create a custom connector for https://app.inboxmcp.ai/mcp, sign in to InboxMCP, tick your mailboxes and choose **Allow**. [Muse guide](https://inboxmcp.ai/support.html?utm_source=github&utm_medium=docs&utm_campaign=agent_setup#muse-email-assistant)
- **Sharper search in QQ Mail.** Ask your AI to find emails in QQ Mail by keyword or sender, and it gets only the emails that contain those words, Chinese keywords included.

### 28 November 2026

- **Terms of service updated.** New sections on health and other regulated data (InboxMCP is not offered for protected health information under HIPAA, or other data that needs a specific written agreement, unless that agreement is signed), warranties and liability, and governing law (Singapore). The sign-in card links the [terms](https://inboxmcp.ai/terms) under the Sign in button. English, Chinese and Spanish.

### 25–26 November 2026: confirm in Cursor, protection from instructions in email

- **Confirm in Cursor.** When your AI in Cursor sends an email, Cursor shows the exact email in its own dialog: **Submit** sends it, **Cancel** keeps it unsent. On for connections made through Cursor; switch it for any connection under **My AI connections**.
- **Hidden text removed.** Text an email hides from people is removed before your AI reads it. Your stored mail is unchanged.
- **Wording aimed at AI assistants flagged.** Instructions written to AI in an email, such as "ignore previous instructions", are flagged in English and Chinese, so your AI won't follow them and tells you. Nothing is blocked.
- **Claude reads every instruction.** Claude now gets all of InboxMCP's instructions, so sending and monitoring work more reliably.
- **Fixed:** the authorization page no longer flashes code while it loads.

### 22–24 November 2026 (server 0.6.0): sending like a mail app

Every email is still sent only after you confirm the exact email.

- **Sent folder copies.** Emails your AI sends are saved in your mailbox's Sent folder, Bcc included in your copy.
- **Undo send.** A confirmed email waits your undo time (10 seconds by default), so you can still stop it from the review page or ask your AI to.
- **Signatures and threads.** Each mailbox has its own signature, and replies stay in the same conversation.
- **Drafts folder.** Your AI can put a draft in your mailbox's Drafts folder for you to finish in your own mail app.
- **Bounces.** If an email bounces, the draft shows who didn't get it.
- **Attachments and formatting.** Your AI can attach files from earlier emails, you can add your own on the review page, and emails can use bold text, lists and links, with a preview. Attached files are encrypted and deleted once the email is sent.
- **Confirm in the chat.** On by default for ChatGPT and Claude connections (22 November).
- **ChatGPT confirmation card.** The exact email shows on a card in your ChatGPT conversation; press **Send** and it goes out, with the undo countdown and the result (everyone from 24 November).
- **What you confirm is what is sent.** Invisible characters are removed from the subject and text of a draft.
- **Homepage** section on replying like a mail app, in English, Chinese and Spanish.

### 16–20 November 2026

**Plans and billing**

- **WeChat Pay** (20 November): Plus (¥45/month, ¥240 for 6 months, ¥450/year) and Pro (¥75/month, ¥400 for 6 months, ¥750/year), paid once in CNY; longer periods cost less per month, and the dashboard shows the saving. A prepaid period never renews; buying again starts when the current period ends. PayPal subscriptions in USD are unchanged.
- **Invite a friend** (16–18 November): when a friend who signed up through your link adds a mailbox and connects an AI, you both get one more mailbox (up to 2 extra for you).

**Getting started**

- **Take your time adding a mailbox** (19 November): your AI's sign-in waits up to 2 hours after your last step, so fetching a QQ or 163 authorization code or a Gmail app password no longer makes it expire. With no mailbox yet, the sign-in page shows the steps for QQ Mail, NetEase 163/126, Gmail and Outlook.
- **A first check with mail in it** (19 November): a new account's first check includes up to 10 inbox emails from the 72 hours before connecting (catch-up), so you see it working right away; they never arrive a second time.
- **Daily check suggestion** (16 November): if you only check mail on demand, your AI and the dashboard suggest a daily check once, with steps for ChatGPT, Grok Bot, Claude or other apps.
- **Guides** (16 November): English and Chinese step-by-step pages for ChatGPT with QQ Mail, 163 Mail and Outlook, and Grok Bot with Tencent Exmail.
- **ChatGPT plugin 0.5.0** (17 November): four skills (check email, search email history, draft a reply, setup) and a new About text on the directory page.

**Reading mail**

- Emails in some NetEase 163 folders are now read correctly (19 November).
- Searches stay quick when several of your AI apps search at once (19 November).

**Support**

- A **feedback button** on every website page and in the dashboard; feedback is read daily (19 November).
- The support and refund address is now **support@inboxmcp.ai** (19 November).

### 17 October – 16 November 2026

**ChatGPT**

- **In the ChatGPT plugin directory** since 29 October. Search for InboxMCP under Plugins, connect, and ask "Check my email and tell me what needs a reply"; ChatGPT can schedule a daily check.
- The website and dashboard now send ChatGPT users to the [plugin guide](https://inboxmcp.ai/support?utm_source=github&utm_medium=docs&utm_campaign=agent_setup#chatgpt-email-assistant) (14 November).

**Reading mail**

- **Outlook and Microsoft 365** connect with Microsoft sign-in (17 October), and you can change an AI's mailboxes in place.
- **History search** (23 October): your AI searches the whole history of your mailboxes, opens any result without marking it read and can download an attachment of up to 5 MB.
- **Links to the original email** (30 October): search results link to the original email in InboxMCP.
- **Faster new mail** (31 October): each mailbox is checked about every minute.
- **Tencent Exmail and Feishu:** emails that showed only their subject are read in full (28 October and 5 November).
- **Large Chinese emails** (10 November) are read correctly and no longer hold up other mail.

**Connections**

- **Grok Bot sign-in** (28 October): clicking Allow completes the connection.
- **A clear message when a login is refused** (28 October, 10 November): when NetEase or QQ Mail refuses your code, the dashboard says so and offers an **Update password or authorization code** button.
- **Problems reported once** (29 October): your AI hears about a mailbox problem only when it persists, and again a day later if it is still there. The dashboard always shows the current state.
- **Connections that stay connected** (29 October): a connection you use at least once every 30 days stays signed in.

**Outgoing email**

- **Confirm in your AI chat** (30 October): in apps such as Claude Code, the exact email appears in the conversation and is sent only when you accept it. Other apps use the InboxMCP review page. One switch per connection, on by default.
- After sending, InboxMCP checks your Sent folder to make sure the email went out.

**Privacy**

- **Backups without email content** (31 October): email text and drafts are never kept in backups.

### 13 October 2026

- **Updates without interruptions.** Your AI's requests are no longer interrupted when InboxMCP is updated.
- **The real text of every email.** Emails whose plain-text version is empty or just says "View online" now reach your AI with their real text, and an email with only an attachment lists the attachment instead of arriving blank.
- **Unfinished mail no longer crowds out new mail.** An email your AI leaves unfinished comes back after newer mail, and repeated trouble is flagged for you to review.
- **ChatGPT Dot.** The [Dot guide](https://inboxmcp.ai/support.html?utm_source=github&utm_medium=docs&utm_campaign=agent_setup#chatgpt-dot-email-assistant) covers who can set it up and the current steps.
- **Sending offered when you connect.** Claude and similar apps can offer sending as you connect; you still decide on the consent page, and each draft needs your confirmation.
- **Clearer consent page.** It explains what each choice means and where to set up a schedule.
- **Starter prompts.** "Set up email monitoring" and "check new email", for AI apps that list prompts.
- **Collection and sending on by default for new mailboxes.** Adding a mailbox now starts collection and turns on sending in one step, using the login you entered; if your provider does not allow it, receiving is unaffected. Existing mailboxes get one-click buttons on the Send email card. The privacy notice and terms describe the change.
- **Mailbox providers.** The [support page](https://inboxmcp.ai/support?utm_source=github&utm_medium=docs&utm_campaign=agent_setup#mailbox-providers) lists every supported provider, Chinese personal and business mail included.

### 10–11 October 2026

**Connecting your AI**

- **You choose each permission.** The consent page lists each permission with a checkbox, and your AI gets exactly what you leave ticked. Reading is required.
- **No silent upgrades.** An existing connection never gains a permission by itself; to add one, reconnect and tick it.
- **Sign-in as you connect.** Cursor, Claude and Grok Bot open InboxMCP's sign-in as soon as you add the server, and Cursor's desktop app connects too.
- **One click is enough.** A double click on Allow no longer shows an error.

**Reading mail**

- **No duplicates.** Copies of the same email in other folders or labels, moves and resends no longer show up as new mail.
- **Your AI's own history.** Your AI can list the emails it has already handled.
- **Large emails.** Requests for quotation and invoices with big attachments reach your AI with their text, without being marked read.

**Processing progress**

- Hard-to-read emails no longer block new mail. Your AI can defer one only while a retry can help; otherwise it decides from what it can read and tells you when something might matter. The dashboard shows the counts.

**Outgoing email safety**

- What you review is exactly what your recipients get: recipients and subjects cannot look different on the review page from what is delivered.

**Plans and billing**

- **Pro** at US$10/month: unlimited mailboxes, subject to fair use. When you upgrade from Plus, the Plus renewal stops once Pro is paid.
- An unpaid checkout no longer blocks buying another plan.

**Guides and community**

- Grok Bot setup was added to the setup guides.
- The Discord community opened, with an invitation card on the dashboard.

### 9 October 2026: 0.4.0

- **Replies you confirm.** Your AI drafts an email, you confirm the exact email, and only then is it sent.
- A dashboard checklist guides your first email test.
- InboxMCP is listed in the official MCP Registry.

### Earlier in October 2026

- **8 Oct:** emails that had not been fully read are completed in the background, without holding up your AI.
- **7 Oct:** a ChatGPT Dot handled a test email on its own, posted a reminder and saved its progress.
- **4 Oct:** each AI connection keeps its own progress, so scheduled checks pick up where they left off. The Claude Community connector became visible.

Questions or feature requests: [Discord](https://discord.gg/FkRtHzccTq) or [support](https://inboxmcp.ai/support?utm_source=github&utm_medium=docs&utm_campaign=agent_setup).
