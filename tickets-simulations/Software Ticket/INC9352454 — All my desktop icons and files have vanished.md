# INC9352454 -- Desktop Icons Hidden After Windows Settings Change

## Ticket Information

| Field | Details |
|---------|---------|
| Ticket ID | INC9352454 |
| Priority | P4 -- Low |
| Status | Completed |
| Service | Windows Workstation |
| Category | Software -- Windows Settings |
| Assignment Group | Service Desk Tier 1 |
| Resolution Code | Solved (Permanently) |
| Exercise Type | Simulated IT Support Exercise |

## Request Summary

A user reported that all desktop icons, shortcuts, and files had suddenly disappeared. The desktop background remained visible, leading the user to believe that important work files may have been deleted. The issue occurred after the user had been modifying desktop settings.

## User Details

| Field | Details |
|---------|---------|
| Employee Name | Tyler Brooks |
| Role | Facilities Coordinator |
| Department | Facilities |
| Device Hostname | NL-LPT-0410 |
| Asset Tag | NL-L0410 |
| Model | HelixPrint ProNote 450 |
| Issue | Desktop icons and files no longer visible |

## Work Performed

1. Initiated a remote session to the user's workstation.
2. Confirmed that the desktop wallpaper was visible but all desktop icons were missing.
3. Verified that files had not been deleted.
4. Right-clicked on an empty area of the desktop.
5. Navigated to **View**.
6. Identified that **Show Desktop Icons** had been disabled.
7. Re-enabled **Show Desktop Icons**.
8. Confirmed that all desktop shortcuts and files immediately reappeared.
9. Asked the user to verify that all expected items were present.
10. Confirmed successful restoration of access to the user's desktop resources.

## Resolution Notes

Issue: The user reported that all desktop icons, shortcuts, and files had disappeared from the desktop.

Cause: The **Show Desktop Icons** setting had been disabled, hiding all desktop items from view. No files or data had been deleted.

Fix: Remoted into the user's workstation, right-clicked on the desktop, navigated to **View**, and enabled **Show Desktop Icons**.

Confirmed: All desktop icons and files reappeared immediately. The user verified that their shortcuts and work documents were restored and accessible.

The incident was marked as completed with the resolution code **Solved (Permanently)**.

## Skills Practised

- Remote desktop support
- Windows desktop troubleshooting
- Managing Windows display settings
- Diagnosing user interface issues
- Verifying user data integrity
- End-user support and reassurance
- Service Desk ticket documentation

## Learning Notes

This exercise reinforced the importance of checking Windows desktop view settings before assuming data loss. When users report that desktop files have disappeared but the desktop background remains visible, a hidden icon setting is often the cause rather than accidental deletion. Verifying the existence of files and restoring the correct view setting can quickly resolve user concerns and prevent unnecessary recovery efforts.