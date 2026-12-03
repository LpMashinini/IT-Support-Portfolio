# INC6646833 -- GIMP Installation on Ubuntu Workstation

## Ticket Information

| Field | Details |
|---------|---------|
| Ticket ID | INC6646833 |
| Priority | P4 -- Low |
| Status | Completed |
| Service | Linux Workstation |
| Category | Software -- Ubuntu Workstation |
| Assignment Group | Service Desk Tier 1 |
| Resolution Code | Solved (Permanently) |
| Exercise Type | Simulated IT Support Exercise |

## Request Summary

A user requested the installation of **GIMP** on their Ubuntu laptop to edit screenshots for documentation purposes. The user had manager approval but was unable to install the software because administrative privileges were required.

## User Details

| Field | Details |
|---------|---------|
| Employee Name | Devon Park |
| Role | Warehouse Supervisor |
| Department | Operations |
| Device Hostname | nl-ubu-lt-108 |
| Asset Tag | NL-LT-0108 |
| Model | Lenovo ThinkPad T14 Gen 4 |
| Requested Software | GIMP |
| Issue | Unable to install software due to lack of permissions |

## Work Performed

1. Initiated a remote session to the Ubuntu workstation.
2. Opened the terminal.
3. Verified the application status using the command:
   ```bash
   dpkg-query -W gimp
   ```
4. Confirmed that GIMP was not installed.
5. Installed GIMP using administrative privileges with the command:
   ```bash
   sudo apt install gimp
   ```
6. Allowed the installation process to complete successfully.
7. Verified that GIMP was available on the workstation.
8. Asked the user to launch the application.
9. Confirmed that the user was able to access and use GIMP.
10. Closed the incident after successful verification.

## Resolution Notes

Issue: User required the GIMP image editor on their Ubuntu laptop but was unable to install it because administrative permissions were required.

Cause: Software installation on the Ubuntu workstation required elevated privileges that were not available to the user.

Fix: Remoted into the user's workstation, opened a terminal, verified the application's installation status using `dpkg-query -W gimp`, and installed GIMP using `sudo apt install gimp`.

Confirmed: The installation completed successfully. The user confirmed that GIMP was accessible and functioning as expected.

The incident was marked as completed with the resolution code **Solved (Permanently)**.

## Skills Practised

- Ubuntu administration
- Remote Linux support
- Terminal-based software installation
- Using package management tools
- Verifying application installation status
- Installing software with elevated privileges
- User verification and testing
- Service Desk ticket documentation

## Learning Notes

This exercise provided practice with software deployment on Ubuntu systems using command-line tools. It reinforced the importance of validating whether software is already installed before making changes and demonstrated how administrative privileges are used to install approved applications. Verifying functionality with the user after installation helps ensure a successful resolution and improves user satisfaction.