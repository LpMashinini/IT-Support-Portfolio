# INC6640047 -- Frozen Preview Renderer Process Termination

## Ticket Information

| Field | Details |
|---------|---------|
| Ticket ID | INC6640047 |
| Priority | P4 -- Low |
| Status | Completed |
| Service | Windows Workstation |
| Category | Software -- Processes |
| Assignment Group | Service Desk Tier 1 |
| Resolution Code | Solved (Permanently) |
| Exercise Type | Simulated IT Support Exercise |

## Request Summary

A user reported that the preview renderer had frozen after cancelling a test render. The workstation's fan was running at high speed, indicating excessive system resource usage.

The user confirmed that their editing work had been saved and requested that only the frozen preview process be stopped, leaving the editor and desktop applications running.

## User Details

| Field | Details |
|---------|---------|
| Employee Name | Tyler Brooks |
| Role | Facilities Coordinator |
| Department | Facilities |
| Device Hostname | NL-LPT-0410 |
| Asset Tag | NL-L0410 |
| Model | HelixPrint ProNote 450 |
| Issue | Frozen preview renderer process |
| Affected Process | PreviewRender.exe |

## Work Performed

1. Initiated a remote session to the user's workstation.
2. Opened Command Prompt.
3. Checked whether the preview renderer process was running using:

   ```cmd
   tasklist /FI "IMAGENAME eq PreviewRender.exe"
   ```

4. Identified the frozen process and its Process ID (PID).
5. Terminated the unresponsive process using:

   ```cmd
   taskkill /PID 4672 /F
   ```

6. Verified that the process had been terminated using:

   ```cmd
   tasklist /FI "IMAGENAME eq PreviewRender.exe"
   ```

7. Confirmed that the preview renderer was no longer running.
8. Ensured that the editor and desktop remained open.
9. Asked the user to verify that the workstation was responsive.
10. Confirmed that the freezing issue was resolved.

## Resolution Notes

**Issue:** The user's preview renderer became unresponsive after cancelling a test render, causing the workstation to freeze.

**Cause:** The PreviewRender.exe process remained running in the background after the render was cancelled.

**Fix:** Remoted into the user's workstation, opened Command Prompt, and identified the running process using:

```cmd
tasklist /FI "IMAGENAME eq PreviewRender.exe"
```

Located the affected process with PID 4672 and forcefully terminated it using:

```cmd
taskkill /PID 4672 /F
```

Verified that the process was no longer running by executing:

```cmd
tasklist /FI "IMAGENAME eq PreviewRender.exe"
```

**Confirmed:** The user confirmed that the workstation was responsive and no longer freezing. The editor and desktop remained open without requiring a system restart.

The incident was marked as completed with the resolution code **Solved (Permanently)**.

## Skills Practised

- Remote desktop support
- Windows process management
- Command Prompt administration
- Using tasklist to identify running processes
- Identifying processes using Process IDs (PIDs)
- Terminating unresponsive processes using taskkill
- Troubleshooting workstation performance issues
- Verifying process termination
- Service Desk ticket documentation

## Learning Notes

This exercise provided practice with diagnosing and resolving unresponsive Windows processes using Command Prompt.

It reinforced the importance of identifying the specific process responsible for system performance issues rather than restarting the entire workstation.

Using `tasklist` to identify the affected process and `taskkill` to terminate it allowed the frozen preview renderer to be stopped without interrupting other applications.

The exercise also highlighted the importance of confirming that the correct process has been terminated and verifying with the user that normal workstation functionality has been restored.