# 5. Notifications

An alert that reaches nobody is a log entry.

## Contact groups before contacts

Create groups that match who can act:

| Group | Receives |
| --- | --- |
| `it-oncall` | Everything critical, at any hour |
| `it-office` | Important and above, working hours |
| `security` | Camera and recorder problems |
| `management` | A weekly summary, not individual alerts |

Attach a contact group to folders, not to individual hosts, so a new camera inherits the right
routing without anyone remembering to set it.

## Email

- Point Checkmk at a real SMTP relay. Sending directly from the monitoring server usually lands in
  spam, and a spam-foldered alert is the same as no alert.
- Use a sending address that a human recognises, and a subject prefix such as `[monitoring]`.
- Send a test notification and confirm it arrives on a phone, not just in the mailbox.

## Telegram

Telegram is the fastest channel for a small IT team, and it works when email is the thing that
broke.

1. Create a bot with the BotFather and note the token.
2. Get the chat ID of the group you want alerts in.
3. Configure the Telegram notification script in Checkmk with the token and the chat ID, then
   attach it to the notification rule for `it-oncall`.
4. Keep the token in the password manager. A leaked bot token is a leaked alert channel.

Send a test. Then send a test from the monitoring server with the network cable pulled, because
that is the situation where you actually need it.

## Escalation

- First notification to `it-oncall`.
- If the problem is still unacknowledged after 30 minutes, escalate to the second person.
- Everything that is acknowledged stops escalating. An acknowledged problem is somebody's job now.

## Notification periods

Match the hours to the criticality:

- Critical: 24/7.
- Important: working hours, plus a single night-time summary.
- Nice to know: never by message. Put it in a daily digest and read it with the morning coffee.

## The test nobody runs

Once a month, break something on purpose: pull a camera's cable, or stop a test service. Confirm
the alert arrives on the phone within a couple of minutes, then fix it. A notification chain that
has never been tested is a hope.
