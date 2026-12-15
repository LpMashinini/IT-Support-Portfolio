# INC8000951 -- ScanDesk Unable to Locate Network Scanner

## Ticket Information

| Field | Details |
|---------|---------|
| Ticket ID | INC8000951 |
| Priority | P4 -- Low |
| Status | Completed |
| Service | Office Equipment |
| Category | Hardware -- Scanner |
| Assignment Group | Service Desk Tier 1 |
| Resolution Code | Solved (Permanently) |
| Exercise Type | Simulated IT Support Exercise |

## Request Summary

A user reported that ScanDesk was unable to locate the network scanner and displayed an error indicating that the scanner address or Ethernet connection should be checked. Other nearby users were successfully using the same scanner, indicating that the issue was isolated to the user's workstation.

## User Details

| Field | Details |
|---------|---------|
| Employee Name | Zoe Martin |
| Role | Communications Specialist |
| Department | Marketing |
| Device Hostname | NL-LPT-0630 |
| Asset Tag | NL-L0630 |
| Model | HelixPrint EliteNote 840 G11 |
| Issue | ScanDesk unable to locate scanner |
| Error Message | "Check Ethernet and the scanner address in Source settings" |

## Work Performed

1. Initiated a remote session to the user's workstation.
2. Opened the ScanDesk Capture application.
3. Verified the scanner connection error.
4. Navigated to the **Workstation Tools** section.
5. Opened **Scanner Selection**.
6. Selected **Find Scanner** to search for available devices.
7. Located the network scanner successfully.
8. Selected the discovered scanner as the active source.
9. Clicked **Save Source** to update the scanner configuration.
10. Performed a test scan.
11. Confirmed successful communication between ScanDesk and the scanner.

## Resolution Notes

Issue: User was unable to scan documents because ScanDesk could not locate the network scanner and displayed a source configuration error.

Cause: The scanner source configuration on the workstation was incorrect or missing, preventing ScanDesk from locating the scanner.

Fix: Remoted into the user's workstation, opened ScanDesk Capture, navigated to **Workstation Tools → Scanner Selection**, selected **Find Scanner**, located the scanner, and saved the correct scanner source configuration.

Confirmed: The user tested the scanner and confirmed that ScanDesk could successfully locate the scanner and perform scanning operations.

The incident was marked as completed with the resolution code **Solved (Permanently)**.

## Skills Practised

- Remote desktop support
- Scanner troubleshooting
- ScanDesk configuration management
- Network scanner discovery
- Scanner source configuration
- End-user support
- Functional testing and verification
- Service Desk ticket documentation

## Learning Notes

This exercise provided practice with troubleshooting network scanner connectivity issues at the workstation level. It reinforced the importance of determining whether an issue affects a single user or multiple users before troubleshooting. Since other employees could use the same scanner successfully, the problem was isolated to the workstation's ScanDesk configuration. Reconfiguring the scanner source restored connectivity without requiring changes to the scanner itself.