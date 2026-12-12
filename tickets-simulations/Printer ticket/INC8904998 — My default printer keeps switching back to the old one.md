# INC8904998 -- Default Printer Reverting to Old Printer

## Ticket Information

| Field | Details |
|---------|---------|
| Ticket ID | INC8904998 |
| Priority | P4 -- Low |
| Status | Completed |
| Service | Windows Workstation |
| Category | Hardware -- Printing |
| Assignment Group | Service Desk Tier 1 |
| Resolution Code | Solved (Permanently) |
| Exercise Type | Simulated IT Support Exercise |

## Request Summary

A user reported that their newly installed **C5540** printer was repeatedly losing default printer status. After sending label print jobs to an older printer, Windows would switch the default printer back to the old device, causing subsequent print jobs to be sent to the wrong printer.

## User Details

| Field | Details |
|---------|---------|
| Employee Name | Jordan Reyes |
| Role | Account Executive |
| Department | Sales |
| Device Hostname | NL-LPT-0447 |
| Asset Tag | NL-L0447 |
| Model | Lenova ThinkPro T14 Gen 4 |
| Issue | Default printer repeatedly switching to older printer |
| Preferred Printer | C5540 |
| Legacy Printer Use | Label printing only |

## Work Performed

1. Initiated a remote session to the user's workstation.
2. Opened **Printers & Scanners** settings.
3. Reviewed the current default printer configuration.
4. Confirmed that the older printer had become the active default printer.
5. Identified that Windows was automatically selecting the last-used printer as the default.
6. Disabled automatic default printer management.
7. Set the **C5540** printer as the default printer.
8. Verified the change was applied successfully.
9. Asked the user to test printer functionality.
10. Confirmed that the C5540 remained the default printer after testing.

## Resolution Notes

Issue: The user's laptop continued to switch the default printer back to an older printer after print jobs were sent to that device.

Cause: Windows was automatically assigning the previously used printer as the default printer, causing the old printer to override the preferred C5540 printer.

Fix: Remoted into the user's workstation, opened **Printers & Scanners**, disabled automatic default printer management, removed the old printer as the default printer, and configured the **C5540** as the default printer.

Confirmed: The user verified that the C5540 was now the default printer and that print jobs were being directed to the correct device.

The incident was marked as completed with the resolution code **Solved (Permanently)**.

## Skills Practised

- Remote desktop support
- Windows printer administration
- Managing default printer settings
- Troubleshooting printing issues
- Windows device configuration
- End-user support
- User verification and testing
- Service Desk ticket documentation

## Learning Notes

This exercise provided practice with troubleshooting default printer configuration issues in Windows. It reinforced the importance of checking whether Windows is configured to automatically manage the default printer, as this setting can cause the last-used printer to become the default device. Disabling automatic management and assigning the correct default printer helps prevent recurring printing issues and improves user productivity.