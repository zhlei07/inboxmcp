# Connect your own mailbox to your AI

InboxMCP is a hosted, multi-user email connector. Each person creates their own account, connects their own mailboxes and chooses which mailboxes an AI may access. Installing a connector does not expose the publisher's mailbox or another user's mail.

**Remote endpoint:** `https://app.inboxmcp.ai/mcp`

**Transport:** Streamable HTTP

**Authentication for email tools:** OAuth with PKCE, discovered from the endpoint

No local server deployment is required. Keep the endpoint exactly as shown; do not add tracking parameters, passwords or tokens to it.

## 1. Connect and collect

1. [Open InboxMCP](https://inboxmcp.ai/?utm_source=github&utm_medium=docs&utm_campaign=agent_setup) and create or sign in to your account.
2. Add a mailbox in the [dashboard](https://app.inboxmcp.ai/app). The current public setup uses supported IMAP providers with TLS on port 993; an app password or provider-specific client password may be required. Outlook.com, Hotmail, Live and Microsoft 365 use **Connect Outlook / Microsoft 365** (Microsoft sign-in, no app password). Enter credentials only on the provider or InboxMCP website, never in an AI chat.
3. Collection and sending start by default when you save the mailbox; untick either one first if you don't want it yet. Check that synchronization succeeds. Mailbox collection works independently of Grok delivery.
4. Save the preferences you want your AI to consider when reviewing mail.

Mailbox collection begins at its new-mail baseline; it is not a full historical mailbox import.

## 2. Choose your AI and authorize it

Use the platform-specific guide below. A compatible remote MCP client connects to the endpoint above, then opens InboxMCP's sign-in and consent page. Select only your intended mailboxes.

| AI / client | Guide and expected behavior |
| --- | --- |
| [Claude](https://inboxmcp.ai/support.html?utm_source=github&utm_medium=docs&utm_campaign=agent_setup#claude-email-assistant) | Connect the published connector, then verify a supported Scheduled task. Incoming mail does not directly wake Claude. |
| [ChatGPT](https://inboxmcp.ai/support.html?utm_source=github&utm_medium=docs&utm_campaign=agent_setup#chatgpt-email-assistant) | Search for InboxMCP in the ChatGPT plugin directory (Plugins), connect and sign in, then ask "Check my email and tell me what needs a reply." For a daily check, ask ChatGPT to schedule it. |
| [ChatGPT Dot](https://inboxmcp.ai/support.html?utm_source=github&utm_medium=docs&utm_campaign=agent_setup#chatgpt-dot-email-assistant) | Dots are included in ChatGPT Plus, Pro, Business Standard and Business Premium and use the plugins installed in your ChatGPT account. Install InboxMCP from the ChatGPT plugin directory (Plugins), connect and sign in, then ask your dot: "Every morning, use InboxMCP to check my email and tell me what needs a reply." Advanced: a private plugin on ChatGPT web (Plugins → Add → Add custom MCP server) lets Dot run on each new email. |
| [Grok Bot](https://inboxmcp.ai/support.html?utm_source=github&utm_medium=docs&utm_campaign=agent_setup#grok-email-assistant) | Add InboxMCP as a custom MCP server from a Bot chat and sign in with OAuth (verified 10 October). Optional webhook delivery to a Routine is a separate setting. |
| [Muse](https://inboxmcp.ai/support.html?utm_source=github&utm_medium=docs&utm_campaign=agent_setup#muse-email-assistant) | Ask Muse to create a custom connector with `https://app.inboxmcp.ai/mcp`, sign in to InboxMCP, tick your mailboxes and choose **Allow**; then ask Muse "Check my email and tell me what needs a reply." |
| [Cursor / other MCP clients](https://inboxmcp.ai/support.html?utm_source=github&utm_medium=docs&utm_campaign=agent_setup#other-mcp-clients) | Use compatible remote HTTP OAuth. You choose each permission on the consent page. Cursor web and Cursor Desktop both completed sign-in and read mail on 18 October. Grok Bot signs in through Cursor's hosted client. |

**If the processing-progress selector appears**, choose the appropriate option:

- **New task or a different AI:** choose an independent connection starting from new mail. For example, adding Dot alongside Claude should not replace Claude's progress.
- **Reconnect the same AI task:** resume that task's existing progress. Do not create a replacement task or reset its baseline just to reconnect.
- **Change the authorized mailboxes:** confirm the change. Retained mailboxes continue their progress; newly added mailboxes begin at the new authorization boundary.

The selector appears only when built-in progress is authorized and previous progress is available to choose from. The first progress-enabled connection creates its progress automatically; read-only connections have no selector. If no selector appears, continue normal authorization. Its absence is not an error. Do not select another AI's progress merely because it is the only existing entry.

### You choose each permission

- `email:read` allows reading the selected mailboxes.
- `consumer-state:write`, when available and separately authorized with reading, allows InboxMCP to save that connection's processing progress.
- `email:send`, when available and separately authorized with reading, allows draft preparation and sending only after the owner confirms the exact draft: on the website, on a card in ChatGPT, or in the AI client's own confirmation dialog (such as Claude Code or Cursor IDE).

Any dynamically registered client may request these permissions. The consent page shows a checkbox for each requested permission, and the grant is exactly what you leave ticked. `email:read` is required. Progress starts ticked; sending starts unticked and needs an extra confirmation. The issued token states the actual scope. Existing grants and refresh tokens never widen, including grants issued under the earlier read-only policy that was retired on 10 October 2026.

If your connection has only `email:read`, use it for on-demand reading. Do not promise built-in batch acknowledgements or outgoing mail, or create an external progress database as a workaround. To add progress, reconnect once with it requested and leave it ticked on the consent page, keeping the same task's saved progress. Do not loop reconnects; if the permission is still missing, check the guide for your platform or contact support.

## 3. Ask your AI to verify setup

Give your AI this request:

> Read https://inboxmcp.ai/agent-setup.md and use my existing InboxMCP connection. First call list_mailboxes to verify the authorized mailbox scope. If built-in progress is authorized, call get_email_monitor_state and use claim_email_batch / complete_email_batch for this connection. For monitoring, preserve an existing task's progress; a new task or different AI uses independent progress. Only choose a progress option if the selector appears; the first progress-enabled connection creates progress automatically, and read-only connections have no selector. Do not create a Notion page, Drive file or local cursor. Configure automatic checks only if this platform and account actually support a schedule or event subscription. State what was tested and what still needs verification. Do not enable sending or change mailbox permissions unless I request it.

The [AI-readable guide](https://inboxmcp.ai/agent-setup.md) is the detailed reference; [llms.txt](https://inboxmcp.ai/llms.txt) is its discovery index. Both are instructions to inspect, not proof that a particular client supports background execution.

For a progress-enabled monitoring connection:

1. Check collection health and pending work using `get_email_monitor_state`.
2. Claim a batch, analyze each readable item and use only the returned `view_url` in a mail reminder.
3. Complete actually processed event IDs, including intentional no-reminder decisions. Defer unreadable or unfinished IDs and continue other readable items.
4. Stop when idle; respect busy/retry times. InboxMCP saves the progress without an external state service.

Your AI platform supplies its schedule, background execution and notifications. A successful MCP connection alone does not create any of those.

## 4. Verify one new message, then check for duplicates

After authorization and setup, send yourself a harmless email with a clear requested action. Ask the AI to check it, open the returned mail-record link and check again with no new mail. For batch monitoring, the completed event should not be processed again by that same connection. Another independently authorized AI has its own progress.

Verify a real future scheduled/event-triggered run and device notification separately. Do not use a manually successful run as proof that background monitoring or mobile push works.

If a message is unreadable, defer it rather than recording it as successfully processed or silent. If collection is paused, permission is missing or retention removed pending mail, report the problem instead of claiming the monitor is working.

## Directory health checks are not mailbox access

Glama's anonymous connection test was confirmed successful in the publisher's screenshot on **9 October 2026 at 19:04:41 Singapore time (11:04:41 UTC)**, with Authentication Type set to **None**. After the 10 October change below the check failed until 13 October. Since then recognised directory health checks get the static handshake again, and Glama reports InboxMCP as healthy with 14 tools.

Since 10 October, anonymous `initialize` receives the OAuth challenge so that clients start sign-in at connect time. Since 13 October, an `initialize` from a recognised directory health check gets the static handshake instead. Anonymous discovery exposes only static metadata (`ping`, `tools/list` and empty resource/prompt catalogs). All actual tool calls still require OAuth and the user's selected-mailbox authorization. A directory does not need the publisher's real mailbox authorization to check discovery health.

## Optional outgoing mail

Check `get_sending_status`. A newly added IMAP mailbox is ready to send by default; for an earlier mailbox, turn sending on in the dashboard with one click. Grant `email:send` only by ticking it, with its confirmation, on the consent page. The AI can prepare a draft, in plain text or Markdown and with optional attachments, and share its review link. The owner reviews the exact email and confirms it in InboxMCP, or in the AI app's confirmation box where it offers one. A confirmed email waits a few seconds so it can still be undone, and a copy lands in the mailbox's Sent folder. The AI has no approval override. Provider acceptance is not proof of recipient delivery; an uncertain result must not be automatically retried.

[Full AI-readable reference](https://inboxmcp.ai/agent-setup.md) · [What's new](CHANGELOG.md) · [Support](https://inboxmcp.ai/support.html?utm_source=github&utm_medium=docs&utm_campaign=agent_setup) · [Discord community](https://discord.gg/FkRtHzccTq)
