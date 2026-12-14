# INC6662542 -- Browser Signing Failure Due to Disabled SignDesk Bridge

## Ticket Information

| Field | Details |
|---------|---------|
| Ticket ID | INC6662542 |
| Priority | P3 -- Moderate |
| Status | Completed |
| Service | Office Equipment |
| Category | Hardware -- Signature Pad |
| Assignment Group | Service Desk Tier 1 |
| Resolution Code | Solved (Permanently) |
| Exercise Type | Simulated IT Support Exercise |

## Request Summary

A user reported that the signature pad worked correctly within the SignDesk application but could not be used through the web-based signing portal at **sign.northline.corp**. When attempting to begin a signing session in the browser, the system reported that no signing device was available.

## User Details

| Field | Details |
|---------|---------|
| Employee Name | James Okafor |
| Role | Product Manager |
| Department | Product |
| Device Hostname | NL-LPT-0602 |
| Asset Tag | NL-L0602 |
| Model | Lenova ThinkPro P14s |
| Issue | Browser unable to detect signature pad |
| Working Component | SignDesk application |
| Failing Component | Web signing portal |

## Work Performed

1. Initiated a remote session to the user's workstation.
2. Confirmed that the signature pad worked correctly within SignDesk.
3. Verified that the browser-based signing portal could not detect the device.
4. Opened **SignDesk Capture**.
5. Navigated to **Host Setup**.
6. Selected **Browser Bridge** settings.
7. Enabled the **Atar Signing Bridge** option.
8. Performed a bridge connectivity test using **Test Bridge**.
9. Verified successful communication between the browser and the signature pad.
10. Asked the user to test the signing portal again.
11. Confirmed that browser-based signing was functioning normally.

## Resolution Notes

Issue: The user could not sign documents through **sign.northline.corp**, although the signature pad worked correctly within SignDesk.

Cause: The browser signing bridge was disabled, preventing the web portal from communicating with the signature pad.

Fix: Remoted into the user's workstation, opened **SignDesk Capture**, navigated to **Host Setup**, selected **Browser Bridge**, enabled the **Atar Signing Bridge**, and successfully completed a bridge connectivity test.

Confirmed: The user tested the signing portal and confirmed that the signature pad was recognized and functioning correctly within the browser.

The incident was marked as completed with the resolution code **Solved (Permanently)**.

## Skills Practised

- Remote desktop support
- Signature pad troubleshooting
- Browser integration configuration
- Application configuration management
- Device connectivity testing
- End-user support
- Functional verification
- Service Desk ticket documentation

## Learning Notes

This exercise provided practice with troubleshooting signature pad integrations between desktop applications and web-based portals. It reinforced the importance of testing both the device and the middleware components that enable browser communication. When hardware functions in a local application but not in a browser, the issue often lies with the communication bridge or integration service rather than the device itself.