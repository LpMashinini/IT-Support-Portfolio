
# INC-25052: Laptop Cannot Access Internal Systems After Business Trip

## Ticket Information
- Ticket ID: INC-25052
- Category: Network Connectivity
- Device: Company Laptop
- User: Training Department Employee
- Priority: High
- Status: Resolved
- Environment: Windows 11
- Type: Simulated IT Support Exercise

## Problem Description
The employee returned from a business trip and
could not access the company's internal systems.

The employee needed to access the attendance
system before 10:00.

## Initial Investigation
- Inspected the Windows network icon.
- Identified that Airplane Mode was enabled.
- Investigated the available wireless networks.

## Root Cause
Airplane Mode had remained enabled after the
business trip.

After disabling it, the laptop automatically
connected to CORP-Guest, which provides internet
access but does not allow access to internal
company systems.

## Troubleshooting and Resolution
1. Disabled Airplane Mode.
2. Identified the automatically connected
   CORP-Guest network.
3. Connected the laptop to CORP-WiFi using
   the employee's authorised work account.
4. Removed CORP-Guest from saved networks
   to prevent automatic reconnection.

## Confirmation
The employee successfully opened the
attendance system and confirmed that it worked.

The employee was also shown how to disable
Airplane Mode.

## Skills Demonstrated
- Windows 11 troubleshooting
- Wi-Fi configuration
- Network troubleshooting
- Corporate and guest network awareness
- User support
- Technical documentation

## Simulator Results
- Score: 95/100
- XP Earned: 48
- Hints Used: 0
- Time Taken: 06:02

## Lessons Learned
Always inspect the network icon before
performing advanced troubleshooting.

Check saved wireless networks because a laptop
may automatically connect to a network that
does not provide access to internal resources.
