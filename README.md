# Client Follow-up Reminder Agent

Automatically emails you every ~15 days with a list of clients you haven't sent an email to in the last 30 days.

## How it works

1. A **Cursor Automation** runs on the 1st and 16th of each month at 9:00 AM.
2. The agent reads your client list from `clients.json`.
3. For each client, it searches your Outlook **Sent Items** for the most recent email you sent to them.
4. It emails you a summary of anyone not contacted in 30+ days, including name, email, and company.

**Contact rule:** Only emails **you sent** count. Incoming mail and calendar meetings are ignored.

## Setup

### 1. Add your clients

Edit [`clients.json`](clients.json) with your real client list:

```json
[
  { "name": "Jane Smith", "email": "jane@acme.com", "company": "Acme Corp" },
  { "name": "John Doe", "email": "john@contoso.com", "company": "Contoso Ltd" }
]
```

Replace the placeholder entries with your actual clients. Each entry needs `name`, `email`, and `company`.

### 2. Connect Exchange MCP

The agent uses the **Exchange MCP Server** to read your Outlook Sent Items and send the report email. Make sure it is connected and authenticated in Cursor:

**Settings → MCP → Exchange-MCP-Server** — status should show as connected.

### 3. Test the automation

1. Update [`clients.json`](clients.json) with your real clients.
2. In **Cursor → Automations**, open **Client Follow-up Reminder**.
3. Paste the prompt from [`AUTOMATION_PROMPT.md`](AUTOMATION_PROMPT.md) into the automation instructions.
4. Enable the **Exchange MCP** tool and save.
5. Trigger a manual run from the Automations UI (or wait for the schedule).

**What a good email looks like:**

```
Client Follow-up Reminder

The following 2 client(s) have not been emailed in the last 30 days:

• Jane Smith — jane@acme.com — Acme Corp
  Last contacted: Never | Days overdue: 999

• John Doe — john@contoso.com — Contoso Ltd
  Last contacted: Never | Days overdue: 999
```

If you only see a count without names, update the automation prompt using [`AUTOMATION_PROMPT.md`](AUTOMATION_PROMPT.md) and run again.

**Chat test:** In Cursor chat, ask:

> Follow the instructions in AGENTS.md and send me the client follow-up report now.

This runs the full check and sends the email immediately.

### 4. Enable the Cursor Automation

The automation is configured to:
- **Trigger:** 9:00 AM on the 1st and 16th of each month (~every 15 days)
- **Tools:** Exchange MCP Server (read mail + send report email)
- **Instructions:** Follow `AGENTS.md`

Open **Cursor → Automations** to review, enable the Exchange MCP tool, and turn it on.

## Configuration

| Setting | Default | How to change |
|---------|---------|---------------|
| Contact threshold | 30 days | Edit the `30` references in [`AGENTS.md`](AGENTS.md) |
| Schedule | 1st & 16th, 9:00 AM | Adjust the cron trigger in the Cursor Automation |
| Client list | `clients.json` | Add/remove entries in the JSON file |
| Report delivery | Email to Kaiya Pandit (your Outlook mailbox) | Resolved automatically via Exchange MCP |

## Files

| File | Purpose |
|------|---------|
| [`clients.json`](clients.json) | Your tracked client list (name + email + company) |
| [`AGENTS.md`](AGENTS.md) | Agent instructions executed on each run |
| [`AUTOMATION_PROMPT.md`](AUTOMATION_PROMPT.md) | Prompt to paste into the Cursor Automation |
| [`README.md`](README.md) | This setup guide |

## Troubleshooting

**Email missing client names**
- Update the automation instructions using [`AUTOMATION_PROMPT.md`](AUTOMATION_PROMPT.md).
- Confirm [`AGENTS.md`](AGENTS.md) is committed and the automation can read the repo.
- Re-run the automation and verify each overdue client appears by name, email, and company.

**Report shows "Never" for a client you recently emailed**
- Confirm the email was sent from the same Outlook account connected to Exchange MCP.
- Check that the client's email in `clients.json` exactly matches the address you sent to (including any alternate addresses).

**No email received**
- Verify the Cursor Automation is enabled and the Exchange MCP server is authenticated.
- Check your Sent Items — the report is saved there too.
- Run a manual test (see step 3 above) to isolate the issue.

**Exchange MCP auth error**
- Go to **Settings → MCP → Exchange-MCP-Server** and reconnect.
- If you see an OAuth/client assertion error, re-authenticate from Cursor Settings rather than from chat.

**Wrong timezone on dates**
- The agent uses UTC for date calculations. Sent timestamps from Outlook are converted to whole-day counts.
