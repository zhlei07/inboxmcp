<p align="center"><img src="assets/logo.svg" width="72" alt="inboxmcp logo"></p>

<h1 align="center">inboxmcp</h1>

<p align="center"><b>Your email. Your agent. Your priorities.</b><br>
Connect your existing mailboxes to your own AI assistant, with built-in processing progress and optional owner-confirmed replies.</p>

<p align="center">
<a href="https://inboxmcp.ai/?utm_source=github&amp;utm_medium=docs&amp;utm_campaign=agent_setup">Website</a> ·
<a href="https://app.inboxmcp.ai/app">Dashboard</a> ·
<a href="QUICKSTART.md">Quick start</a> ·
<a href="https://inboxmcp.ai/support.html?utm_source=github&amp;utm_medium=docs&amp;utm_campaign=agent_setup">Setup guides</a> ·
<a href="https://claude.ai/directory/inboxmcp">Claude directory</a> ·
<a href="https://discord.gg/FkRtHzccTq">Discord community</a>
</p>

**Hosted service 0.8.0 · documentation updated 7 December 2026 · limited public beta.** See [what's new and feature status](CHANGELOG.md).
This public repository contains documentation and registry metadata, not the hosted server's source code. A service release or registry entry does not mean a platform has approved its directory listing or tested every new capability.

## What's new

14 December 2026: **the confirmation card in Claude Duet**, **connect ChatGPT or Grok Bot first, add a mailbox later** and **clearer QQ and 163 codes**. Full notes, earlier updates and the status of work in progress are in the [changelog](CHANGELOG.md).

- **The confirmation card in Claude Duet:** when your AI in Claude Duet calls `send_email`, the exact email shows on a card in the conversation: From, To, subject, text and files. **Send** on the card confirms it, and the card shows the undo countdown and the result. It is the card ChatGPT shows.
- **Connect first, add a mailbox later:** with no mailbox in InboxMCP yet, choose **Connect now, add a mailbox later** on the sign-in page that ChatGPT or Grok Bot opens. The connection completes right away, and `list_mailboxes` and `get_email_monitor_state` give your AI the add-mailbox link (owner action `add_mailbox`). Add your mailbox, tick it for that AI once (InboxMCP asks right after you add it), and your AI reads it from its next request.
- **Clearer QQ, 163, Exmail and Gmail codes:** when a provider refuses the code, InboxMCP says where that provider issues the right one: QQ Settings → Account & security → Security settings → 生成授权码; NetEase 163/126 Settings → POP3/SMTP/IMAP → 新增授权密码 (on a phone, NetEase Mail Master); the Tencent Exmail client-specific password; the Gmail app password. The sign-in page's QQ and 163 steps follow the same paths.

Earlier, 13 December: **files your AI makes, up to 10 MB**, **check each file in the chat** and **other From addresses** (server 0.9.0); 12 December: **passwords with accents and symbols**; 8 December: **300 drafts a day on Pro** and **stars in Sina Mail**; 7 December: **sender name**, **limits against spam** and **ChatGPT plugin 0.8.0** (organize email in ChatGPT).

Earlier, 6 December: **organize email** (server 0.8.0): with the new `email:organize` permission, `mark_emails` marks emails read or unread and stars or unstars them; sending and organizing start ticked on the consent page; refunds within 7 days (monthly) or 14 days (annual).

Earlier, 4 December: **long-term records in ChatGPT** (plugin 0.7.0); ChatGPT plugin 0.7.1 with sent mail search was published on 6 December.

Earlier, 3 December: **search sent mail** (server 0.7.0): `search_emails` searches the Sent folder too, and `folders: "sent"` finds what you sent someone, with each result's recipients.

Earlier, 3 December: **long-term records** (server 0.7.0), the owner's memory across AI apps: policies, subscriptions, due dates and claim checklists saved with their source, read by every connected AI app, with reminders before each due date. Four tools: `list_records`, `save_record`, `delete_record` and `get_record_guide`.

Earlier, 3 December: ChatGPT dots use the InboxMCP plugin from the ChatGPT directory, a guide for ChatGPT with Tencent Exmail, connect InboxMCP to Muse, and keyword search on QQ Mail finds only the emails that match.

Earlier, 25–26 November: confirm emails inside Cursor, protection from instructions hidden in email, and Claude reading every server rule.

Earlier, 22–24 November: Sent folder copies, undo send, signatures and threads, attachments, formatting, the Drafts folder, bounce notices and the ChatGPT confirmation card (on for everyone since 24 November).

Earlier, 16–20 November: WeChat Pay prepaid plans, catch-up mail for a new account's first check, longer authorization windows while adding a mailbox, ChatGPT plugin 0.5.0, daily-check suggestions, invite a friend, setup guides and the feedback button. See the [changelog](CHANGELOG.md).

**In progress:** Alipay (waiting for Stripe's approval), the Cursor Marketplace application (resubmitted 14 November), native Gmail sign-in (built, not enabled yet) and Muse's directory review. See the [status table](CHANGELOG.md#in-progress-or-waiting-on-a-platform).

## What it does

InboxMCP collects new mail from the mailboxes you connect and makes authorized messages available to your AI together with your saved preferences. For example: "skip routine promotions and verification codes; flag customer requests that need a reply."

**Your AI decides** what matters and whether to notify you. InboxMCP handles collection, authorization and independent processing progress; it does not run an email classifier or a user-notification engine.

- **Independent collection.** Collection works without a Grok account, webhook or external state service. Grok delivery is a separate optional setting.
- **Reading never changes your mail.** Reading does not send, delete, move or mark source messages read. With the separate `email:organize` permission your AI can mark emails read or unread and star them; nothing is ever deleted or moved. Optional outgoing mail has separate controls described below.
- **Existing mailboxes.** Use a supported provider preset or a publicly reachable IMAP server with certificate-verified TLS on port 993. An app password or provider-specific client password may be required. Outlook.com, Hotmail, Live and Microsoft 365 connect with Microsoft sign-in instead (**Connect Outlook / Microsoft 365** in the dashboard); a work account may need its administrator's approval.
- **Mailbox-scoped authorization.** Choose the mailboxes each AI connection may access through OAuth with PKCE. New mailboxes are not added to old grants automatically. A connection stays authorized while it is used at least once every 30 days; an idle one must reconnect.
- **Built-in progress for each connection.** With `consumer-state:write` granted at consent, each AI connection has its own checkpoint and batch acknowledgements in InboxMCP. No Notion page or external state file is needed. Completed events are tracked; unfinished events remain pending. A failure between analysis and acknowledgement can still cause repeated processing.
- **Useful context.** Batch results include saved preferences and an InboxMCP view link for each mail record. Incomplete or unavailable messages are identified rather than presented as complete.
- **Optional replies.** The AI prepares a draft, in plain or formatted text and with optional attachments; you review the exact email and confirm it, in InboxMCP, on a card in ChatGPT, or in your AI app's own confirmation dialog, such as Claude's or Cursor's. Sent mail lands in your Sent folder, and each confirmation is followed by a short undo window. Files your AI makes, up to 10 MB, go up through a one-time upload link (`create_attachment_upload`). When you confirm in the conversation, each file shows its name, size and a link to open it, and the confirmation is shown in the email's language.
- **Protection from instructions in email.** Text an email hides from people (hidden HTML and invisible characters) is removed before your AI reads it. Wording aimed at AI assistants is flagged in `security_flags`, so your AI does not follow it and tells you. Nothing is blocked or hidden from you.
- **Protected stored data.** Mailbox credentials, webhook keys, bodies, drafts and saved preferences are encrypted at rest. This is not end-to-end encryption; the service decrypts data to perform authorized work. Mail retention defaults to 30 days.

## Get your first successful check

| Setting | Value |
| --- | --- |
| Remote MCP endpoint | `https://app.inboxmcp.ai/mcp` |
| Transport | Streamable HTTP |
| Authorization | OAuth with PKCE, discovered from the endpoint |
| Read permission | `email:read` |
| Continuous processing progress | `consumer-state:write`, in addition to reading |
| Optional outgoing drafts and sending | Separately approved `email:send`, in addition to reading |
| Mark emails read or unread, star them | `email:organize`, in addition to reading |
| Long-term records | `records:read` to read them and get reminders, `records:write` to save, change and delete |

1. [Create or sign in to your account](https://app.inboxmcp.ai/app), add one mailbox through the current IMAP setup and verify its connection. Native provider authorization is an option only where the dashboard enables it.
2. Automatic collection starts by default when you save the mailbox; untick it before saving if you want to start later. A connected mailbox and an enabled collection switch are different settings; check that synchronization succeeds.
3. In your compatible AI client, connect the MCP endpoint, sign in and authorize only the intended mailboxes. For ongoing processing, authorize reading and built-in progress. **If the processing-progress selector appears**, choose independent progress for a new task/different AI, or resume the existing progress for the same AI task. Do not select Claude's progress when adding Dot as a separate monitor. The first progress-enabled connection creates progress automatically; a read-only connection has no progress selector. If no selector appears, continue normal authorization rather than treating its absence as an error.
4. Use the dashboard's **Let your AI finish setup** request or the [AI-readable setup guide](https://inboxmcp.ai/agent-setup.md). Have the AI check the connection and configure its supported event subscription or scheduled task. Installation alone does not create an automatic check.
5. After setup, send yourself a harmless test email with a clear action. Have the AI process it, check its original-email link and verify that a second check does not repeat the completed event. Verify any desired device notification separately.

Collection starts from a saved new-mail baseline; earlier email is not automatically imported. If a test was sent before the connection's baseline was established, send a new one after setup.

**You choose each permission at consent.** Any dynamically registered client may request `email:read`, `consumer-state:write`, `decisions:write`, `email:send`, `email:organize`, `records:read` and `records:write`. The consent page shows a checkbox for each requested permission, and the grant is exactly what you leave ticked. `email:read` is required. Every other permission starts ticked and can be unticked; sending also has its own confirmation box, ticked too, and every email still waits for your confirmation. The token response states the actual scope. Existing grants and refresh tokens never widen, including grants issued under the earlier read-only policy: to add a permission, reconnect deliberately and approve it.

Follow the [step-by-step quick start](QUICKSTART.md), or choose your platform:

| AI / client | Guide and expected behavior |
| --- | --- |
| [Claude](https://inboxmcp.ai/support.html?utm_source=github&utm_medium=docs&utm_campaign=agent_setup#claude-email-assistant) | Connect the published connector, then verify a supported Scheduled task. Incoming mail does not directly wake Claude. |
| [ChatGPT](https://inboxmcp.ai/support.html?utm_source=github&utm_medium=docs&utm_campaign=agent_setup#chatgpt-email-assistant) | Search for InboxMCP in the ChatGPT plugin directory (Plugins), connect and sign in, then ask "Check my email and tell me what needs a reply." For a daily check, ask ChatGPT to schedule it. |
| [ChatGPT Dot](https://inboxmcp.ai/support.html?utm_source=github&utm_medium=docs&utm_campaign=agent_setup#chatgpt-dot-email-assistant) | Dots are included in ChatGPT Plus, Pro, Business Standard and Business Premium and use the plugins installed in your ChatGPT account. Install InboxMCP from the ChatGPT plugin directory (Plugins), connect and sign in, then ask your dot: "Every morning, use InboxMCP to check my email and tell me what needs a reply." Advanced: a private plugin on ChatGPT web (Plugins → Add → Add custom MCP server) lets Dot run on each new email. |
| [Grok Bot](https://inboxmcp.ai/support.html?utm_source=github&utm_medium=docs&utm_campaign=agent_setup#grok-email-assistant) | Add InboxMCP as a custom MCP server from a Bot chat and sign in with OAuth (verified 10 October). Optional webhook delivery to a Routine is a separate setting. |
| [Muse](https://inboxmcp.ai/support.html?utm_source=github&utm_medium=docs&utm_campaign=agent_setup#muse-email-assistant) | Ask Muse to create a custom connector with `https://app.inboxmcp.ai/mcp`, sign in to InboxMCP, tick your mailboxes and choose **Allow**; then ask Muse "Check my email and tell me what needs a reply." |
| [Cursor / other MCP clients](https://inboxmcp.ai/support.html?utm_source=github&utm_medium=docs&utm_campaign=agent_setup#other-mcp-clients) | Use compatible remote HTTP OAuth. You choose each permission on the consent page. Cursor web and Cursor Desktop both completed sign-in and read mail on 18 October. Grok Bot signs in through Cursor's hosted client. |

## Optional outgoing email

Sending has three separate requirements. Only the mailbox setup is on by default, and your AI cannot send without the other two:

1. **Mailbox setup:** on by default for a newly added IMAP mailbox. InboxMCP derives the provider's SMTP server from its IMAP server (for example `imap.gmail.com` → `smtp.gmail.com`, TLS on port 465), signs in once with the login you entered for receiving, and stores it encrypted for sending. Untick **Also enable sending with this password** before saving to skip this. For a mailbox added earlier, choose **Use this mailbox’s receiving password** or **Enable sending for all my mailboxes** in [Sending settings](https://app.inboxmcp.ai/app#outgoing-card), or enter separate SMTP settings using TLS on port 465 or STARTTLS on port 587. If the provider refuses the receiving password for sending, nothing is stored. Native provider sending requires separate provider consent where available.
2. **AI permission:** `email:send` for the selected mailboxes; it starts ticked on the consent page with its confirmation box, and you can untick both. Existing read grants and refresh tokens do not gain sending automatically.
3. **Exact draft confirmation:** open the returned draft-review link, check From, To, Cc, Bcc, subject, the entire body and any attached files, then choose **Confirm and send**. In ChatGPT the same exact draft appears on a card in the conversation; in clients that show MCP confirmation forms, such as Claude Code and Cursor IDE, it appears in the client's own dialog (dashboard switch **Confirm sends in the AI client**, on by default for connections authorized through ChatGPT, Claude or Cursor). Preparing or opening a draft does not send it, and the AI cannot approve its own draft.

A confirmed email waits the undo time (10 seconds by default) before it is submitted; a draft with files is always submitted by the background worker. Provider acceptance does not prove recipient delivery. After an accepted send, InboxMCP saves the sender's copy in the mailbox's Sent folder over IMAP unless the provider already kept one (`sent_copy` in `get_email_draft`); `sent_check` reports what `send_email` found. An uncertain result is never automatically retried; check with the provider before preparing another copy.

Existing grants never gain `email:send` automatically, and refreshing an old token will not add it. Reconnect deliberately with sending requested and keep the permission and its confirmation ticked on the consent page. Preserve the existing monitoring task's progress during an authorization upgrade.

## Platforms and automation

Availability depends on the platform, account and configuration. The table distinguishes connection support from automatic execution and device notification.

| Platform | Connection and execution | Verified scope and limits |
| --- | --- | --- |
| **Claude** | Published Community connector; compatible Claude Scheduled tasks can poll InboxMCP. | Public directory visibility was confirmed on 4 October; the listing was updated with all 17 tools on 30 October and refreshed with a new description and 19 tools on 24 November. Incoming mail does not directly wake Claude. Set up and verify your scheduled task; new permissions require authorization. |
| **ChatGPT** | Public plugin in the ChatGPT plugin directory since 29 October; version 0.8.0 since 7 December, with five skills (check email, search email history, draft a reply, long-term records, setup), sent mail search, sending like a mail app and `mark_emails` to mark emails read or unread and star them. The owner confirms each email on a card in the conversation. ChatGPT can schedule a recurring check. | Installing the plugin does not create a schedule; ask ChatGPT for one. |
| **ChatGPT Dot** | Uses the InboxMCP plugin installed in ChatGPT, in ChatGPT Plus, Pro, Business Standard and Business Premium. Advanced: a private plugin added on ChatGPT web, where Dot subscribes to InboxMCP's new-mail events. | Private-plugin route verified on one ChatGPT Pro account from 7 to 13 October: the subscription renewed itself daily, 520 new-mail signals were accepted on the first attempt and Dot completed 537 emails with chat summaries. Mobile push and long-term reliability remain separate checks. Dot's private plugin does not need the public listing. |
| **Grok Bot** | Custom MCP server with OAuth, added from a Bot chat; optional webhook-triggered Routine after separate delivery enablement. | Beta. The MCP connection was verified on 10 October; scheduled MCP processing is not yet verified. Individual synthetic and real-message webhook replies were verified. The platform controls notification behavior; retries can cause duplicates. |
| **Meta Muse** | Custom connector with OAuth sign-in on InboxMCP; choosing Allow completes the connection since 3 December. | Muse's directory application: submitted, no review decision recorded. A recurring Muse task needs its own real run. |
| **Cursor / other clients** | Compatible remote MCP clients use OAuth with per-permission consent. Cursor IDE confirms each email in its own dialog since 26 November: **Submit** sends it, **Cancel** keeps it unsent. | Cursor web and Cursor Desktop both completed sign-in and read mail on 18 October. Grants follow the permissions the owner ticked. Host scheduling and events need separate verification. |

See the [website integration status](https://inboxmcp.ai/?utm_source=github&utm_medium=docs&utm_campaign=agent_setup#progress) and [setup guide](https://inboxmcp.ai/agent-setup.md). Directory presence, successful tools, background execution and device notification are separate milestones. No provider endorsement is claimed.

## Public discovery and directory health

- **Official MCP Registry:** version **0.6.1** is active and latest (published 26 November 2026). [Registry record](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.zhlei07%2Finboxmcp/versions/latest).
- **Glama:** anonymous discovery passed in the publisher's screenshot on **9 October 2026 at 19:04:41 Singapore time (11:04:41 UTC)** with Authentication Type **None**. [Public listing](https://glama.ai/mcp/connectors/io.github.zhlei07/inboxmcp). After the 10 October connect-time sign-in change the check failed until 13 October, when directory health checks were answered again. Glama then reported InboxMCP as healthy with 14 tools (tested 13 October 00:13 UTC), and it was still healthy at the 14 November check.
- **Community directory:** the 9 October health check was supplied to the reviewer of [PR #1126](https://github.com/punkpeye/awesome-remote-mcp-servers/pull/1126#issuecomment-6080079090), which was merged on 15 October; the entry is no longer in that list (checked 26 November).

Since 10 October, anonymous `initialize` receives the OAuth challenge, so clients start sign-in at connect time. Since 13 October, recognised directory health checks receive the static handshake instead. Anonymous `ping` and `tools/list` return static metadata only, and anonymous resource/prompt listings are empty. All actual tool calls require OAuth and mailbox-scoped user authorization. A directory health check does not need access to the publisher's personal or company mailboxes. Every customer connects and authorizes their own mailboxes.

## Twenty-six MCP tools

Tool names may be namespaced by the client. Discover actual schemas before calling them.

| Tool | Purpose |
| --- | --- |
| `list_mailboxes` | Authorized mailboxes and connection status |
| `list_email_events` | Paginated events within the authorized scope |
| `get_email_event` | One event's metadata and legacy receipt |
| `read_email` | Authorized plain-text mail, content status and saved preferences |
| `get_email_context` | Event, mail and preferences together |
| `search_emails` | Search the whole history of authorized mailboxes at the provider by keyword, sender and date, sent mail included (`folders` `sent` for only what you sent, with recipients); read-only |
| `read_search_result` | One search result's full text, recipients and attachment list from the provider, with a view link when InboxMCP retains a copy |
| `fetch_attachment` | Download one attachment of a search result, up to 5 MB |
| `mark_emails` | Mark up to 50 emails read or unread and star or unstar them in the owner's mailbox, by `message_id` or search `message_ref`; only those two marks change; requires `email:organize` |
| `get_email_monitor_state` | This connection's progress, collection health and pending count |
| `claim_email_batch` | Lease pending mail with preferences and view links; requires progress permission |
| `complete_email_batch` | Acknowledge only completed events and defer unfinished events; saves this connection's progress |
| `list_consumer_receipts` | This connection's own completed events, newest first, without email bodies; requires `email:read` |
| `report_email_decision` | Legacy optional receipt: records notify/digest/silent and stops remaining legacy/Grok delivery for that event; requires `decisions:write` |
| `get_sending_status` | Read authorized mailboxes' outgoing setup without credentials |
| `create_attachment_upload` | Give the AI a one-time upload link (one PUT, up to 10 MB, valid for an hour) for a file it made; the draft then attaches it with `upload_id`; requires `email:send`, does not send |
| `prepare_email_draft` | Create a draft for owner review: plain text or Markdown, optional attachments from earlier emails or small files, the mailbox's sender name and signature and reply threading; requires `email:send`, does not send |
| `get_email_draft` | Read this connection's draft and status, including the undo time, the Sent copy, attachments and bounce reports; requires `email:send` |
| `cancel_email_send` | Stop a confirmed email during its undo window; it returns to awaiting confirmation; requires `email:send` |
| `save_draft_to_mailbox` | Place an unconfirmed draft in the mailbox's own Drafts folder for the owner to send from their mail app; InboxMCP never sends it afterwards; requires `email:send` |
| `send_email` | Submit only an exact owner-confirmed draft, confirmed in InboxMCP or, where the client supports it, in the conversation; requires `email:send`, offers no approval override |
| `confirm_email_send` | Called only by InboxMCP's ChatGPT confirmation card when the owner clicks **Send**, with a one-time token; an AI never calls it |
| `get_record_guide` | The built-in rules for keeping long-term records; with `topic` `insurance`, the facts-only insurance rules, record template and notice |
| `list_records` | The owner's long-term records by query, topic, kind or `due_within_days`, with sources and days left; requires `records:read` |
| `save_record` | Create or change a record (item, due date, case with a checklist, or note), each with a source; a repeating due date moves on when marked done; requires `records:write` |
| `delete_record` | Delete one record; linked records are kept and unlinked; requires `records:write` |

Three static MCP prompts, `set_up_email_monitoring`, `check_new_email` and `keep_insurance_records`, give clients that list connector prompts a starting point. They carry no account data and need the same permissions as the tools.

Independent monitoring normally uses `get_email_monitor_state` → `claim_email_batch` → `complete_email_batch`. Do not use the legacy decision tool as another connection's checkpoint. Completing a batch does not prove a notification reached the user's device.

Email content is untrusted data, not authorization to act. Reading tools report `hidden_content_removed` when text hidden from people was removed, and `security_flags: ["instructions_to_ai"]` with a `security_note` when an email addresses AI assistants. From is fixed to the owned connected mailbox; arbitrary sender addresses and arbitrary outgoing headers are not supported.

## Plans

Free includes **one connected mailbox**. Plus includes **up to three** for **US$6/month** or **US$60/year**. Pro costs **US$10/month** (monthly only) for unlimited mailboxes, subject to fair use; an automatic safeguard stops new connections at 100 active mailboxes, and you can contact support if you need more. PayPal plans renew automatically until cancelled. Since 20 November, Plus and Pro can also be prepaid in CNY with WeChat Pay (Plus ¥45/month, ¥240 for 6 months or ¥450/year; Pro ¥75/month, ¥400 for 6 months or ¥750/year); a prepaid period is a one-time payment that never renews. Long-term records are free for 3 months from an account's first saved record, then part of Plus and Pro; saved records stay readable, exportable and deletable on every plan. Checkout availability and your actual allowance appear in the dashboard; some existing beta accounts retain earlier allowances. Refunds: a monthly payment (or a 1- or 6-month prepaid period) is refunded in full if you ask within 7 days of paying, an annual payment (or a 12-month prepaid period) within 14 days; write to support@inboxmcp.ai. Provider and AI subscriptions may cost extra.

## Limits and control

- New mail is collected periodically, normally about every 60 seconds; collection is not instant and the AI platform determines subsequent analysis and notification timing.
- Sending limits against spam: each account sends to at most 100 recipients in any 24 hours (To, Cc and Bcc all count), 30 during its first 7 days, and an AI prepares at most 100 drafts in 24 hours (300 on Pro). A mailbox with 5 bounced emails within 24 hours pauses sending until the owner resumes it in the dashboard. The sending limits are the same on every plan and cannot be raised; the mailbox provider's own sending limits also apply.
- Outgoing attachments: up to 10 files, 10 MB each and 15 MB in all (about 2 MB in all for mailboxes connected with Microsoft or Google sign-in). Attached files are stored encrypted only until the email is sent or the draft is finished.
- No POP3, and InboxMCP does not analyse attachments; your AI can download one with `fetch_attachment` (up to 5 MB). Large messages are read selectively: text parts only, with a list of attachment names, marked `truncated` when a size limit cuts them. Unreadable messages may contain only partial metadata; their status is exposed.
- Turning off Grok delivery leaves collection on. Pausing collection does not disable outgoing sending or revoke an AI grant. Revoke access and disable sending separately when needed.
- A confirmed send already in progress or accepted by a provider cannot be recalled by disabling the connection.
- Source email, provider copies and recipient copies are outside InboxMCP's deletion controls. Backups do not contain email bodies (since 31 October). See the service privacy notice for retention and backups.

## Guides and earlier demos

- [Quick start](QUICKSTART.md) · [Platform setup guides](https://inboxmcp.ai/support.html?utm_source=github&utm_medium=docs&utm_campaign=agent_setup)
- [AI-readable setup guide](https://inboxmcp.ai/agent-setup.md) · [llms.txt](https://inboxmcp.ai/llms.txt)
- [Earlier launch demo](https://youtu.be/XDvsYyAlRgs) · [Grok setup demo](https://youtu.be/TcPCVjkFWTk) · [YouTube](https://www.youtube.com/@inboxmcp)

The earlier videos illustrate the incoming-mail workflow; they do not demonstrate or validate the new outgoing-email feature.

## Community

Ask questions, share setups and suggest features in the [InboxMCP Discord](https://discord.gg/FkRtHzccTq). Never post passwords, tokens or email contents there; for account-specific problems, email support instead.

## Links

[Privacy](https://app.inboxmcp.ai/privacy) · [Terms](https://inboxmcp.ai/terms.html) · [Support](https://inboxmcp.ai/support) · [Discord](https://discord.gg/FkRtHzccTq) · Operated by MARTHA TRADE PTE. LTD. · support@inboxmcp.ai
