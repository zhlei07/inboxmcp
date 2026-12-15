# Connect your own mailbox to your AI

InboxMCP is a hosted email connector. Each person creates their own account, connects their own mailboxes and chooses which mailboxes an AI may read. Installing the connector never exposes anyone else's mail.

**Server URL:** `https://app.inboxmcp.ai/mcp`

**Sign-in:** OAuth; your AI app opens InboxMCP's sign-in when you add the server.

There is nothing to install or run yourself. Keep the server URL exactly as shown, and never add passwords or codes to it.

## 1. Add your mailbox

1. [Open InboxMCP](https://inboxmcp.ai/?utm_source=github&utm_medium=docs&utm_campaign=agent_setup) and create or sign in to your account.
2. Add a mailbox in the [dashboard](https://app.inboxmcp.ai/app). Gmail, QQ Mail, NetEase 163/126, Tencent Exmail and most other providers use an app password or authorization code; the dashboard shows where to get it. Outlook.com, Hotmail, Live and Microsoft 365 use **Connect Outlook / Microsoft 365** (Microsoft sign-in, no app password). Enter passwords and codes only on your provider's or InboxMCP's website, never in an AI chat.
3. Collection and sending start as soon as you save the mailbox; untick either one first if you don't want it yet. Mailbox collection works on its own, with or without Grok delivery.
4. Save the preferences you want your AI to follow when it reviews your mail.

InboxMCP starts with the mail that arrives after you connect; your account's first check also includes a few recent emails.

## 2. Choose your AI and sign in

Use the guide for your AI below. Your AI app connects to the server URL and opens InboxMCP's sign-in and consent page. Tick only the mailboxes you want it to read.

| AI / client | Guide and expected behavior |
| --- | --- |
| [Claude](https://inboxmcp.ai/support.html?utm_source=github&utm_medium=docs&utm_campaign=agent_setup#claude-email-assistant) | Connect the published connector, then set up a Scheduled task. Claude checks on that schedule. |
| [ChatGPT](https://inboxmcp.ai/support.html?utm_source=github&utm_medium=docs&utm_campaign=agent_setup#chatgpt-email-assistant) | Search for InboxMCP in the ChatGPT plugin directory (Plugins), connect and sign in, then ask "Check my email and tell me what needs a reply." For a daily check, ask ChatGPT to schedule it. |
| [ChatGPT Dot](https://inboxmcp.ai/support.html?utm_source=github&utm_medium=docs&utm_campaign=agent_setup#chatgpt-dot-email-assistant) | Dots are included in ChatGPT Plus, Pro, Business Standard and Business Premium and use the plugins installed in your ChatGPT account. Install InboxMCP from the ChatGPT plugin directory (Plugins), connect and sign in, then ask your dot: "Every morning, use InboxMCP to check my email and tell me what needs a reply." Advanced: a private plugin on ChatGPT web lets your dot act on each new email. |
| [Grok Bot](https://inboxmcp.ai/support.html?utm_source=github&utm_medium=docs&utm_campaign=agent_setup#grok-email-assistant) | Add InboxMCP as a custom MCP server from a Bot chat and sign in. New mail can also be pushed to a Grok Routine, as a separate option. |
| [Muse](https://inboxmcp.ai/support.html?utm_source=github&utm_medium=docs&utm_campaign=agent_setup#muse-email-assistant) | Ask Muse to create a custom connector with `https://app.inboxmcp.ai/mcp`, sign in to InboxMCP, tick your mailboxes and choose **Allow**; then ask Muse "Check my email and tell me what needs a reply." |
| [Cursor / other MCP clients](https://inboxmcp.ai/support.html?utm_source=github&utm_medium=docs&utm_campaign=agent_setup#other-mcp-clients) | Any MCP client that supports remote servers with sign-in. You choose each permission on the consent page. Cursor web and Cursor desktop connect and read mail; Grok Bot signs in through Cursor. |

**If a progress choice appears** on the consent page:

- **A new task or a different AI:** choose a separate progress that starts from new mail. For example, adding a dot alongside Claude should not take over Claude's progress.
- **Reconnecting the same AI task:** choose that task's earlier entry, so it carries on where it stopped.
- **Never pick another AI's entry**, even if it is the only one listed.

The choice appears only when there is earlier progress to choose from; if it doesn't appear, just continue.

### You choose each permission

- **email:read** lets your AI read the mailboxes you ticked. It is required.
- **consumer-state:write** lets InboxMCP remember which emails this connection has handled, so nothing is reported twice.
- **email:send** lets your AI prepare emails and send them only after you confirm the exact email: on the website, on a card in ChatGPT or Claude Duet, or in your AI app's own confirmation dialog, such as Claude Code's or Cursor's.
- **email:organize** lets your AI mark emails read or unread and star them.
- **records:read** and **records:write** let your AI read and keep long-term records, such as policies and renewal dates.

The consent page shows a checkbox for each permission your AI asks for, and your AI gets exactly what you leave ticked. Everything except reading starts ticked and can be unticked; sending also has its own confirmation box. An existing connection never gains a permission by itself: to add one, reconnect once and tick it, keeping the same task's progress.

## 3. Ask your AI to finish setup

Give your AI this request:

> Read https://inboxmcp.ai/agent-setup.md and use my existing InboxMCP connection. Check which mailboxes you can read and whether your progress is saved in InboxMCP. Keep an existing task's progress; a new task or a different AI gets its own. Don't create a Notion page, Drive file or local file to track progress. Set up automatic checks only if this app really supports a schedule. Tell me what you tested and what still needs checking. Don't turn on sending or change permissions unless I ask.

The [AI-readable guide](https://inboxmcp.ai/agent-setup.md) has everything your AI needs; [llms.txt](https://inboxmcp.ai/llms.txt) points to it.

Your AI app provides the schedule and the notifications; connecting alone does not create them.

## 4. Test with one email

Send yourself a harmless email with a clear action. Ask your AI to check your email, open the link to the original it gives you, and check again with no new mail: the same email should not come back. Another AI you connect keeps its own progress.

Check a real scheduled run and your phone notification separately.

## Optional outgoing mail

A newly added IMAP mailbox is ready to send; for an earlier mailbox, turn sending on in the dashboard with one click. Give your AI sending by ticking email:send, with its confirmation box, on the consent page. Your AI prepares the email, in plain or formatted text and with attachments if needed, and you confirm the exact email in InboxMCP or in your AI app. A confirmed email waits a few seconds so you can still undo it, and a copy lands in your mailbox's Sent folder. Your AI can never approve its own email.

[Full AI-readable reference](https://inboxmcp.ai/agent-setup.md) · [What's new](CHANGELOG.md) · [Support](https://inboxmcp.ai/support.html?utm_source=github&utm_medium=docs&utm_campaign=agent_setup) · [Discord community](https://discord.gg/FkRtHzccTq)
