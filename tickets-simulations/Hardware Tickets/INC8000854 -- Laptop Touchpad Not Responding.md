# INC8000854 -- Laptop Touchpad Not Responding

## Ticket Information

| Field | Details |
|---------|---------|
| Ticket ID | INC8000854 |
| Priority | P4 -- Low |
| Status | Completed |
| Service | Corporate IT |
| Category | Hardware -- Peripherals |
| Assignment Group | Service Desk Tier 1 |
| Resolution Code | Solved (Permanently) |
| Exercise Type | Simulated IT Support Exercise |

## Request Summary

A Finance employee reported that the laptop touchpad was no longer moving the mouse pointer. A USB mouse continued to function normally, indicating that the issue was isolated to the touchpad device.

## User Details

| Field | Details |
|---------|---------|
| Employee Name | Ravi Patel |
| Role | Business Intelligence Analyst |
| Department | Finance |
| Device Hostname | NL-LPT-0633 |
| Asset Tag | NL-L0633 |
| Model | Deltatek Precision 3591 |
| Issue | Laptop touchpad not moving pointer |
| Alternative Input | USB mouse functioning normally |

## Work Performed

1. Initiated a remote session to the user's laptop.
2. Opened Device Manager.
3. Expanded the **Human Interface Devices** category.
4. Located the touchpad device.
5. Identified that the touchpad was disabled.
6. Right-clicked the touchpad device and selected **Enable Device**.
7. Verified that the touchpad became active.
8. Tested pointer movement functionality.
9. Confirmed with the user that the touchpad was working correctly.

## Resolution Notes

Issue: The laptop touchpad was not responding and could not move the mouse pointer.

Cause: The touchpad device had been disabled in Device Manager.

Fix: Remoted into the user's computer, opened Device Manager, navigated to **Human Interface Devices**, located the touchpad device, and selected **Enable Device** to restore functionality.

Confirmed: Tested the touchpad and verified with the user that pointer movement was working normally.

The incident was marked as completed with the resolution code **Solved (Permanently)**.

## Skills Practised

- Remote desktop support
- Device Manager administration
- Troubleshooting laptop peripherals
- Managing Human Interface Devices (HID)
- Enabling disabled hardware devices
- Verifying hardware functionality
- User confirmation and testing
- Service Desk ticket documentation
