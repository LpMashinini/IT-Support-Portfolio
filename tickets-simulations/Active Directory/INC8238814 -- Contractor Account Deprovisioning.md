# INC8238814 -- Contractor Account Deprovisioning

## Ticket Information

| Field | Details |
|---------|---------|
| Ticket ID | INC8238814 |
| Priority | P3 -- Moderate |
| Status | Completed |
| Service | Active Directory |
| Category | Identity -- Account Deprovisioning |
| Assignment Group | Service Desk Tier 1 |
| Resolution Code | Solved (Permanently) |
| Exercise Type | Simulated IT Support Exercise |

## Request Summary

An Engineering Manager requested the removal of a contractor account following the completion of an inventory project. Procurement had confirmed that the contractor engagement had ended and the final invoice had been paid. In accordance with company offboarding procedures, the contractor account required permanent removal from Active Directory.

## Account Details

| Field | Details |
|---------|---------|
| Account Name | contractor01 |
| Account Type | Contractor |
| Request Type | Account Deprovisioning |
| Reason | Contract Engagement Completed |
| Approval Status | Confirmed by Procurement |

## Work Performed

1. Opened Active Directory.
2. Searched for the account **contractor01**.
3. Located the contractor account.
4. Opened the account properties.
5. Navigated to the **Object Deletion** section.
6. Entered the account name for deletion confirmation.
7. Selected **Delete Permanently**.
8. Verified that the account was removed from Active Directory.

## Resolution Notes

Issue: Contractor account **contractor01** required removal following completion of the engagement.

Cause: The contractor's project had concluded, Procurement confirmed the engagement was closed, and standard offboarding procedures required account removal.

Fix: Accessed Active Directory, located the contractor account, opened the account properties, navigated to Object Deletion, confirmed the account name, and permanently deleted the account.

Confirmed: Verified that the contractor account was successfully removed from Active Directory in accordance with company deprovisioning procedures.

The incident was marked as completed with the resolution code **Solved (Permanently)**.

## Skills Practised

- Active Directory administration
- User account deprovisioning
- Contractor offboarding procedures
- Searching for user accounts
- Managing account properties
- Permanent account deletion
- Identity and access management
- Service Desk ticket documentation

## Learning Notes

This exercise provided practice with identity lifecycle management and contractor offboarding procedures. It reinforced the importance of removing access promptly when a contractor engagement ends, helping maintain security, compliance, and proper access control within the organization. Following approved deprovisioning procedures ensures that former contractors can no longer access company resources once their engagement has concluded.