# INC8687757 -- Automatic Email Replies Still Enabled After Return from Leave

## Ticket Information

| Field | Details |
|---------|---------|
| Ticket ID | INC8687757 |
| Priority | P4 -- Low |
| Status | Completed |
| Service | NorthMail |
| Category | Software -- Email |
| Assignment Group | Service Desk Tier 1 |
| Resolution Code | Solved (Permanently) |
| Exercise Type | Simulated IT Support Exercise |

## Request Summary

A user reported that automatic out-of-office replies were still being sent to anyone who emailed them, despite having returned to work more than a week earlier. The issue was causing confusion for suppliers and other contacts who believed the user was still away.

## User Details

| Field | Details |
|---------|---------|
| Employee Name | Devon Park |
| Role | Warehouse Supervisor |
| Department | Operations |
| Device Hostname | NL-TAB-0221 |
| Asset Tag | NL-D0221 |
| Model | StripeMark ET80 Rugged 2-in-1 |
| Issue | Automatic replies still being sent after returning from leave |

## Work Performed

1. Initiated a remote session to the user's device.
2. Opened the NorthMail email client.
3. Navigated to **File**.
4. Opened the **Automatic Replies** settings.
5. Reviewed the current configuration.
6. Determined that automatic replies were still enabled.
7. Selected **Do Not Send Automatic Replies**.
8. Applied the changes and closed the settings window.
9. Asked the user to verify that the automatic replies banner had disappeared.
10. Confirmed with the user that automatic replies were no longer active.

## Resolution Notes

Issue: Everyone emailing the user continued to receive an automatic out-of-office reply stating that the user was away until the 12th, despite having returned to work over a week earlier.

Cause: Automatic Replies remained enabled in the user's NorthMail mailbox after the user's return from leave.

Fix: Remoted into the user's device, opened NorthMail, navigated to **File → Automatic Replies**, selected **Do Not Send Automatic Replies**, and saved the changes.

Confirmed: The user verified that the Automatic Replies banner had cleared and confirmed that the out-of-office message was no longer active.

The incident was marked as completed with the resolution code **Solved (Permanently)**.

## Skills Practised

- Remote desktop support
- Email client administration
- Managing automatic replies and out-of-office settings
- Troubleshooting mailbox configuration issues
- User verification and testing
- Service Desk ticket documentation

## Learning Notes

This exercise provided practice with managing automatic reply settings in an email client. It reinforced the importance of checking mailbox configuration when users report unexpected automated responses. Disabling outdated out-of-office messages helps prevent communication delays and confusion for customers, suppliers, and internal staff.