# INC-24817 -- DNS Configuration Issue After Vendor Software Installation

## Ticket Information

| Field | Details |
|---------|---------|
| Ticket ID | INC-24817 |
| Priority | Moderate |
| Status | Resolved and Closed |
| Service | Network Connectivity |
| Category | DNS / Network Configuration |
| Assignment Group | Service Desk Tier 1 |
| Resolution Code | Solved (Permanently) |
| Exercise Type | Simulated IT Support Exercise |

## Request Summary

A user reported that their computer appeared connected to the network but was unable to access internal company resources or external websites. Investigation was required to determine whether the issue was related to connectivity, DNS resolution, or a recent system change.

## User Details

| Field | Details |
|---------|---------|
| Employee Name | Faisal |
| Issue | Connected to network but unable to access websites |
| Recent Change | Vendor installation of quotation software performed the previous day |
| Business Impact | Unable to access internal portal and internet resources |

## Work Performed

1. Reviewed the incident details and identified the recent vendor visit as a potential clue.
2. Tested connectivity using `ping 8.8.8.8` and confirmed internet connectivity was available.
3. Tested name resolution using `ping portal.corp.local` and observed hostname resolution failure.
4. Ran `ipconfig /all` to review network settings.
5. Identified that a static DNS server address (**192.168.1.250**) had been manually configured.
6. Verified the DNS issue by performing an `nslookup`, which failed to receive a response from the configured DNS server.
7. Opened IPv4 network adapter settings.
8. Changed the DNS configuration to **Obtain DNS server address automatically**.
9. Cleared the DNS cache using `ipconfig /flushdns`.
10. Tested access to internal and external websites.
11. Informed the team lead that a vendor had modified network settings during the previous day's software installation.

## Resolution Notes

Issue: The user's computer showed an active network connection but could not access internal or external websites.

Cause: A manually configured DNS server (**192.168.1.250**) had been entered into the network settings, most likely during the vendor's installation of quotation software the previous day. The DNS server was not responding to requests, preventing name resolution.

Fix: Reconfigured the network adapter to obtain DNS settings automatically and cleared the local DNS cache using `ipconfig /flushdns`.

Confirmed: The user successfully accessed the internal portal and external websites after the DNS configuration was corrected. The team lead was notified that the vendor had modified network settings.

The incident was marked as completed with the resolution code **Solved (Permanently)**.

## Skills Practised

- Network troubleshooting
- DNS diagnostics and resolution
- Using ping and nslookup utilities
- Reviewing network adapter configuration
- Identifying recent environmental changes
- Restoring automatic network settings
- Escalation and team communication
- Recording detailed Service Desk documentation

## Learning Notes

This exercise reinforced a key troubleshooting principle: if connectivity to an IP address works but access by hostname fails, the problem is typically DNS rather than network connectivity. It also highlighted the importance of asking what changed recently, as third-party software installations or vendor activities can unintentionally modify network settings. Proper root-cause identification helps prevent recurring incidents and ensures accurate documentation for future reference.