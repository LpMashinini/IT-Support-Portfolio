# INC9101362 -- Runaway Process Causing Severe Performance Issues

## Ticket Information

| Field | Details |
|---------|---------|
| Ticket ID | INC9101362 |
| Priority | P3 -- Moderate |
| Status | Completed |
| Service | Windows Workstation |
| Category | Hardware -- Performance |
| Assignment Group | Service Desk Tier 1 |
| Resolution Code | Solved (Permanently) |
| Exercise Type | Simulated IT Support Exercise |

## Request Summary

A user reported that their laptop had become extremely slow and unresponsive. Applications were freezing, and normal work tasks could not be completed due to poor system performance.

## User Details

| Field | Details |
|---------|---------|
| Employee Name | Aisha Banks |
| Role | Customer Success Manager |
| Department | Customer Success |
| Device Hostname | NL-LPT-0520 |
| Asset Tag | NL-L0520 |
| Model | Orchard OrchardBook Pro 14 (Boot Camp Windows) |
| Issue | Severe system slowness and freezing |

## Work Performed

1. Initiated a remote session to the user's workstation.
2. Opened Task Manager.
3. Reviewed current system performance statistics.
4. Sorted running processes by CPU utilization.
5. Identified a background process consuming the majority of available CPU resources.
6. Confirmed the high CPU usage was impacting overall system performance.
7. Ended the problematic process.
8. Monitored system performance to verify CPU utilization returned to normal levels.
9. Asked the user to test the workstation.
10. Confirmed that the system was responding normally and no longer freezing.

## Resolution Notes

Issue: The user's laptop was running extremely slowly and frequently freezing.

Cause: A background process was consuming excessive CPU resources, resulting in degraded system performance and application responsiveness.

Fix: Remoted into the user's workstation, opened Task Manager, sorted processes by CPU usage, identified the runaway process, and ended the task.

Confirmed: The user tested the workstation and confirmed that the system was responsive and functioning normally after the process was terminated.

The incident was marked as completed with the resolution code **Solved (Permanently)**.

## Skills Practised

- Remote desktop support
- Windows performance troubleshooting
- Task Manager administration
- Identifying high CPU utilization
- Managing runaway processes
- System performance monitoring
- User verification and testing
- Service Desk ticket documentation

## Learning Notes

This exercise provided practice with diagnosing workstation performance issues caused by excessive resource consumption. It reinforced the importance of reviewing Task Manager metrics before performing more invasive troubleshooting. Identifying and terminating runaway processes can often restore normal performance quickly and minimize downtime for the user.