# INC0012865 -- Incorrect Time Zone Causing Meeting Scheduling Issues

## Ticket Information

| Field | Details |
|---------|---------|
| Ticket ID | INC0012865 |
| Priority | High |
| Status | Resolved |
| Service | Windows Workstation |
| Category | Date and Time Configuration |
| Assignment Group | Service Desk Tier 1 |
| Resolution Code | Solved (Permanently) |
| Exercise Type | Simulated IT Support Exercise |

## Request Summary

A Sales employee reported that the clock on their computer was displaying the wrong time zone and inaccurate time. As a result, meetings in Company Chat appeared at incorrect times, leading to missed meetings and inaccurate file timestamps.

## User Details

| Field | Details |
|---------|---------|
| Employee Name | Kevin Park |
| Department | Sales |
| Location | Floor 2 |
| Contact | x5580 |
| Issue | Incorrect time zone and system clock |
| Business Impact | Missed meetings and incorrect file timestamps |

## Work Performed

1. Connected to the user's workstation through Remote Desktop.
2. Opened **Settings → Time & Language**.
3. Reviewed the current date, time, and time zone settings.
4. Identified that the system was configured for the Eastern Time Zone instead of Central Time.
5. Changed the time zone to the correct Central Time setting.
6. Selected **Sync Clock Now** to synchronize the system time.
7. Verified that both the displayed time and time zone were correct.
8. Asked the user to confirm that meeting times were displaying correctly.

## Resolution Notes

Issue: The user's computer displayed the wrong time zone and inaccurate time, causing meetings to appear at incorrect times and affecting file timestamps.

Cause: The workstation was configured to use the Eastern Time Zone instead of the user's local Central Time Zone.

Fix: Remoted into the user's workstation, opened **Time & Language** settings, changed the time zone to Central Time, and synchronized the system clock using the **Sync Clock Now** option.

Confirmed: Verified that the correct time zone and current time were displayed. The user confirmed that meeting times were now appearing correctly.

The incident was marked as resolved with the resolution code **Solved (Permanently)**.

## Skills Practised

- Remote desktop support
- Windows date and time configuration
- Time zone troubleshooting
- System clock synchronization
- Diagnosing calendar and scheduling issues
- User verification and testing
- Service Desk ticket documentation

## Learning Notes

This exercise reinforced the importance of checking both the time zone and system clock when users report scheduling problems. An incorrect time zone can cause missed meetings, inaccurate reminders, and incorrect file timestamps even when the computer appears otherwise functional. Synchronizing the clock after correcting the time zone ensures the system is aligned with the proper regional time source.