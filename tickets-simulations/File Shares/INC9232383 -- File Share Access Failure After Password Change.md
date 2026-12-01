# INC9232383 -- File Share Access Failure After Password Change

## Ticket Information

| Field | Details |
|---------|---------|
| Ticket ID | INC9232383 |
| Priority | P3 -- Moderate |
| Status | Completed |
| Service | Windows Workstation |
| Category | Access -- File Shares |
| Assignment Group | Service Desk Tier 1 |
| Resolution Code | Solved (Permanently) |
| Exercise Type | Simulated IT Support Exercise |

## Request Summary

A user reported that the **S:** network drive could no longer be accessed after a recent password change. The user was able to successfully log in to Windows and access email using the new password, but the file share continued to return a **"username or password is incorrect"** error.

## User Details

| Field | Details |
|---------|---------|
| Employee Name | Tyler |
| Issue | Unable to access S: drive |
| Recent Change | Password changed after expiration |
| Symptoms | Windows login and email working, network drive access failing |

## Work Performed

1. Initiated a remote session to the user's workstation.
2. Confirmed that the user could successfully authenticate to Windows.
3. Verified that only the S: drive was affected.
4. Opened **Credential Manager**.
5. Reviewed stored Windows credentials.
6. Located the saved credential for **NL-FS-02**.
7. Identified that the credential had not been updated and was still storing the previous password.
8. Removed the saved credential for **NL-FS-02**.
9. Allowed Windows to prompt for fresh authentication using the user's current password.
10. Tested access to the S: drive.
11. Confirmed that the file share opened successfully.

## Resolution Notes

Issue: User could not access the S: drive after changing their password.

Cause: The mapped drive was using a saved credential that contained the user's previous password. While Windows and email had been updated with the new password, the stored credential for **NL-FS-02** still referenced the old one.

Fix: Remoted into the user's workstation, opened **Credential Manager**, located the saved credential for **NL-FS-02**, and removed the outdated entry. This allowed the file share to authenticate using the user's current password.

Confirmed: Tested the S: drive after removing the stored credential and verified that the user could successfully access the file share using their updated credentials.

The incident was marked as completed with the resolution code **Solved (Permanently)**.

## Skills Practised

- Remote desktop support
- Troubleshooting file share access issues
- Using Windows Credential Manager
- Managing stored network credentials
- Diagnosing authentication problems
- Verifying network drive access
- Service Desk ticket documentation

