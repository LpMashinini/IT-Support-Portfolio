# INC-25034 -- Default Printer Configuration Issue

## Ticket Information

| Field | Details |
|---------|---------|
| Ticket ID | INC-25034 |
| Priority | Moderate |
| Status | Resolved and Closed |
| Service | Printing Services |
| Category | Printer Configuration |
| Assignment Group | Service Desk Tier 1 |
| Resolution Code | Solved (Permanently) |
| Exercise Type | Simulated IT Support Exercise |

## Request Summary

A user reported that printing documents opened a **Save As** dialog box instead of sending documents to the office printer. This prevented normal printing and caused confusion when attempting to produce physical copies of documents.

## User Details

| Field | Details |
|---------|---------|
| Employee Name | Reem |
| Department | Human Resources |
| Affected Printer | HR-PRN-02 |
| Issue | Print jobs opening a Save As dialog instead of printing |

## Work Performed

1. Opened **Printers & Scanners** settings.
2. Checked the default printer configuration.
3. Determined that the default printer had been changed to the **Save as PDF** printer.
4. Identified that **Let Windows manage my default printer** was enabled.
5. Disabled the automatic default printer management option.
6. Set **HR-PRN-02** as the default printer.
7. Kept the **Save as PDF** printer available for future PDF exports.
8. Asked the user to perform a test print.
9. Confirmed the document printed successfully to HR-PRN-02.

## Resolution Notes

Issue: Printing on the user's computer opened a Save As dialog box instead of printing.

Cause: The default printer had been changed to the PDF printer because the **Let Windows manage my default printer** setting was enabled, causing Windows to select the last-used printer automatically.

Fix: Disabled automatic default printer management, set **HR-PRN-02** as the default printer, and retained the PDF printer for future use when creating PDF files.

Confirmed: The user successfully printed a test document to **HR-PRN-02**.

The incident was marked as completed with the resolution code **Solved (Permanently)**.

## Skills Practised

- Managing Windows printer settings
- Identifying default printer issues
- Troubleshooting printing problems
- Understanding software printers versus physical printers
- Configuring default devices
- User verification and testing
- Recording work in a Service Desk ticket

## Learning Notes

This exercise reinforced the importance of identifying the root cause rather than only addressing the symptom. When a **Save As** dialog appears during printing, the default printer is often set to a software printer such as **Save as PDF**. Disabling automatic default printer management and assigning the correct physical printer prevents the issue from recurring and ensures users can still create PDF files when needed.