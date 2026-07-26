# Automation prompt (paste into Cursor Automations)

Copy this into your **Client Follow-up Reminder** automation instructions:

```
Follow AGENTS.md in this repository exactly.

On each run:
1. Read clients.json
2. Use Exchange MCP to scan Sent Items and find the last email you sent to each client
3. Flag any client not contacted in the last 30 days
4. Build the overdue list with name, email, company, last contacted, and days overdue for every flagged client
5. Email the full report to Kaiya Pandit using Exchange MCP send-mail (send to your own mailbox via get-user "me")

NEVER send an email that only says how many clients need contact. Always include the full bulleted list of names, emails, and companies.

Do not modify repo files. Do not email clients directly.
```

After updating the prompt in the Automations editor, save and re-run the automation to test.
