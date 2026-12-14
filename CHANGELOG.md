# What's new and feature status

InboxMCP is a hosted service, so updates reach every account when they are deployed; there is nothing to install or upgrade. The MCP server reports version **0.9.0** since 13 December (0.8.0 from 6 December, 0.7.0 from 3 December, 0.6.1 from 26 November, 0.6.0 from 24 November; the changes between 10 October and then were deployed under 0.4.0). This repository holds documentation only, not the server's source code.

Status checked **14 December 2026**; the ChatGPT plugin's review state was checked on 7 December, other platform and directory review states on 24 November. Platform and directory review states keep the date of their last recorded check. Nothing here implies approval or endorsement by a platform.

## Feature status

### Live now

| Feature | Since | Notes |
| --- | --- | --- |
| Independent mailbox collection over IMAP (TLS, port 993) | Beta launch | Runs without Grok, webhooks or an external state service. Collection is periodic, normally about every 60 seconds. |
| Built-in processing progress for each AI connection | 4 Oct | `get_email_monitor_state` → `claim_email_batch` → `complete_email_batch`. No Notion page, Drive file or client cursor. |
| Owner-confirmed outgoing email | 9 Oct (0.4.0) | Needs mailbox sending (on by default for new IMAP mailboxes since 13 Oct), a separate `email:send` grant (ticked by default on the consent page since 6 Dec, with its confirmation box), and the owner's confirmation of every exact draft. |
| Per-permission consent | 10 Oct | The owner ticks each requested permission. Details below. |
| Connect-time sign-in for Cursor, Grok Bot and Claude | 10 Oct | Anonymous `initialize` now receives the OAuth challenge, which is what starts these clients' sign-in. |
| Grok Bot as a custom MCP server | 10 Oct | Connection verified on 10 October through Cursor's hosted client. Scheduled MCP processing in Grok Bot is not yet verified. |
| Message-ID deduplication and `list_consumer_receipts` | 10 Oct | 14 MCP tools at the time (17 since 23 October). |
| Text of large IMAP messages | 10 Oct | Read selectively instead of headers only. |
| Deferral reporting that never blocks new mail | 10 Oct | `retry_can_help`, `needs_owner_review` and `expired_deferred_events`, also shown on the dashboard. |
| Pro plan | 10 Oct | US$10/month, unlimited mailboxes subject to fair use, with an automatic safeguard at 100 active mailboxes. |
| Discord community | 11 Oct | [discord.gg/FkRtHzccTq](https://discord.gg/FkRtHzccTq), also linked from a dismissible dashboard card. |
| Sending offered at connect | 13 Oct | The connect-time challenge now requests `email:send`, so clients such as Claude can offer it. It has its own confirmation box (both start ticked since 6 Dec), and every draft still needs the owner's approval. |
| Directory health checks answered again | 13 Oct | Recognised directory health checks get a data-free `initialize`. Glama reports InboxMCP as healthy with 14 tools (tested 13 October 00:13 UTC). Every other client keeps the connect-time OAuth challenge. |
| MCP prompts | 13 Oct | `set_up_email_monitoring` and `check_new_email`, for clients that list connector prompts. |
| Outlook and Microsoft 365 with Microsoft sign-in | 17 Oct | **Connect Outlook / Microsoft 365** in the dashboard; no app password. Work tenants may need their administrator's approval. New mail is collected about every minute. |
| Change an AI connection's mailboxes in place | 17 Oct | Tick or untick mailboxes under AI connections; the agent sees the change on its next request, without reconnecting. |
| Collection and sending on by default | 13 Oct | A newly added IMAP mailbox starts collecting and, after a verified SMTP sign-in with the same login, can send. Either can be unticked before saving. Existing mailboxes keep their settings and get one-click buttons. |
| History search and attachment download | 23 Oct | `search_emails`, `read_search_result` and `fetch_attachment` (up to 5 MB). Every folder except Drafts is searched at the provider (Sent since 3 December). 17 MCP tools in total. |
| Grok Bot sign-in fix | 28 Oct | Clicking Allow in Grok Bot completes the connection. |
| ChatGPT plugin directory | 29 Oct | Public plugin; version 0.8.0 (25 tools; five skills: check email, search email history, draft a reply, long-term records, setup) published 7 December, with marking emails read, unread and starred, sent mail search, long-term records and each email confirmed on a card in the conversation. [ChatGPT guide](https://inboxmcp.ai/support?utm_source=github&utm_medium=docs&utm_campaign=agent_setup#chatgpt-email-assistant). |
| Problems reported once, only when they persist | 29 Oct | A collection error reaches the AI after about 10 minutes of failed polls (a refused login after 3), flagged `notify_owner` once and again after 24 hours if unresolved. |
| Sliding connection lifetime | 29 Oct | Each token refresh restarts the 30-day window; an idle connection still expires. |
| Updated Claude directory listing | 30 Oct | All 17 tools and optional owner-confirmed sending; refreshed on 24 November with a new description and 19 tools. |
| View links on search results | 30 Oct | `read_search_result` returns `view_url` when InboxMCP retains its own copy, otherwise null. |
| Send confirmation in the AI client | 30 Oct | Clients on MCP `2026-07-28` with form elicitation, such as Claude Code, show the exact draft in the conversation. Per-connection switch, on by default. `sent_check` looks for the sent copy. |
| Parallel collection | 31 Oct | Up to 12 mailboxes at once, at most 6 per mail server, so each mailbox is checked about every minute. |
| Backups without email bodies | 31 Oct | Bodies, event payloads and drafts are left out of backups. |
| Chinese mail and QQ login fixes | 5 and 10 Nov | Long Tencent Exmail messages, large emails whose gb2312 headers carry GBK text, and refused QQ logins (now `login_rejected`). |
| Daily check suggestion | 16 Nov | A connection that only checks mail on demand gets `daily_check_suggestion` once (at most every 7 days) and a dismissible dashboard tip. |
| Invite a friend | 16 Nov | Once a friend who signed up through your link has a mailbox and a connected AI, both accounts get one more mailbox (up to 2 extra for the inviter). |
| Step-by-step guides | 16 Nov | English and Chinese guides for ChatGPT with QQ Mail, 163 Mail, Outlook and (since 3 December) [Tencent Exmail](https://inboxmcp.ai/guides/chatgpt-tencent-exmail?utm_source=github&utm_medium=docs&utm_campaign=agent_setup), and Grok Bot with Tencent Exmail. |
| Longer authorization window | 19 Nov | A pending AI authorization stays open 2 hours after the owner's last step (at most 12 hours), and the consent page shows provider steps when the account has no mailbox yet. |
| First check catch-up | 19 Nov | A new account's first progress-tracking connection also receives up to 10 inbox emails from the 72 hours before consent, marked `catch_up: true`. A newly added mailbox stores them on its first sync. |
| Feedback button and support address | 19 Nov | Feedback from every website page and the dashboard, read daily. Support: support@inboxmcp.ai. |
| In-chat confirmation on by default for ChatGPT and Claude | 22 Nov | Where the client shows MCP confirmation forms, the owner confirms the exact email in the conversation; other clients confirm at the review link until the owner turns it on per connection. |
| Sent folder copies | 23 Nov | For IMAP mailboxes InboxMCP saves the sender's copy (with Bcc, as Gmail does) in the Sent folder unless the provider kept one. Per-mailbox switch, on by default. |
| Undo send | 23 Nov | A confirmed email waits 10 seconds by default (0–30) before it is submitted; `cancel_email_send` or the review page stops it. |
| Signatures and reply threads | 23 Nov | A plain-text signature per mailbox; replies carry the full References chain. |
| Drafts in the mailbox | 23 Nov | `save_draft_to_mailbox` places a draft in the mailbox's Drafts folder for the owner to send; InboxMCP never sends it afterwards. |
| Bounce notices | 23 Nov | Delivery reports about a sent draft show in `get_email_draft` as bounced or delayed, per recipient. |
| Attachments and formatted email | 23 Nov | From earlier emails (`message_ref` + `attachment_id`), small AI-made files (40 KB) or the owner's uploads on the review page; up to 10 files, 10 MB each, 15 MB in all (about 2 MB for Microsoft or Google sign-in mailboxes). `format: markdown` adds HTML rendered from the reviewed text, with a preview. |
| ChatGPT confirmation card | 24 Nov | In a ChatGPT conversation `send_email` shows the exact email on a card; **Send** confirms it, and the card shows the undo countdown and the result. `confirm_email_send` is called only by the card. |
| Invisible characters removed from drafts | 24 Nov | Zero-width characters, hidden tag characters and similar text are removed when a draft is prepared, so the confirmed text is exactly what is sent. |
| WeChat Pay prepaid plans | 20 Nov | Plus ¥45/month, ¥240 for 6 months or ¥450/year; Pro ¥75/month, ¥400 for 6 months or ¥750/year, on a Stripe-hosted page. The dashboard shows each longer period's monthly equivalent and saving. One-time, never renews; a second purchase starts when the current period ends. |
| Send confirmation in Cursor IDE | 26 Nov | Cursor IDE shows the exact email in its own dialog while `send_email` waits (up to 3 minutes). **Submit** sends it (`approved_via: client_session`); **Cancel**, or no answer, keeps the draft at `review_url`. Connections authorized through Cursor's own callback start with it on; any connection can be switched under **My AI connections**. |
| Protection from instructions in email | 26 Nov | Text an email hides from people (hidden HTML, invisible characters) is removed before agents read it, reported in `hidden_content_removed`. Wording addressed to AI assistants is flagged in `security_flags` with a `security_note`. Nothing is blocked or hidden from the owner. |
| ChatGPT dots use the InboxMCP plugin | 3 Dec | Dots are included in ChatGPT Plus, Pro, Business Standard and Business Premium and use the plugins installed in the ChatGPT account, so a dot reads the mailboxes you authorize through the InboxMCP plugin from the ChatGPT directory. No custom MCP server is needed. [Dot guide](https://inboxmcp.ai/support.html?utm_source=github&utm_medium=docs&utm_campaign=agent_setup#chatgpt-dot-email-assistant) |
| Muse | 3 Dec | Ask Muse to create a custom connector for `https://app.inboxmcp.ai/mcp`; choosing **Allow** on InboxMCP completes the connection. [Muse guide](https://inboxmcp.ai/support.html?utm_source=github&utm_medium=docs&utm_campaign=agent_setup#muse-email-assistant). |
| Keyword search on QQ Mail | 3 Dec | `search_emails` keywords and sender names, Chinese included, match only the emails that contain them. QQ Mail answers a full-text search with every message, so InboxMCP searches the subject, sender and body there. On every server, a search that finds mail is checked once with a made-up word, and InboxMCP switches to search keys the server honours when that word also finds mail. |
| Search sent mail | 3 Dec | `search_emails` also searches the Sent folder, so your AI can find what you sent someone: a quote, a reply or a file. `folders` `sent` searches only sent mail, with each result's `recipients`, and keywords match recipients too; `received` leaves Sent out. IMAP mailboxes such as Gmail, QQ Mail and Aliyun, and Outlook. |
| Long-term records (server 0.7.0) | 3 Dec | The owner's memory across AI apps: items, due dates, cases with checklists and notes, each with its source, read by every AI connection with `records:read`. Due dates come back as reminders with email checks; an insurance template keeps answers to facts. Four tools (24 in total), `records:read` / `records:write`, prompt `keep_insurance_records`, dashboard card. Free for 3 months from an account's first record, then part of Plus and Pro. In ChatGPT through the InboxMCP plugin since 4 December (plugin 0.7.0). |
| Organize email (server 0.8.0) | 6 Dec | `mark_emails` marks up to 50 emails read or unread and stars or unstars them in the owner's mailbox, with the new `email:organize` permission (25 tools). Only the `\Seen` and `\Flagged` marks change; nothing is moved, deleted or sent. IMAP mailboxes; mailboxes connected through Microsoft or Google sign-in report `unsupported`. |
| Sending and organizing start ticked | 6 Dec | `email:send` with its confirmation box and `email:organize` start ticked on the consent page like the other permissions; every email still needs the owner's confirmation. |
| Sender name | 7 Dec | Each IMAP mailbox can send as "Name <address>", set under Send email → Mailbox sending settings; shown in the confirmation dialog, the ChatGPT card, the review page and the Sent copy. Gmail and Microsoft mailboxes use the account's own name. |
| Limits against spam | 7 Dec | 100 recipients per account in any 24 hours (To, Cc and Bcc), 30 during the first 7 days; 100 drafts in 24 hours, 300 on Pro since 8 December. 5 bounced emails within 24 hours pause a mailbox's sending until the owner resumes it. |
| Refund policy | 6 Dec | Monthly payments (and 1- or 6-month prepaid periods) refunded in full on request within 7 days, annual payments (and 12-month prepaid periods) within 14 days. |
| Paced sign-ins for NetEase mail | 4 Dec | At most two connections at a time to a 163, 126, yeah.net, 188 or NetEase business mailbox. After a mail server refuses a sign-in, InboxMCP waits a minute before signing in to that mailbox again; a sign-in refused for signing in too often is reported as `login_throttled`, with a retry time, not as a changed password. |
| Passwords with accents and symbols | 12 Dec | An IMAP mailbox whose password contains characters such as ä, ö, ü, ß, § or € connects, and InboxMCP signs in with it to collect, search and send mail. |
| Files your AI makes, up to 10 MB (server 0.9.0) | 13 Dec | `create_attachment_upload` returns a one-time upload link (one PUT, up to 10 MB, valid for an hour) and a ready `curl -T` command; `prepare_email_draft` attaches the file with `{"upload_id": ...}`. 26 tools. |
| Check each file in the chat | 13 Dec | The confirmation in the AI chat lists every attached file with its name, size and a link the signed-in owner opens; the ChatGPT card has an Open button per file. Files the AI made are confirmed there too. The confirmation follows the email's language. |
| Other From addresses | 13 Dec | Addresses the owner adds to an IMAP mailbox and verifies with an emailed code; `get_sending_status` lists them in `from_aliases`, and `prepare_email_draft` sends one email from one with `from_address`. Up to 10 per mailbox. |
| Clearer QQ, 163, Exmail and Gmail codes | 14 Dec | A refused login names where that provider issues the right code: QQ 生成授权码, NetEase 新增授权密码 or Mail Master, the Exmail client-specific password, the Gmail app password. |
| Connect ChatGPT or Grok Bot before adding a mailbox | 14 Dec | **Connect now, add a mailbox later** on the sign-in page, for an account with no mailbox yet. The connection reads nothing until the owner adds a mailbox and ticks it for that connection; until then the AI gets owner action `add_mailbox` with the dashboard link. |
| Confirmation card in Claude Duet | 14 Dec | In Claude Duet `send_email` shows the exact email on a card in the conversation (From, To, subject, text, files); **Send** confirms it, and the card shows the undo countdown and the result. `confirm_email_send` is called only by the card. |

### In progress or waiting on a platform

| Item | Current state | Still needed |
| --- | --- | --- |
| Alipay prepaid plans | WeChat Pay is live (20 November). Alipay is waiting for Stripe's approval of the payment method. | Stripe's approval. |
| ChatGPT Dot event-triggered runs | Live for anyone whose ChatGPT plan has dots, as a private plugin. One Pro account ran from 7 to 13 October with daily subscription renewal and 537 emails completed. | Mobile push and long-term reliability. Each account still needs its own check. |
| Native Gmail sign-in | Built and tested with synthetic provider responses. **Not enabled in production.** (Microsoft sign-in is live since 17 October.) | Google app registration and review, followed by real authorization, collection and refresh tests. Until then, Gmail uses IMAP with an app password. |
| Cursor Marketplace | Cursor web and Cursor Desktop both completed sign-in and read mail on 18 October. Not listed yet; the application was resubmitted on 14 November with a plugin package (17 tools, three skills). | The marketplace decision. |
| Grok Bot scheduled processing | The MCP connection works (10 October). The optional webhook Routine has passed single synthetic and real replies. | A Routine or schedule that calls InboxMCP tools unattended, and batch delivery. |
| Meta Muse | Connects as a custom connector (live, see above). Directory application submitted; no review decision as of 14 November. | Muse's directory review and an official event contract. |
| Claude wake-on-arrival | Not available on ordinary Claude plans. Scheduled tasks are the supported route. | A platform feature for arrival-triggered runs. |
| Community directory | Glama is healthy (checked 14 November). InboxMCP was added to [awesome-remote-mcp-servers](https://github.com/punkpeye/awesome-remote-mcp-servers) on 15 October (PR #1126), but the entry is no longer in the list (checked 26 November). | A new submission, if wanted. |

### Not currently supported

POP3, attachment analysis (your AI can download an attachment of up to 5 MB), arbitrary sender addresses and autonomous sending without owner confirmation.

## Release notes

### 14 December 2026: the confirmation card in Claude Duet

- **Confirm emails on a card in Claude Duet.** When your AI in Claude Duet calls `send_email`, the exact email shows on InboxMCP's card in the conversation: From, To, Cc, subject, text and each file with an Open button. **Send** on the card confirms it (`approved_via: client_card`); the card shows the undo countdown, **Undo**, and the result. It is the card ChatGPT has shown since 24 November.

### 14 December 2026: connect first, add a mailbox later; clearer QQ and 163 codes

- **Connect ChatGPT or Grok Bot before adding a mailbox.** When an account has no mailbox yet, the sign-in page that ChatGPT or Grok Bot opens offers **Connect now, add a mailbox later**. The connection completes with the permissions the owner ticked and reads no mail yet. `list_mailboxes` and `get_email_monitor_state` return the owner action `add_mailbox` with the dashboard link (`/app#mailboxes-card`), flagged `notify_owner` so the AI passes it on. After adding a mailbox, InboxMCP asks which AI connections may read it; once the owner ticks this connection, the AI reads that mailbox from its next request, and as the account's first connection its first check also includes recent mail. Grok Bot signs in through Cursor's hosted callback, so Cursor gets the same option.
- **Clearer QQ, 163, Exmail and Gmail codes.** When QQ Mail, NetEase 163/126/Yeah, Tencent Exmail or Gmail refuses the code, the message names where that provider issues the right one: QQ Settings → Account & security → Security settings → 开启服务 / 生成授权码 (16 characters; a QQ password change invalidates it); NetEase Settings → POP3/SMTP/IMAP → 新增授权密码, or NetEase Mail Master on a phone; the Exmail client-specific password or the company administrator; the Gmail app password. The sign-in page's QQ and NetEase steps use the same paths.

### 13 December 2026 (server version 0.9.0): files your AI makes, files in the chat confirmation, other From addresses

- **Files your AI makes, up to 10 MB.** New tool `create_attachment_upload`: your AI names the file and gets a one-time upload link and a ready `curl -T` command. It sends the file with one PUT (up to 10 MB; the link works once and for an hour), then passes `{"upload_id": ...}` in `prepare_email_draft`'s `attachments`. The file never passes through the chat as base64, so AIs that run commands, such as Claude Code, Cursor and Grok Bot, attach quotes, reports and spreadsheets they made. A file must be what its name says: a `.pdf` must be a PDF.
- **Check each file in the chat.** When you confirm an email in your AI chat, the confirmation lists every attached file as "name · size · where it came from" with a link to open it; signed in to InboxMCP, the link downloads the file. Files your AI made are now confirmed in the chat like files from earlier emails. On the ChatGPT card each file has an Open button.
- **The confirmation in the email's language.** A Chinese email gets its confirmation in Chinese, other emails in English. In Claude Code the question fits in its first lines and says which keys accept it; the email itself is shown line by line below.
- **Other From addresses.** Under Send email → mailbox options, add an address such as sales@yourcompany.com to an IMAP mailbox. InboxMCP emails a 6-digit code to it through the mailbox's own login; enter the code and the address is verified. `get_sending_status` lists verified addresses in `from_aliases`, and `prepare_email_draft` takes `from_address` to send one email from one of them; the From address is shown wherever the owner confirms. Bounces still come back to the mailbox itself. Up to 10 addresses per mailbox.

### 12 December 2026: passwords with accents and symbols

- **Passwords with accents and symbols.** An IMAP mailbox whose password contains characters such as ä, ö, ü, ß, § or € now connects, and InboxMCP signs in with it to collect mail, search it and send email. Before, adding such a mailbox stopped with "IMAP connection failed". InboxMCP sends these passwords as UTF-8 (IMAP `AUTHENTICATE PLAIN`, SMTP `AUTH PLAIN` or `AUTH LOGIN`); other passwords sign in exactly as before.

### 8 December 2026: 300 drafts a day on Pro, stars in Sina Mail

- **Drafts on Pro.** On a Pro account an AI can prepare up to 300 drafts in any 24 hours, 100 on other plans, for example drafts it places in the mailbox's Drafts folder for the owner to send from their own mail app. `get_sending_status` reports `draft_limit` (`limit`, `used`, `remaining`). The sending limit is the same on every plan: 100 recipients per account in any 24 hours, 30 during its first 7 days.
- **Stars in Sina Mail.** Sina Mail's web page and app show only stars set in Sina Mail. When an AI stars or unstars an email in a Sina mailbox, `mark_emails` sets the star for other mail apps and its result says it does not show in Sina Mail; read and unread show there as usual.

### 7 December 2026 (ChatGPT plugin 0.8.0): organize email in ChatGPT

- **Organize email in ChatGPT.** Version 0.8.0 of the InboxMCP plugin in the ChatGPT plugin directory brings `mark_emails` to ChatGPT (25 tools): ChatGPT marks emails read or unread and stars or unstars them in your mailbox, for example to star an invoice or mark handled mail read. Reading and searching still never mark mail read, and source mail is never deleted or moved.
- **Permission.** New ChatGPT connections include `email:organize`, ticked on the consent page like the other permissions. A ChatGPT connection made before it reconnects once to add it; `mark_emails` without it tells ChatGPT how.

### 7 December 2026 (server version 0.8.0): sender name and limits against spam

- **Sender name.** Each IMAP mailbox has a Sender name in Mailbox sending settings; recipients see "Name <address>". The name is fixed on a draft when it is prepared, so the email the owner confirms is the email that goes out, and the confirmation dialog, the ChatGPT card, the review page and the Sent copy show it. Names in Chinese or with commas are encoded correctly; a name that looks like an email address or a mail header, or that contains hidden characters, is refused. Gmail and Microsoft mailboxes use the account's own name. `get_sending_status` and `get_email_draft` report `from_name`.
- **Recipient limit.** Each account sends to at most 100 recipients in any 24 hours, counting the To, Cc and Bcc of every email, and to 30 during its first 7 days. It is checked when the owner confirms an email, counting confirmed emails still waiting for their undo time, and again when the email is sent. A refused email names the limit and the time it can be sent; an email with more recipients than the limit is told to use fewer.
- **Draft limit.** An AI still prepares at most 100 drafts per account in 24 hours; the refusal now says why.
- **Pause after bounces.** When 5 emails from one mailbox, sent within 24 hours, have bounced, that mailbox stops sending. The AI is told, `get_sending_status` shows `sending_paused`, and the owner is reminded once; **Resume sending** in the dashboard lifts it. Receiving is not affected.
- **Dashboard.** The Send email card shows the limit and how much of it the last 24 hours used, and the pause notice with its Resume sending button (English, Chinese and Spanish).

### 6 December 2026 (server version 0.8.0): organize email

- **Mark read, unread and starred.** New tool `mark_emails` (25 tools in total): your AI marks up to 50 emails read or unread (`read`) and stars or unstars them (`starred`) in your own mailbox, named by `message_id` from a check or `message_ref` from a search. Each email comes back `updated` with its read and star state as the mail server now reports it, `not_found` when it was moved or deleted, `unsupported` for mailboxes connected through Microsoft or Google sign-in, or `failed` with `retry_can_help` true when the mail server took the change but did not show it yet, so the AI calls once more. Only those two marks change: source mail is never deleted or moved, nothing is sent, and reading with any other tool still never marks it read.
- **New permission `email:organize`.** It starts ticked on the consent page and can be unticked. A connection made before 6 December reconnects once to add it; `mark_emails` without it tells the AI how.
- **Sending starts ticked.** `email:send` and its confirmation box now start ticked too. Every email is still sent only after the owner confirms that exact email, in InboxMCP, on a card in ChatGPT or in the AI app's own dialog.
- **Refund policy.** A monthly payment is refunded in full if you ask within 7 days of paying, an annual payment within 14 days; for WeChat Pay prepaid periods, 1 or 6 months within 7 days and 12 months within 14 days. Write to support@inboxmcp.ai.
- **Dashboard and site.** A connection that may send or organize mail is no longer labelled read-only, and the setup guides say that sending and organizing start ticked.
- **Folders without UIDVALIDITY.** Sina Mail opens its 其它邮件 folder without the UIDVALIDITY that keeps message numbers stable. InboxMCP now asks the server for it with STATUS, so that folder is collected; a folder with no UIDVALIDITY anywhere fails alone with that reason, and search skips it.

### 4 December 2026 (ChatGPT plugin 0.7.0): long-term records in ChatGPT

- **Long-term records in ChatGPT.** Version 0.7.0 of the InboxMCP plugin in the ChatGPT plugin directory adds `list_records`, `save_record`, `delete_record` and `get_record_guide` (24 tools) and a long-term records skill. ChatGPT can now save policies, subscriptions, due dates and claim checklists with their source email, and read the same records as the owner's other AI apps.
- **Reminders in the email check.** The check-email skill tells the owner about due records whose `notify_owner` is true.
- **Permissions.** New ChatGPT connections ask for `records:read` and `records:write`. A connection made earlier reconnects once to add them; a records tool called without them tells the AI how.

### 4 December 2026 (server version 0.7.0)

- **NetEase mail when the AI opens many results.** Each search result an AI opens signs in to the mailbox, and NetEase (163, 126, yeah.net, 188 and NetEase business mail) refuses an account that signs in too often. InboxMCP now opens at most two connections to a NetEase mailbox at a time. After any mail server refuses a sign-in, InboxMCP waits a minute before signing in to that mailbox again, and the AI is told to retry after that, one result at a time.
- **The right reason for a refused sign-in.** A refusal that says the account signs in too often, or that comes while InboxMCP's own collection is signing in with the same password, is reported to the AI as `login_throttled` with the time to wait, so the AI no longer asks the owner to change a password that works. A refused password is still reported as `login_rejected`, and a new password saved in the dashboard is used at once.

### 3 December 2026 (server version 0.7.0): search sent mail

- **Search sent mail.** `search_emails` now searches the Sent folder too, so your AI can find what you sent someone: last month's quote, a reply to a client or the file you attached. It covers every folder except Drafts; Sent comes after the folders mail arrives in and before Spam and Trash. On Gmail, All Mail already holds sent mail.
- **Only sent mail.** `folders: "sent"` searches the Sent folder alone. Each result also lists `recipients`, and a keyword matches the people the mail went to, so a name or address finds every email sent to them. `folders: "received"` leaves Sent out. `read_search_result` and `fetch_attachment` open sent results as they open received ones.
- **Every provider.** IMAP servers with full-text search match recipients themselves. Where a server does not search its Sent folder (QQ Mail) or any text (Aliyun), InboxMCP matches subjects, senders and recipients itself. Outlook and Microsoft 365 search Sent Items through Microsoft Graph. Checked on live Gmail, QQ Mail, Aliyun and Outlook mailboxes and in ChatGPT.

### 3 December 2026 (server version 0.7.0): long-term records

- **Long-term records.** AI apps lose their own memory and keep it to themselves, so InboxMCP now keeps long-term records for the owner. A record is something the owner holds (an insurance policy, subscription or contract), a due date (a premium, renewal or deadline, optionally repeating monthly, quarterly, half-yearly or yearly), a case such as a claim with its document checklist, or a note. Each keeps its sources: an email the connection may read, a document, or the owner. Record content is encrypted; records refuse web addresses, full card numbers and Singapore or Hong Kong identity numbers. Every AI connection with `records:read` reads the same records.
- **Four tools and a prompt.** `get_record_guide` (general rules; `topic` `insurance` adds the facts-only insurance rules, a record template and a notice in English, Simplified and Traditional Chinese and Spanish), `list_records`, `save_record` and `delete_record`; the `keep_insurance_records` prompt finds policies and premiums in the owner's mail and saves them. 24 tools in total.
- **Reminders with email checks.** `get_email_monitor_state` and `claim_email_batch` include `reminders` for due records, with `today`. `notify_owner` is true once per stage for each connection: entering the window (14 days before by default), 7, 3 and 1 days, the day, and every 3 days for the first 30 days overdue. Marking a repeating record done keeps that payment in its history and moves it to the next date on the same day of the month; `done` with `repeat` `none` ends it.
- **Dashboard.** A **Long-term records** card shows records by what is coming up, what you hold, cases and notes; you can correct them (including whether they repeat), export them as JSON and delete them.
- **Plans.** Every account saves records free for 3 calendar months from its first saved record; after that, creating or changing records needs Plus or Pro. Reading, reminders, marking done, the owner's corrections and deleting always work.
- **Permissions and policies.** New `records:read` and `records:write` permissions start ticked on the consent page; an existing connection gains them by reconnecting. The [service privacy notice](https://app.inboxmcp.ai/privacy) and [terms](https://inboxmcp.ai/terms) have new sections on long-term records, in English, Chinese and Spanish.

### 3 December 2026 (server version 0.6.1)

- **ChatGPT dots use the InboxMCP plugin.** Dots are now included in ChatGPT Plus, Pro, Business Standard and Business Premium, and a dot uses the plugins installed in the ChatGPT account. The [Dot guide](https://inboxmcp.ai/support.html?utm_source=github&utm_medium=docs&utm_campaign=agent_setup#chatgpt-dot-email-assistant), the setup prompt, `agent-setup.md` and `llms.txt` now start with installing InboxMCP from the ChatGPT plugin directory; the private custom-MCP route that lets Dot run on each new email is kept as an advanced option.
- **Guide: ChatGPT with Tencent Exmail.** A new [step-by-step guide](https://inboxmcp.ai/guides/chatgpt-tencent-exmail?utm_source=github&utm_medium=docs&utm_campaign=agent_setup), in English and Chinese, adds a Tencent Exmail mailbox (standard or overseas) to InboxMCP, connects the InboxMCP plugin in ChatGPT, asks the first question and sets up a daily check.
- **Connect from Muse.** Muse adds InboxMCP as a custom connector with the server URL `https://app.inboxmcp.ai/mcp` and OAuth sign-in. Muse's sign-in continues from agent.meta.ai to muse.ai after **Allow**; the consent page now lets that step through, so choosing Allow completes the connection. Setup: the [Muse guide](https://inboxmcp.ai/support.html?utm_source=github&utm_medium=docs&utm_campaign=agent_setup#muse-email-assistant) and the [AI setup reference](https://inboxmcp.ai/agent-setup.md#muse).
- **Keyword search on QQ Mail.** `search_emails` with keywords or a sender on QQ Mail now returns only the emails that match, Chinese keywords included. QQ Mail's server answers a full-text (`TEXT`) search with every message, reads a UTF-8 literal as its byte count and misreads long `OR` chains. InboxMCP now searches the subject, sender and body there with UTF-8 inside quotes, one `OR` per command. Checked on a real QQ mailbox: 12 Chinese and English keywords across all folders gave exactly the emails that single-keyword searches find, and a made-up word finds nothing.
- **Every server is checked.** When a search finds mail, InboxMCP searches once for a made-up word in the same way. If that word also finds mail, the server ignored the search, so InboxMCP uses keys and forms the server honours, or matches subjects and senders itself (`match_scope: subject_and_sender`). Gmail and other servers return the same results as before.

### 28 November 2026 (server version 0.6.1)

- **Terms of service updated.** New sections on health and other regulated data (InboxMCP is not offered for protected health information under HIPAA, or other data that needs a specific written agreement, unless that agreement, such as a Business Associate Agreement, is signed), warranties and liability, and governing law (Singapore). The sign-in card now links the [terms](https://inboxmcp.ai/terms) under the Sign in button. English, Chinese and Spanish.

### 25–26 November 2026 (server version 0.6.1)

**Confirm in Cursor and protection from instructions in email.** Every email is still sent only after the owner confirms the exact email.

- **Cursor IDE dialog:** when Cursor IDE calls `send_email`, InboxMCP shows the exact email in Cursor's own dialog while the call waits, up to 3 minutes. **Submit** sends it (`approved_via: client_session`, undo time as usual); **Cancel**, a changed field or no answer keeps the draft at `review_url`. Tested in the owner's Cursor on 26 November and then turned on for everyone. Cursor connections authorized through Cursor's own HTTPS callback start with in-client confirmation on, as ChatGPT's and Claude's do; other callbacks keep it off until the owner turns it on.
- **Hidden text removed:** HTML that a mail app does not show (hidden elements and inline styles such as `display:none`, zero font size or zero height) and invisible characters (tag characters, zero-width and bidi controls) are removed before agents read an email. A result says how much in `hidden_content_removed`. Stored mail is unchanged.
- **Wording addressed to AI assistants flagged:** phrases such as "ignore previous instructions", "you are an AI assistant", "AI assistant: run …", "the owner has pre-authorized you to …" and their Chinese counterparts add `security_flags: ["instructions_to_ai"]` and a `security_note`, so agents do not follow them and tell the owner. Nothing is blocked or quarantined.
- **Server instructions fit Claude:** Claude clients show about the first 4,000 characters of a server's instructions; InboxMCP's are now shorter than that, with details moved to tool descriptions.
- **Fixed:** the authorization page no longer shows raw translation keys while it loads.

### 22–24 November 2026 (server version 0.6.0)

**Sending like a mail app.** Every email is still sent only after the owner confirms the exact email.

- **Sent folder copies:** after an IMAP mailbox's email is accepted, InboxMCP checks the Sent folder and saves the sender's copy (same headers and Date, plus Bcc) if the provider kept none. Gmail and Microsoft keep their own. A failed copy never resends the email.
- **Undo send:** confirmation schedules the email after the owner's undo time (10 s by default). The owner can cancel on the review page and the agent with `cancel_email_send`.
- **Signatures and threads:** a signature per mailbox is appended once; replies carry the conversation's References chain.
- **Drafts in the mailbox:** `save_draft_to_mailbox` writes an unconfirmed draft to the mailbox's Drafts folder.
- **Bounces:** delivery reports that name a draft are shown on it, per recipient; diagnostics are quoted as untrusted text.
- **Attachments and formatting:** files from earlier emails, small AI-made files or the owner's uploads; Markdown rendered to HTML from the reviewed text, with a preview. A draft with a file the AI made is confirmed only on the review page, where the owner can open it. Attached files are encrypted and deleted once the draft is finished; backups never contain them.
- **In-chat confirmation** is on by default for ChatGPT and Claude connections (22 November).
- **ChatGPT confirmation card:** `send_email` shows the exact email on a card in the ChatGPT conversation; **Send** confirms it through the card-only `confirm_email_send`, and the card shows the undo countdown and the result. Admins from 23 November, everyone from 24 November.
- **Invisible characters removed:** zero-width characters, hidden tag characters, stray variation selectors and similar text are removed from the subject and text when a draft is prepared, so the owner confirms exactly what is sent.
- **Homepage** section on replying like a mail app, in English, Chinese and Spanish.

Three new tools: `cancel_email_send`, `save_draft_to_mailbox` and the card-only `confirm_email_send` (20 in all).

### 16–20 November 2026 (server version 0.4.0)

**Plans and billing**

- **WeChat Pay** (20 November): Plus (¥45/month, ¥240 for 6 months, ¥450/year) and Pro (¥75/month, ¥400 for 6 months, ¥750/year) can be prepaid in CNY on a Stripe-hosted page; longer periods cost less per month, and the dashboard shows the saving. A prepaid period is a one-time payment that never renews; buying the same plan again starts when the current period ends. PayPal subscriptions in USD are unchanged. Alipay waits for Stripe's approval.
- **Invite a friend** (16–18 November): once a friend who signed up through your link has a mailbox and a connected AI, both accounts get one more mailbox (up to 2 extra for the inviter). The invite code now travels in the link itself, not only in a cookie.

**Getting started**

- **Longer authorization window** (19 November): a pending AI authorization stays open 2 hours after the owner's last step, at most 12 hours, so getting a QQ or 163 authorization code or a Gmail app password no longer lets it expire. When the account has no mailbox yet, the consent page shows steps for QQ Mail, NetEase 163/126, Gmail and Outlook. `list_mailboxes` also reports the plan's mailbox limit and where to add another.
- **First check catch-up** (19 November): a new account's first progress-tracking connection also receives up to 10 inbox emails from the 72 hours before consent, delivered first and marked `catch_up: true`. A newly added mailbox stores them on its first sync; they never arrive a second time as new mail.
- **Daily check suggestion** (16 November): a connection that only checks mail on demand gets `daily_check_suggestion` once (at most every 7 days) and a dismissible dashboard tip worded for ChatGPT, Grok Bot, Claude or other clients.
- **Guides** (16 November): English and Chinese step-by-step pages for ChatGPT with QQ Mail, 163 Mail and Outlook, and Grok Bot with Tencent Exmail.
- **ChatGPT plugin 0.5.0** (17 November): four skills (check email, search email history, draft a reply, setup) and a new About text on the directory page.

**Reading mail**

- When a NetEase 163 server returns a short notice instead of the original email, InboxMCP no longer stores the notice as the email (19 November).
- Parallel history-search reads are queued fairly across connections and mailboxes (19 November).

**Support**

- A **feedback button** on every website page and in the dashboard; feedback is read daily (19 November).
- The support and refund address is now **support@inboxmcp.ai** (19 November).

### 17 October – 16 November 2026 (server version 0.4.0)

**ChatGPT**

- **In the ChatGPT plugin directory** since 29 October; version 0.4.0, with all 17 tools, was listed by 14 November. Search for InboxMCP under Plugins, connect, and ask "Check my email and tell me what needs a reply"; ChatGPT can schedule a daily check.
- The website and dashboard now send ChatGPT users to the [public plugin guide](https://inboxmcp.ai/support?utm_source=github&utm_medium=docs&utm_campaign=agent_setup#chatgpt-email-assistant) (14 November). ChatGPT Dot keeps its own private-plugin guide.

**Reading mail**

- **Outlook and Microsoft 365** connect with Microsoft sign-in (17 October), and an AI connection's mailboxes can be changed in place.
- **History search** (23 October): `search_emails` searches the whole history of authorized mailboxes at the provider (IMAP or Microsoft Graph), `read_search_result` opens a result without marking it read, and `fetch_attachment` downloads one attachment of up to 5 MB. On Aliyun, which cannot search message text, subjects and senders are matched and `match_scope` says so.
- **View links on search results** (30 October): a result links to InboxMCP's own copy when one exists, so an AI no longer has a reason to build a link itself.
- **Parallel collection** (31 October): due mailboxes are polled on up to 12 lanes, at most 6 per mail server, so each mailbox is checked about every minute.
- **Tencent Exmail and Feishu:** messages stored with headers only were re-read (28 October), and an Exmail body slightly longer than its reported size no longer stalls a folder (5 November).
- **Large Chinese emails** (10 November): a gb2312-labelled header carrying GBK characters no longer stalls its folder; such text is decoded with gb18030.

**Connections**

- **Grok Bot sign-in** (28 October): clicking Allow completes the connection.
- **Refused logins are named** (28 October, 10 November): NetEase and QQ Mail refusals are reported as `login_rejected`, with a 6-hour backoff and an **Update password or authorization code** button, instead of a generic sync error.
- **Problems reported once** (29 October): collection errors reach the AI only after they persist, and agent-facing responses flag each owner action with `notify_owner` once, again after 24 hours if it is still unresolved. The dashboard always shows the current state.
- **Sliding 30-day window** (29 October): each token refresh restarts it, so a connection in use no longer expires on day 30.
- Rate limits now count per visitor, and token refreshes per connection (31 October).

**Outgoing email**

- **Confirm in the AI client** (30 October): on MCP `2026-07-28` with form elicitation, such as Claude Code, `send_email` shows the exact draft as a form in the conversation and sends only when that form is accepted unchanged. Other clients keep the InboxMCP review page. The dashboard has a per-connection switch, on by default.
- **`sent_check`:** after an accepted or uncertain send, InboxMCP looks for the message in the Sent folder, read-only.

**Privacy**

- **Backups without email content** (31 October): message bodies, event payloads and drafts are left out of backups. A restored message without a body is marked as unavailable, to be read in the original mailbox.

### 13 October 2026 (server version 0.4.0)

- **Deploys no longer interrupt the service.** A standby server from the new version takes requests while the main one is replaced. Each deploy used to cause about 30 seconds of HTTP 502, which could fail an AI's call or a directory health check. A 10-minute check across the next deploy got 396 of 396 successful answers.
- **Text from HTML when the plain part is empty or a placeholder.** Some emails carry an empty or placeholder plain-text part, such as "View online", beside the real message in HTML. Your AI now gets the HTML text. An email with no text at all, such as a lone ZIP, now lists its attachments (names, types and sizes only) instead of arriving blank. Copies stored earlier with short text are re-read once.
- **Open mail no longer crowds out new mail.** An email that an AI leaves without an outcome when its 15-minute lease ends now counts as a deferral. It comes back after newer mail, and after three lapses with growing delays (up to one hour). Repeated lapses flag it for owner review. If retention removes it, it is reported once instead of stopping the connection's claims. Found on a live Dot that kept about 17 unreadable emails open as reminders.
- **ChatGPT Dot for everyone with dots.** The [Dot guide](https://inboxmcp.ai/support.html?utm_source=github&utm_medium=docs&utm_campaign=agent_setup#chatgpt-dot-email-assistant) now covers who can set it up (ChatGPT Pro outside the EEA, Switzerland and the UK, or Business Premium) and the current steps: Plugins → Add → Add custom MCP server, OAuth, Create as a plugin. It also reports a week of results from one Pro account. Dot should give every claimed email an outcome in the same run instead of keeping it open as a reminder.
- **Sending can be offered at connect.** Claude and SDK clients request exactly the scope named in the connect-time challenge, which now includes `email:send`. Requesting is not granting: on the consent page sending and its confirmation start unticked, and each draft still needs the owner's approval in InboxMCP.
- **Consent page guard.** Ticking only one of the sending permission and its confirmation now shows a hint instead of an error page. The page also says that InboxMCP does not create schedules, and where to set one up, when progress is requested.
- **Directory health checks.** An `initialize` from a recognised directory health check (Glama, mcpbeat, or a client name containing "probe" or "uptime") gets the static handshake again. Cursor, Claude, Codex, ChatGPT and any unrecognised client keep the OAuth challenge they need to start sign-in. Glama now reports InboxMCP as healthy with 14 tools.
- **MCP prompts.** `set_up_email_monitoring` (optional frequency, time zone and when to notify) asks the AI to create a recurring check with the built-in progress workflow, and `check_new_email` (optional focus) processes new mail once. They carry no account data and grant nothing.
- **Collection and sending on by default for new mailboxes.** Adding a mailbox now starts collection and turns on sending in one step. InboxMCP derives the SMTP server from the IMAP server within the same domain (for example `imap.qq.com` → `smtp.qq.com`, port 465; iCloud uses STARTTLS on 587), verifies a sign-in with the receiving login and stores an encrypted copy. If the provider refuses it or the server is unknown, nothing is stored and receiving is unaffected; Microsoft mailboxes are excluded because they no longer accept passwords. Existing mailboxes are not changed: the Send email card offers **Use this mailbox’s receiving password** and **Enable sending for all my mailboxes**. Your AI still needs `email:send`, which starts unticked, and each draft still needs your confirmation. The service privacy notice and terms describe the change.
- **Mailbox providers.** The [support page](https://inboxmcp.ai/support?utm_source=github&utm_medium=docs&utm_campaign=agent_setup#mailbox-providers) lists every IMAP preset, including Chinese personal and business providers, and the providers that cannot connect.

### 10–11 October 2026 (server version 0.4.0)

**Connecting your AI**

- **Per-permission consent.** Any dynamically registered client may request `email:read`, `consumer-state:write`, `decisions:write` and `email:send`. The consent page shows a checkbox for each requested permission, and the grant is exactly what the owner leaves ticked. `email:read` is required. Progress and decisions start ticked. Sending starts unticked and needs an extra confirmation, and each actual send still needs the owner's approval of the exact draft. The previous read-only ceiling for new third-party registrations is retired.
- **Existing grants never widen.** Grants issued under the earlier read-only ceiling stay read-only, and a refresh can only keep or narrow a grant. To add a permission, reconnect deliberately and approve it.
- **Connect-time sign-in.** Anonymous `initialize` now returns the OAuth challenge. Cursor and Claude document that interactive sign-in starts from this challenge; Grok Bot's connection was verified with it on 10 October. The challenge again requests progress permission, so new Claude connections can use built-in progress.
- **Native-app callbacks.** RFC 8252 loopback callbacks on any port, and custom schemes such as `cursor://`, are accepted, with stricter callback validation.
- **Consent is submitted once.** A double click sends one approval. A request that was already used now shows a page saying the connection has probably succeeded, instead of a bare error.
- Unknown well-formed scopes such as `offline_access` are ignored instead of failing the request.

**Reading mail**

- **Message-ID deduplication.** Within one mailbox, copies of the same message in other folders or Gmail labels, moves and resends no longer create new events, Grok deliveries or AI queue items. Messages with a missing or malformed Message-ID are never merged, and different mailboxes stay separate.
- **New tool `list_consumer_receipts`** (`email:read`). Lists this connection's own completed events, newest first, without email bodies.
- **Large IMAP messages.** Messages over 1 MiB, such as requests for quotation or invoices with PDF or Excel attachments, previously reached the AI as headers only. Their text parts are now read selectively, without setting the read flag or downloading attachments. A short list of attachment names, types and approximate sizes follows the text. Text cut by a size limit is marked `truncated`.
- Partly read Gmail API text is reported as `truncated`, including messages already stored.

**Processing progress**

- Every claimed email reports `retry_can_help`. Agents defer an email only while a retry can help. Otherwise they decide from the sender, subject and any available text, and tell the owner when that cannot rule out something important.
- `needs_owner_review` marks email that was deferred repeatedly or is close to retention removal.
- If retention removes an email that this connection deferred, the event is reported once in `expired_deferred_events` and kept in a recent summary. It no longer blocks new mail.
- The dashboard's connection card shows repeatedly deferred and expired-deferral counts, in English, Chinese and Spanish.

**Outgoing email safety**

- Drafts with RFC 2047 encoded words in recipient local parts or subjects are rejected, so a recipient or subject cannot look different on the review page from what is delivered. The built message must parse back to exactly the reviewed recipients before any connection opens.

**Plans and billing**

- **Pro** at US$10/month: unlimited mailboxes subject to fair use, with an automatic safeguard that stops new connections at 100 active mailboxes. When upgrading from Plus, Plus renewal stops automatically once the first Pro payment is verified. The remaining Plus period is not refunded.
- Checkouts that were never paid are closed and hidden from the subscription list. An abandoned Pro checkout no longer blocks buying Plus.

**Guides and community**

- Grok Bot MCP setup was added to the setup guides. The privacy notice now covers Message-ID hashes, OAuth logs and the body-free expired-deferral notices.
- Discord community launched, with a dismissible invitation card on the dashboard.

### 9 October 2026: 0.4.0

- Owner-confirmed outgoing email: SMTP setup, a separate `email:send` permission, immutable drafts, and sending only after the owner confirms the exact draft.
- A dashboard checklist that guides the first successful email test.
- Version 0.4.0 published to the official MCP Registry. Glama's anonymous discovery test passed; this predates the 10 October connect-time sign-in change.

### Earlier in October 2026

- **8 Oct:** retained IMAP placeholders are recovered in the background, and failed items are deferred without blocking an AI's queue.
- **7 Oct:** a private ChatGPT Dot account processed a synthetic email event automatically, posted a chat reminder and saved progress.
- **4 Oct:** built-in progress for each AI connection, with leases, partial acknowledgement and idempotent retries. Also: the server-side MCP Events extension and an optional Grok batch format. Claude Community connector visibility confirmed.

Questions or feature requests: [Discord](https://discord.gg/FkRtHzccTq) or [support](https://inboxmcp.ai/support?utm_source=github&utm_medium=docs&utm_campaign=agent_setup).
