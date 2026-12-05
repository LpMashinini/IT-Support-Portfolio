# INC8000855 -- ScanDesk Acquisition Driver Installation

## Ticket Information

| Field | Details |
|---------|---------|
| Ticket ID | INC8000855 |
| Priority | P4 -- Low |
| Status | Completed |
| Service | Office Equipment |
| Category | Hardware -- Scanner |
| Assignment Group | Service Desk Tier 1 |
| Resolution Code | Solved (Permanently) |
| Exercise Type | Simulated IT Support Exercise |

## Request Summary

A user reported that ScanDesk was unable to perform scanning operations because it continually requested an acquisition driver. The issue prevented the user from using the scanner for daily work tasks.

## User Details

| Field | Details |
|---------|---------|
| Employee Name | Grace Kim |
| Role | Executive Assistant |
| Department | Operations |
| Device Hostname | NL-LPT-0624 |
| Asset Tag | NL-L0624 |
| Model | HelixPrint EliteNote 1040 G11 |
| Issue | ScanDesk requesting acquisition driver before scanning |

## Work Performed

1. Initiated a remote session to the user's workstation.
2. Opened the ScanDesk application.
3. Verified the error requesting an acquisition driver.
4. Navigated to the **Workstation** tab within ScanDesk.
5. Opened the driver installation section.
6. Installed the required acquisition driver.
7. Allowed the installation process to complete.
8. Reopened the scanning function.
9. Verified that ScanDesk could access the scanner successfully.
10. Confirmed scanning functionality was restored.

## Resolution Notes

Issue: User was unable to scan documents because ScanDesk reported that an acquisition driver was required.

Cause: The required acquisition driver was not installed within ScanDesk, preventing communication with the scanner.

Fix: Remoted into the user's workstation, opened ScanDesk, navigated to the **Workstation** tab, accessed **Driver Installation**, and installed the required acquisition driver.

Confirmed: Verified that ScanDesk could successfully access the scanner and perform scanning operations after the driver installation.

The incident was marked as completed with the resolution code **Solved (Permanently)**.

## Skills Practised

- Remote desktop support
- Scanner troubleshooting
- Driver installation and configuration
- Application configuration management
- Hardware and software integration
- End-user support
- Service Desk ticket documentation

## Learning Notes

This exercise provided practice with troubleshooting scanner applications and resolving missing driver issues. It reinforced the importance of verifying that required acquisition or device drivers are installed before investigating hardware faults. Many scanning-related problems can be resolved by ensuring the application has the necessary drivers to communicate with the scanner hardware.