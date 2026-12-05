# INC0012870 -- Print Server Outage Affecting All Office Printers

## Ticket Information

| Field | Details |
|---------|---------|
| Ticket ID | INC0012870 |
| Priority | High |
| Status | Resolved |
| Service | Printing Services |
| Category | Print Server Infrastructure |
| Assignment Group | Service Desk Tier 1 |
| Resolution Code | Solved (Permanently) |
| Exercise Type | Simulated IT Support Exercise |

## Request Summary

A company-wide printing outage was reported affecting all office printers across multiple floors. Users were unable to print documents, and all printers appeared offline. The outage impacted several departments, including Legal and Executive teams that required printed documents for business operations.

## Incident Details

| Field | Details |
|---------|---------|
| Reported By | Dorothy Martinez |
| Department | Legal |
| Location | Floor 2 |
| Contact | x4521 |
| Issue | All network printers showing offline |
| Business Impact | Legal contracts and executive presentations could not be printed |

## Work Performed

1. Verified that the issue affected all printers across the organization.
2. Opened the Server Room management tools.
3. Navigated to the **Servers** tab.
4. Located the **PRINT01** server.
5. Reviewed the server status and confirmed it was unavailable.
6. Rebooted the **PRINT01** print server.
7. Waited for the server to complete its startup process.
8. Verified that the print server returned online successfully.
9. Asked the reporting user to test printing.
10. Confirmed that printers were back online and functioning normally.

## Resolution Notes

Issue: All office printers were showing offline and users were unable to print documents.

Cause: The **PRINT01** print server had become unavailable, preventing network printers from communicating with the printing infrastructure.

Fix: Accessed the Server Room management tools, located the **PRINT01** server, and performed a reboot to restore print services.

Confirmed: After the server restarted successfully, users confirmed that printers were available again and print jobs processed normally.

The incident was marked as resolved with the resolution code **Solved (Permanently)**.

## Skills Practised

- Infrastructure troubleshooting
- Print server administration
- Diagnosing company-wide service outages
- Server monitoring and management
- Restoring network printing services
- User communication and verification
- Service Desk ticket documentation

## Learning Notes

This exercise reinforced the importance of identifying shared infrastructure dependencies during widespread outages. When multiple printers across different locations become unavailable simultaneously, the root cause is often a centralized service rather than individual devices. Verifying and restoring the print server allowed all dependent printers to return to service, minimizing business disruption.