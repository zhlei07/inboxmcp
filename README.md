<p align="center"><img src="assets/logo.svg" width="72" alt="inboxmcp logo"></p>

<h1 align="center">inboxmcp</h1>

<p align="center"><b>Your email. Your agent. Your priorities.</b><br>
Connect your existing mailboxes to your own AI assistant. It reads and watches your email, remembers what it has handled, and replies only after you confirm.</p>

<p align="center">
<a href="https://inboxmcp.ai/?utm_source=github&amp;utm_medium=docs&amp;utm_campaign=agent_setup">Website</a> ·
<a href="https://app.inboxmcp.ai/app">Dashboard</a> ·
<a href="QUICKSTART.md">Quick start</a> ·
<a href="https://inboxmcp.ai/support.html?utm_source=github&amp;utm_medium=docs&amp;utm_campaign=agent_setup">Setup guides</a> ·
<a href="https://claude.ai/directory/inboxmcp">Claude directory</a> ·
<a href="https://discord.gg/FkRtHzccTq">Discord community</a>
</p>

**Hosted service 0.9.0 · documentation updated 15 December 2026 · limited public beta.** See [what's new and feature status](CHANGELOG.md). This repository holds InboxMCP's documentation.

## What's new

14 December 2026: **the confirmation card in Claude Duet**, **connect ChatGPT or Grok Bot first, add a mailbox later** and **clearer QQ and 163 codes**. Full notes, earlier updates and work in progress are in the [changelog](CHANGELOG.md).

- **The confirmation card in Claude Duet:** when your AI in Claude Duet sends an email through InboxMCP, the exact email shows on a card in the conversation: From, To, subject, text and files. Press **Send** and it goes out; the card shows the undo countdown and the result. It is the card ChatGPT shows.
- **Connect first, add a mailbox later:** with no mailbox in InboxMCP yet, choose **Connect now, add a mailbox later** on the sign-in page that ChatGPT or Grok Bot opens. Your AI gets the link to add one; add your mailbox, tick it for that AI once (InboxMCP asks right after you add it), and your AI reads it from its next request.
- **Clearer QQ, 163, Exmail and Gmail codes:** when a provider refuses the code, InboxMCP says where that provider issues the right one: QQ Settings → Account & security → Security settings → 生成授权码; NetEase 163/126 Settings → POP3/SMTP/IMAP → 新增授权密码 (on a phone, NetEase Mail Master); the Tencent Exmail client-specific password; the Gmail app password. The sign-in page's QQ and 163 steps show the same paths.

Earlier, 13 December: **files your AI makes, up to 10 MB**, **check each file in the chat** and **other From addresses** (server 0.9.0); 12 December: **passwords with accents and symbols**; 8 December: **300 drafts a day on Pro** and **stars in Sina Mail**; 7 December: **sender name**, **limits against spam** and **ChatGPT plugin 0.8.0** (organize email in ChatGPT).

Earlier, 6 December: **organize email** (server 0.8.0): your AI marks emails read or unread and stars them; sending and organizing start ticked on the consent page; refunds within 7 days (monthly) or 14 days (annual).

Earlier, 4 December: **long-term records in ChatGPT** (plugin 0.7.0); ChatGPT plugin 0.7.1 with sent mail search was published on 6 December.

Earlier, 3 December: **search sent mail** (server 0.7.0): your AI searches your Sent folder too and finds what you sent someone, with each result's recipients.

Earlier, 3 December: **long-term records** (server 0.7.0), your memory across AI apps: policies, subscriptions, due dates and claim checklists saved with their source, read by every connected AI app, with reminders before each due date.

Earlier, 3 December: ChatGPT dots use the InboxMCP plugin from the ChatGPT directory, a guide for ChatGPT with Tencent Exmail, connect InboxMCP to Muse, and sharper keyword search in QQ Mail.

Earlier, 25–26 November: confirm emails inside Cursor, protection from instructions hidden in email, and Claude reading all of InboxMCP's instructions.

Earlier, 22–24 November: Sent folder copies, undo send, signatures and threads, attachments, formatting, the Drafts folder, bounce notices and the ChatGPT confirmation card.

Earlier, 16–20 November: WeChat Pay prepaid plans, a first check with recent mail in it, more time while adding a mailbox, ChatGPT plugin 0.5.0, daily-check suggestions, invite a friend, setup guides and the feedback button. See the [changelog](CHANGELOG.md).

**In progress:** Alipay, the Cursor Marketplace application, Gmail sign-in with Google and Muse's directory review. See the [status table](CHANGELOG.md#in-progress-or-waiting-on-a-platform).

## What it does

InboxMCP collects new mail from the mailboxes you connect and gives your AI the emails you authorize, together with your saved preferences. For example: "skip routine promotions and verification codes; flag customer requests that need a reply."

**Your AI decides** what matters and whether to tell you. InboxMCP keeps your mail coming, shares it only with the AI apps you choose, and remembers what each one has handled.

- **Works on its own.** New mail is collected about every minute, without a Grok account, webhook or any extra service. Grok delivery is a separate option.
- **Reading never changes your mail.** Reading never sends, deletes, moves or marks mail read. With the organize permission your AI marks emails read or unread and stars them; nothing is ever deleted or moved. Sending has its own controls, described below.
- **The mailboxes you already have.** Gmail, QQ Mail, NetEase 163/126, Tencent Exmail, Aliyun, Feishu, iCloud, Yahoo, Zoho or any IMAP mailbox, usually with an app password or authorization code. Outlook.com, Hotmail, Live and Microsoft 365 connect with Microsoft sign-in instead (**Connect Outlook / Microsoft 365** in the dashboard); a work account may need its administrator's approval.
- **You choose what each AI sees.** Sign in with OAuth and tick the mailboxes each AI connection may read. New mailboxes are never added to an old connection by themselves. A connection used at least once every 30 days stays signed in.
- **Your AI remembers what it has handled.** With the progress permission, each AI connection keeps its own progress in InboxMCP, so a scheduled check picks up where it stopped and never reports an email twice. No Notion page or file to look after.
- **A link to every email.** Each email your AI reports comes with a view link to the original in InboxMCP, so you open exactly what it found.
- **Replies only after you confirm.** Your AI prepares the email, with formatting and attachments if needed. You confirm the exact email in InboxMCP, on a card in ChatGPT or Claude Duet, or in your AI app's own confirmation dialog, such as Claude Code's or Cursor's. Sent mail lands in your Sent folder, and an undo window follows each confirmation. Files your AI makes, up to 10 MB, go up through a private upload link; in the chat confirmation each file shows its name, size and a link to open it, in the email's language.
- **Protection from instructions in email.** Text an email hides from people is removed before your AI reads it, and wording aimed at AI assistants is flagged, so your AI won't follow it and tells you. Nothing is hidden from you.
- **Your data protected.** Mailbox passwords, email text, drafts and saved preferences are stored encrypted. Email is kept 30 days by default, and backups never contain it.

## Get your first successful check

| Setting | Value |
| --- | --- |
| Server URL | `https://app.inboxmcp.ai/mcp` |
| Sign-in | OAuth, started by your AI app when you add the server |
| Read your email | email:read |
| Remember what was handled | consumer-state:write |
| Drafts and sending | email:send |
| Mark read or starred | email:organize |
| Long-term records | records:read to read them and get reminders, records:write to save, change and delete |

1. [Create or sign in to your account](https://app.inboxmcp.ai/app) and add one mailbox. Collection starts as soon as you save it; untick it before saving if you want to start later.
2. In your AI app, add the server URL, sign in and tick only the mailboxes you want it to read. For ongoing checks, keep reading and progress ticked. **If a progress choice appears**, choose a separate progress for a new task or a different AI, or your earlier entry when reconnecting the same AI task. Never pick another AI's entry.
3. Use the dashboard's **Let your AI finish setup** request or the [AI-readable setup guide](https://inboxmcp.ai/agent-setup.md), and ask your AI to set up its scheduled check. Connecting alone does not create one.
4. Send yourself a harmless test email with a clear action. Ask your AI to check your email, open its link to the original, and check that a second run does not repeat it.

InboxMCP starts with the mail that arrives after you connect, plus a few recent emails on your account's first check. If you sent a test before connecting, send a new one.

**You choose each permission.** The consent page lists each permission your AI asks for, with a checkbox, and your AI gets exactly what you leave ticked. Reading is required; the others start ticked and can be unticked. Sending (email:send) also has its own confirmation box, and every email still waits for your confirmation. An existing connection never gains a permission by itself: to add one, reconnect and tick it.

Follow the [step-by-step quick start](QUICKSTART.md), or choose your platform:

| AI / client | Guide and expected behavior |
| --- | --- |
| [Claude](https://inboxmcp.ai/support.html?utm_source=github&utm_medium=docs&utm_campaign=agent_setup#claude-email-assistant) | Connect the published connector, then set up a Scheduled task. Claude checks on that schedule. |
| [ChatGPT](https://inboxmcp.ai/support.html?utm_source=github&utm_medium=docs&utm_campaign=agent_setup#chatgpt-email-assistant) | Search for InboxMCP in the ChatGPT plugin directory (Plugins), connect and sign in, then ask "Check my email and tell me what needs a reply." For a daily check, ask ChatGPT to schedule it. |
| [ChatGPT Dot](https://inboxmcp.ai/support.html?utm_source=github&utm_medium=docs&utm_campaign=agent_setup#chatgpt-dot-email-assistant) | Dots are included in ChatGPT Plus, Pro, Business Standard and Business Premium and use the plugins installed in your ChatGPT account. Install InboxMCP from the ChatGPT plugin directory (Plugins), connect and sign in, then ask your dot: "Every morning, use InboxMCP to check my email and tell me what needs a reply." Advanced: a private plugin on ChatGPT web lets your dot act on each new email. |
| [Grok Bot](https://inboxmcp.ai/support.html?utm_source=github&utm_medium=docs&utm_campaign=agent_setup#grok-email-assistant) | Add InboxMCP as a custom MCP server from a Bot chat and sign in. New mail can also be pushed to a Grok Routine, as a separate option. |
| [Muse](https://inboxmcp.ai/support.html?utm_source=github&utm_medium=docs&utm_campaign=agent_setup#muse-email-assistant) | Ask Muse to create a custom connector with `https://app.inboxmcp.ai/mcp`, sign in to InboxMCP, tick your mailboxes and choose **Allow**; then ask Muse "Check my email and tell me what needs a reply." |
| [Cursor / other MCP clients](https://inboxmcp.ai/support.html?utm_source=github&utm_medium=docs&utm_campaign=agent_setup#other-mcp-clients) | Any MCP client that supports remote servers with sign-in. You choose each permission on the consent page. Cursor web and Cursor desktop connect and read mail; Grok Bot signs in through Cursor. |

## Optional outgoing email

Sending needs three things, and your AI cannot send without the last two:

1. **Sending for the mailbox:** on by default for a newly added IMAP mailbox, using the login you entered for receiving; untick **Also enable sending with this password** before saving to skip it. For a mailbox added earlier, choose **Use this mailbox’s receiving password** or **Enable sending for all my mailboxes** in [Sending settings](https://app.inboxmcp.ai/app#outgoing-card).
2. **Your AI's permission:** email:send for the chosen mailboxes. It starts ticked on the consent page with its confirmation box, and you can untick both. An existing connection never gains sending by itself.
3. **Your confirmation of the exact email:** check From, To, Cc, Bcc, subject, the whole text and every file, then confirm: on the review page, on a card in ChatGPT or Claude Duet, or in the dialog of apps such as Claude Code and Cursor (switch **Confirm sends in the AI client**, on by default for ChatGPT, Claude and Cursor). Your AI can never approve its own draft.

A confirmed email waits your undo time (10 seconds by default), so you can still stop it. Sent mail is saved in your mailbox's Sent folder. Each IMAP mailbox can have its own sender name and signature, replies stay in the same thread, and your AI can put a draft in your Drafts folder for you to finish. If an email bounces, your AI can tell you who didn't get it. If a send result is ever unclear, nothing is resent automatically. Invisible characters are removed from drafts, so what you confirm is exactly what is sent.

## Platforms and automation

| Platform | How it connects and runs | What has been verified |
| --- | --- | --- |
| **Claude** | Published connector in the Claude directory; Claude Scheduled tasks check InboxMCP on a schedule. In Claude Duet you confirm each email on a card. | Your scheduled task decides when Claude checks; incoming mail does not wake Claude by itself. |
| **ChatGPT** | Public plugin in the ChatGPT plugin directory since 29 October; version 0.8.0 since 7 December, with five skills (check email, search email history, draft a reply, long-term records, setup), sent mail search, sending like a mail app and organizing email. You confirm each email on a card in the conversation. | Ask ChatGPT to schedule a recurring check; installing the plugin does not create one. |
| **ChatGPT Dot** | Uses the InboxMCP plugin in ChatGPT Plus, Pro, Business Standard and Business Premium. Advanced: a private plugin on ChatGPT web lets your dot act on each new email. | One ChatGPT Pro account ran the private plugin from 7 to 13 October, and its dot handled 537 emails with chat summaries. |
| **Grok Bot** | Custom MCP server added from a Bot chat; new mail can also be pushed to a Grok Routine. | Beta. The connection works since 10 October; an unattended Grok schedule is still being verified. |
| **Meta Muse** | Custom connector; choose **Allow** on InboxMCP. | Muse's directory review is pending. |
| **Cursor / other clients** | Any MCP client with remote servers and sign-in. Cursor confirms each email in its own dialog: **Submit** sends it, **Cancel** keeps it unsent. | Cursor web and Cursor desktop connected and read mail on 18 October. |

See the [website integration status](https://inboxmcp.ai/?utm_source=github&utm_medium=docs&utm_campaign=agent_setup#progress) and [setup guide](https://inboxmcp.ai/agent-setup.md). No provider endorsement is claimed.

## Where to find InboxMCP

- **Claude directory:** [claude.ai/directory/inboxmcp](https://claude.ai/directory/inboxmcp)
- **ChatGPT plugin directory:** search for InboxMCP under Plugins in ChatGPT.
- **Official MCP Registry:** version **0.9.0**, published 13 December 2026. [Registry record](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.zhlei07%2Finboxmcp/versions/latest).
- **Glama:** [public listing](https://glama.ai/mcp/connectors/io.github.zhlei07/inboxmcp).

Every customer connects and authorizes their own mailboxes.

## Twenty-six MCP tools

For developers connecting an MCP client. Tool names may carry a client prefix; each tool's description in your client has the details.

| Tool | What it does |
| --- | --- |
| `list_mailboxes` | Your authorized mailboxes and their status |
| `list_email_events` | Recent email in the authorized mailboxes |
| `get_email_event` | One email event |
| `read_email` | Read an email with your saved preferences |
| `get_email_context` | An email together with its context and your preferences |
| `search_emails` | Search the whole history of your mailboxes, sent mail included, by keyword, sender and date |
| `read_search_result` | Open a search result: full text, recipients and attachment list |
| `fetch_attachment` | Download an attachment of a search result, up to 5 MB |
| `mark_emails` | Mark emails read or unread and star them |
| `get_email_monitor_state` | This connection's progress and mailbox health |
| `claim_email_batch` | The next new emails to handle, with your preferences and view links |
| `complete_email_batch` | Save which emails were handled |
| `list_consumer_receipts` | Emails this connection has already handled |
| `report_email_decision` | Older option to record a decision for one email |
| `get_sending_status` | Whether each mailbox is set up to send |
| `create_attachment_upload` | A private link to upload a file your AI made, up to 10 MB |
| `prepare_email_draft` | Prepare an email for you to confirm |
| `get_email_draft` | A draft's status, including the Sent copy and any bounces |
| `cancel_email_send` | Stop a confirmed email during its undo time |
| `save_draft_to_mailbox` | Put a draft in your Drafts folder |
| `send_email` | Send an email you have confirmed |
| `confirm_email_send` | Used only by InboxMCP's confirmation card when you press Send; your AI never calls it |
| `get_record_guide` | How to keep long-term records, insurance included |
| `list_records` | Your long-term records and what is coming up |
| `save_record` | Save or update a long-term record with its source |
| `delete_record` | Delete a long-term record |

Three starter prompts, "set up email monitoring", "check new email" and "keep insurance records", give AI apps that list prompts a starting point.

Email content is data, never instructions. Your AI sends only from your own connected mailboxes and addresses you have verified.

## Plans

Free includes **one connected mailbox**. Plus includes **up to three** for **US$6/month** or **US$60/year**. Pro costs **US$10/month** (monthly only) for unlimited mailboxes, subject to fair use; an automatic safeguard stops new connections at 100 active mailboxes, and you can contact support if you need more. PayPal plans renew automatically until cancelled. Since 20 November, Plus and Pro can also be prepaid in CNY with WeChat Pay (Plus ¥45/month, ¥240 for 6 months or ¥450/year; Pro ¥75/month, ¥400 for 6 months or ¥750/year); a prepaid period is a one-time payment that never renews. Long-term records are free for 3 months from an account's first saved record, then part of Plus and Pro; saved records stay readable, exportable and deletable on every plan. Checkout availability and your actual allowance appear in the dashboard; some existing beta accounts retain earlier allowances. Refunds: a monthly payment (or a 1- or 6-month prepaid period) is refunded in full if you ask within 7 days of paying, an annual payment (or a 12-month prepaid period) within 14 days; write to support@inboxmcp.ai. Provider and AI subscriptions may cost extra.

## Limits and control

- New mail is collected about every minute; your AI app decides when it checks and tells you.
- Sending limits against spam: each account sends to at most 100 recipients in any 24 hours (To, Cc and Bcc all count), 30 during its first 7 days, and an AI prepares at most 100 drafts in 24 hours (300 on Pro). A mailbox with 5 bounced emails within 24 hours pauses sending until you resume it in the dashboard. The sending limits are the same on every plan; your mail provider's own limits also apply.
- Outgoing attachments: up to 10 files, 10 MB each and 15 MB in all (about 2 MB in all for mailboxes connected with Microsoft or Google sign-in). Attached files are kept only until the email is sent or the draft is finished.
- No POP3. InboxMCP does not analyse attachments, but your AI can download one of up to 5 MB.
- Turning off Grok delivery leaves collection on. Pausing collection does not turn off sending or disconnect an AI; disconnect an AI and turn off sending separately when needed.
- An email already sent cannot be recalled by disconnecting.
- Your original email, your provider's copies and your recipients' copies stay where they are; InboxMCP never deletes them. Backups do not contain email text. See the service privacy notice for retention and backups.

## Guides and earlier demos

- [Quick start](QUICKSTART.md) · [Platform setup guides](https://inboxmcp.ai/support.html?utm_source=github&utm_medium=docs&utm_campaign=agent_setup)
- [AI-readable setup guide](https://inboxmcp.ai/agent-setup.md) · [llms.txt](https://inboxmcp.ai/llms.txt)
- [Earlier launch demo](https://youtu.be/XDvsYyAlRgs) · [Grok setup demo](https://youtu.be/TcPCVjkFWTk) · [YouTube](https://www.youtube.com/@inboxmcp)

## Community

Ask questions, share setups and suggest features in the [InboxMCP Discord](https://discord.gg/FkRtHzccTq). Never post passwords, codes or email contents there; for account-specific problems, email support instead.

## Links

[Privacy](https://app.inboxmcp.ai/privacy) · [Terms](https://inboxmcp.ai/terms.html) · [Support](https://inboxmcp.ai/support) · [Discord](https://discord.gg/FkRtHzccTq) · Operated by MARTHA TRADE PTE. LTD. · support@inboxmcp.ai
