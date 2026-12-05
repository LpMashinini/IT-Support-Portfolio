# INC9165328 -- Phishing Email Impersonating MFA Renewal Request

## Ticket Information

| Field | Details |
|---------|---------|
| Ticket ID | INC9165328 |
| Priority | P3 -- Moderate |
| Status | Completed |
| Service | Email |
| Category | Security -- Phishing |
| Assignment Group | Service Desk Tier 1 |
| Resolution Code | Solved (Permanently) |
| Exercise Type | Simulated IT Support Exercise |

## Request Summary

A user reported receiving an email claiming that their multi-factor authentication (MFA) sign-in would expire and required renewal by scanning a QR code. The user became suspicious because MFA enrollment and renewal processes are normally managed through corporate IT channels. The user sought verification before taking action.

## User Details

| Field | Details |
|---------|---------|
| Employee Name | Sofia Alvarez |
| Role | Legal Assistant |
| Department | Legal |
| Device Hostname | NL-DSK-0315 |
| Asset Tag | NL-D0315 |
| Model | HelixPrint ProStation 600 |
| Issue | Suspicious MFA renewal email containing a QR code |

## Work Performed

1. Initiated a remote session to the user's workstation.
2. Opened the reported email for examination.
3. Reviewed the sender information and email content.
4. Identified indicators suggesting the message did not originate from the organization.
5. Determined that the email was a phishing attempt designed to harvest user credentials.
6. Reported the email to the Security team according to company procedures.
7. Removed or isolated the suspicious message.
8. Advised the user not to scan the QR code or interact with the email.
9. Provided guidance on recognizing similar phishing attempts in the future.

## Resolution Notes

Issue: User received an email claiming that their multi-factor sign-in was expiring and that a QR code needed to be scanned to renew access.

Cause: The email was a phishing message impersonating an internal identity or security notification. The message did not originate from the organization and was attempting to trick the user into providing authentication information.

Fix: Remoted into the user's workstation, reviewed the email, confirmed it was not a legitimate company communication, and reported the message to the Security team for investigation.

Confirmed: Advised the user not to scan the QR code or interact with the email. The user confirmed they had not proceeded with the request, and the phishing email was reported according to company policy.

The incident was marked as completed with the resolution code **Solved (Permanently)**.

## Skills Practised

- Email security analysis
- Phishing identification
- Investigating suspicious email messages
- Recognizing social engineering tactics
- Security incident reporting
- End-user security awareness
- Following organizational security procedures
- Service Desk ticket documentation

## Learning Notes

This exercise reinforced the importance of verifying unexpected security-related emails before taking action. Attackers frequently use QR codes and urgent language to bypass traditional security awareness controls and encourage users to provide credentials or enroll devices. When users receive unexpected requests involving MFA, password resets, or authentication changes, they should verify the request with the IT department before responding. Prompt reporting of suspected phishing emails helps protect both individual users and the wider organization.