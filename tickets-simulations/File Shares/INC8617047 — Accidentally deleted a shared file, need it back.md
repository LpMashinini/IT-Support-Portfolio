# INC8617047 -- Accidental File Deletion Recovery

## Ticket Information

| Field | Details |
|---------|---------|
| Ticket ID | INC8617047 |
| Priority | P3 -- Moderate |
| Status | Completed |
| Service | Windows Workstation |
| Category | Software -- File Explorer |
| Assignment Group | Service Desk Tier 1 |
| Resolution Code | Solved (Permanently) |
| Exercise Type | Simulated IT Support Exercise |

## Request Summary

An Operations employee reported accidentally deleting an important shared spreadsheet while organizing files in their Documents folder. The file was actively used by the team, and the user requested recovery of the specific file without affecting any other intentionally deleted items.

## User Details

| Field | Details |
|---------|---------|
| Employee Name | Elena Volkov |
| Role | Operations Analyst |
| Department | Operations |
| Device Hostname | NL-DSK-0308 |
| Asset Tag | NL-D0308 |
| Model | Deltatek OptiDesk 7020 |
| Issue | Accidental deletion of a shared spreadsheet |
| Affected File | Team Budget FY26.xlsx |

## Work Performed

1. Initiated a remote session to the user's workstation.
2. Confirmed the name of the deleted file.
3. Opened the Recycle Bin.
4. Searched for **Team Budget FY26.xlsx**.
5. Located the deleted file.
6. Selected the file and chose **Restore**.
7. Verified that the file was returned to its original location.
8. Ensured that no other deleted files were restored.
9. Asked the user to open the file and confirm the contents.
10. Confirmed that the correct file had been restored successfully.

## Resolution Notes

Issue: The user accidentally deleted **Team Budget FY26.xlsx**, a spreadsheet used by the team, while organizing files.

Cause: The file was unintentionally deleted instead of being renamed.

Fix: Remoted into the user's workstation, opened the Recycle Bin, located **Team Budget FY26.xlsx**, and used the **Restore** option to return the file to its original location.

Confirmed: The user verified that the restored file was the correct document and that all required content was available.

The incident was marked as completed with the resolution code **Solved (Permanently)**.

## Skills Practised

- Remote desktop support
- Windows File Explorer administration
- Recovering deleted files
- Using the Recycle Bin
- Protecting user data
- Verifying file restoration
- End-user support
- Service Desk ticket documentation

## Learning Notes

This exercise provided practice with recovering accidentally deleted files using built-in Windows recovery features. It reinforced the importance of confirming exactly which file requires restoration before making changes. Recovering only the requested item helps preserve the user's intended file cleanup while minimizing the risk of restoring unnecessary files. The Recycle Bin is often the first location to check when users report accidental file deletion.