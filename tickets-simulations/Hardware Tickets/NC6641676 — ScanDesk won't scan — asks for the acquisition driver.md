# INC6641676 -- ScanDesk Acquisition Driver Installation

## Ticket Information

| Field | Details |
|---------|---------|
| Ticket ID | INC6641676 |
| Priority | P4 -- Low |
| Status | Completed |
| Service | Office Equipment |
| Category | Hardware -- Scanner |
| Assignment Group | Service Desk Tier 1 |
| Resolution Code | Solved (Permanently) |
| Exercise Type | Simulated IT Support Exercise |

## Request Summary

A Sales employee reported that ScanDesk could no longer perform scanning operations and displayed a message indicating that the acquisition driver was not installed. The issue began after IT work had been performed on the user's workstation while troubleshooting a label printer.

## User Details

| Field | Details |
|---------|---------|
| Employee Name | Noah Williams |
| Role | Sales Operations Specialist |
| Department | Sales |
| Device Hostname | NL-LPT-0621 |
| Asset Tag | NL-L0621 |
| Model | Lenova ThinkPro T14 Gen 5 |
| Issue | ScanDesk requesting acquisition driver before scanning |

## Work Performed

1. Initiated a remote session to the user's workstation.
2. Opened the ScanDesk application.
3. Verified the acquisition driver error message.
4. Navigated to the **Workstation Tools** tab.
5. Opened the **Driver Installation** section.
6. Confirmed that the acquisition driver was not installed.
7. Installed the required acquisition driver.
8. Allowed the installation process to complete successfully.
9. Tested communication between ScanDesk and the scanner.
10. Performed a test scan to verify functionality.

## Resolution Notes

Issue: User was unable to scan documents because ScanDesk reported that an acquisition driver was required.

Cause: The required ScanDesk acquisition driver was not installed, preventing communication between the application and the scanner.

Fix: Remoted into the user's workstation, opened ScanDesk, navigated to the **Workstation Tools** tab, accessed **Driver Installation**, and installed the required acquisition driver.

Confirmed: Verified that ScanDesk could successfully communicate with the scanner and perform scanning operations after the driver installation was completed.

The incident was marked as completed with the resolution code **Solved (Permanently)**.

## Skills Practised

- Remote desktop support
- Scanner troubleshooting
- Driver installation and configuration
- Application configuration management
- Hardware and software integration
- End-user support
- Functional testing and verification
- Service Desk ticket documentation

## Learning Notes

This exercise provided practice with resolving scanner connectivity issues caused by missing software components. It reinforced the importance of checking application-specific drivers when scanner hardware appears functional but cannot be accessed by scanning software. Installing the correct acquisition driver restored communication between ScanDesk and the scanner, allowing normal scanning operations to resume.