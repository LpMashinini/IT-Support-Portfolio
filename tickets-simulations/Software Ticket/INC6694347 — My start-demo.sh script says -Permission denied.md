# INC6694347 -- Ubuntu Script Permission Denied Error

## Ticket Information

| Field | Details |
|---------|---------|
| Ticket ID | INC6694347 |
| Priority | P4 -- Low |
| Status | Completed |
| Service | Linux Workstation |
| Category | Software -- Ubuntu Workstation |
| Assignment Group | Service Desk Tier 1 |
| Resolution Code | Solved (Permanently) |
| Exercise Type | Simulated IT Support Exercise |

## Request Summary

A user reported that the **start-demo.sh** script used to launch a demo environment would no longer run. When attempting to execute the script, Ubuntu returned a **"Permission denied"** error. The issue occurred after the user copied a fresh version of the script from an email attachment.

## User Details

| Field | Details |
|---------|---------|
| Employee Name | Noah Williams |
| Role | Sales Operations Specialist |
| Department | Sales |
| Device Hostname | nl-ubu-lt-114 |
| Asset Tag | NL-LT-0114 |
| Model | Lenovo ThinkPad T14 Gen 4 |
| Issue | Shell script could not be executed |
| Affected File | start-demo.sh |

## Work Performed

1. Initiated a remote session to the Ubuntu workstation.
2. Opened a terminal window.
3. Reviewed the permissions assigned to **start-demo.sh**.
4. Determined that the script did not have execute permissions.
5. Verified the issue by attempting to run the script and observing the permission error.
6. Updated the file permissions using:
   ```bash
   sudo chmod 775 start-demo.sh
   ```
7. Confirmed that execute permissions were successfully applied.
8. Ran the script to verify functionality.
9. Asked the user to test the script.
10. Confirmed that the script executed successfully.

## Resolution Notes

Issue: User was unable to run the **start-demo.sh** script and received a **"Permission denied"** error.

Cause: The file did not have execute permissions assigned, preventing Ubuntu from running the script.

Fix: Remoted into the user's workstation, opened a terminal, checked the script permissions, identified that execute permissions were missing, and applied the correct permissions using:

```bash
sudo chmod 775 start-demo.sh
```

Confirmed: Verified that the script could be executed successfully after the permission change. The user confirmed that the demo environment launched correctly.

The incident was marked as completed with the resolution code **Solved (Permanently)**.

## Skills Practised

- Ubuntu administration
- Linux file permissions management
- Command-line troubleshooting
- Shell script execution
- Using chmod to modify permissions
- Remote Linux support
- User verification and testing
- Service Desk ticket documentation

## Learning Notes

This exercise provided practice with troubleshooting Linux file permission issues. It reinforced the importance of checking execute permissions whenever a script returns a **"Permission denied"** error. Files copied from email attachments or external sources may lose executable permissions, requiring them to be manually restored before the script can run successfully.