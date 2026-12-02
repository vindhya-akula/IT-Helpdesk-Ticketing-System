# IT Helpdesk Case Management (Salesforce)

A Salesforce IT Helpdesk built on the standard **Case** object in a Developer Edition org. New support cases are routed automatically to a helpdesk queue, high-priority cases that sit untouched are escalated and reassigned, and reports plus a dashboard give a live view of ticket volume.

## Features

| Area | What was built |
|---|---|
| Case intake | Priority defaults to **Medium**; a validation rule blocks saving a case with a blank Priority; Case Origin is required |
| Routing | **IT Helpdesk** queue (supports Case) and an assignment rule, *IT Helpdesk Routing*, that routes new cases to it |
| Escalation | Rule *IT Helpdesk Case Escalation*: Priority = High and Status not Closed, escalates **30 minutes** after creation (business hours ignored), reassigns to the escalation owner and sends an email |
| Notifications | Classic email templates for assignment and escalation |
| Reporting | Reports: **Cases by Status**, **Cases by Priority**, **Escalated Cases** |
| Dashboard | **IT Helpdesk Dashboard** built from the three reports |

## How it works

1. A user creates a case. If *Assign using active assignment rule* is ticked, the case goes to the **IT Helpdesk** queue.
2. If Priority is **High** and the case is still open after 30 minutes, the escalation rule fires.
3. The case is flagged as escalated (red triangle in list views), reassigned to the escalation owner, and an email notification is sent.
4. Escalated and open cases appear in the reports and on the dashboard.

## Testing

| Test | Setup | Expected | Result |
|---|---|---|---|
| Priority default | Create a case without touching Priority | Priority = Medium | Pass |
| Validation rule | Clear Priority and save | Error shown under Priority | Pass |
| Closed status | Close a case | Status = Closed | Pass |
| Medium priority | Create a Medium case, wait 30+ min | Does **not** escalate | Pass |
| Escalation | High-priority case, wait 30+ min | Red triangle, escalation email | Pass |
| Reassignment | High-priority case starting in the IT Helpdesk queue | Owner changes to the escalation owner after ~30-50 min | Pass |

Escalation checks run periodically, so reassignment can happen a little after the 30-minute mark.

## Known limitations

- The wording of the escalation email still shows the older default text even though the custom template (`Case Escalation Notification`) is configured. Escalation, reassignment and email delivery all work; only the message text differs.
- The test org is a Developer Edition org with a single user, so the same user is both the creator and the escalation owner. Reassignment was verified by starting cases in the queue.

## Screenshots

Add images to a `screenshots/` folder and reference them here:

- `case-form.png`: new case form with Priority default
- ![Case form](screenshots/case-form.png)
- `validation-error.png`: validation rule error
- ![Case form](screenshots/validation-error.png)
- `queue.png`: IT Helpdesk queue (supports Case)
- ![Case form](screenshots/queue.png)
- `case-assignment-rule.png`: IT Helpdesk Routing rule (active)
- ![Case form](screenshots/case-assignment-rule.png)
- `escalation-rule.png`: escalation rule entry and action
- ![Case form](screenshots/escalation-rule.png)
- `escalated-cases.png`: case list showing escalated cases and new owner
- ![Case form](screenshots/escalated-cases.png)
- `escalation-email.png`: escalation email
- ![Case form](screenshots/escalation-email.png)
- `reports.png`: the three reports
- ![Case form](screenshots/reports.png)
- `dashboards.png`: IT Helpdesk Dashboard
- ![Case form](screenshots/dashboards.png)

## Tech

Salesforce Developer Edition · Case object · Validation rules · Queues · Assignment rules · Escalation rules · Classic email templates · Reports and dashboards

## Author

Vindhya Akula
