# INC6630995 -- Remmina Installation on Ubuntu Workstation

## Ticket Information

| Field | Details |
|---------|---------|
| Ticket ID | INC6630995 |
| Priority | P4 -- Low |
| Status | Completed |
| Service | Linux Workstation |
| Category | Software -- Ubuntu Workstation |
| Assignment Group | Service Desk Tier 1 |
| Resolution Code | Solved (Permanently) |
| Exercise Type | Simulated IT Support Exercise |

## Request Summary

A user requested the installation of **Remmina**, a remote connection application, on their Ubuntu laptop to connect to lab machines. The request had management approval; however, the user was unable to install the software because administrator privileges were required.

## User Details

| Field | Details |
|---------|---------|
| Employee Name | Maya Chen |
| Role | Marketing Coordinator |
| Department | Marketing |
| Device Hostname | nl-ubu-lt-106 |
| Asset Tag | NL-LT-0106 |
| Model | Lenovo ThinkPad T14 Gen 4 |
| Requested Software | Remmina |
| Issue | Unable to install software due to insufficient permissions |

## Work Performed

1. Initiated a remote session to the Ubuntu workstation.
2. Opened a terminal session.
3. Verified the installation status of Remmina using:
   ```bash
   dpkg-query -W remmina
   ```
4. Confirmed that Remmina was not installed on the system.
5. Installed Remmina using administrative privileges:
   ```bash
   sudo apt install remmina
   ```
6. Allowed the installation process to complete successfully.
7. Verified that Remmina had been installed correctly.
8. Launched the application to confirm functionality.
9. Asked the user to verify access to the application.
10. Confirmed that the user was able to open and use Remmina successfully.

## Resolution Notes

Issue: User required the Remmina remote connection application on an Ubuntu laptop to connect to lab machines.

Cause: Software installation on Ubuntu workstations requires administrative privileges that were not available to the user.

Fix: Remoted into the user's workstation, opened a terminal, verified the application's installation status using `dpkg-query -W remmina`, and installed Remmina using `sudo apt install remmina`.

Confirmed: Verified that Remmina was installed successfully and the user confirmed they could access and use the application.

The incident was marked as completed with the resolution code **Solved (Permanently)**.

## Skills Practised

- Ubuntu administration
- Remote Linux support
- Terminal-based software installation
- Package management using APT
- Verifying application installation status
- Installing approved software with elevated privileges
- User verification and testing
- Service Desk ticket documentation

## Learning Notes

This exercise provided practice with installing approved software on Ubuntu workstations using command-line tools. It reinforced the importance of validating software presence prior to installation, using administrative privileges appropriately, and confirming application functionality with the user before closing the incident. These steps help ensure a successful software deployment and positive end-user experience.