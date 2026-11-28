# INC-24930 -- Headset Audio Output Configuration Issue

## Ticket Information

| Field | Details |
|---------|---------|
| Ticket ID | INC-24930 |
| Priority | Moderate |
| Status | Resolved and Closed |
| Service | End User Support |
| Category | Audio Device Configuration |
| Assignment Group | Service Desk Tier 1 |
| Resolution Code | Solved (Permanently) |
| Exercise Type | Simulated IT Support Exercise |

## Request Summary

A user reported that there was no sound coming through their headset before an important meeting. The issue prevented them from hearing audio and created a risk of disruptions during scheduled calls.

## User Details

| Field | Details |
|---------|---------|
| Employee Name | Huda |
| Department | Not Specified |
| Affected Device | USB Headset H40 |
| Issue | No audio through headset |

## Work Performed

1. Reviewed the user's audio settings.
2. Identified that a recently installed monitor had become the active audio output device through HDMI.
3. Verified that the selected output device was **Office Monitor 24**.
4. Determined that the monitor did not contain speakers.
5. Changed the audio output device to **Headset Earphone (USB Headset H40)**.
6. Found that the headset was muted.
7. Unmuted the headset and adjusted the volume to an appropriate level.
8. Demonstrated how to switch audio output devices using the sound icon when needed.
9. Performed an audio test with the user.
10. Confirmed that sound was playing correctly through the headset.

## Resolution Notes

Issue: No sound was available through the user's headset before a meeting.

Cause: After a new monitor was connected, Windows automatically switched the audio output to the monitor over HDMI. The monitor did not have speakers, and the headset was muted.

Fix: Changed the audio output device back to **Headset Earphone (USB Headset H40)**, unmuted the headset, and adjusted the volume to an appropriate level. Demonstrated how to select the correct output device from the sound menu if the issue occurs again.

Confirmed: Tested audio with Huda, who confirmed that sound was clear and functioning normally through the headset. No driver updates or application reinstalls were required.

The incident was marked as completed with the resolution code **Solved (Permanently)**.

## Skills Practised

- Troubleshooting audio device issues
- Managing Windows sound settings
- Identifying incorrect audio output devices
- Configuring USB headsets
- Understanding HDMI audio behavior
- User education and self-service guidance
- Verifying issue resolution with end users
- Recording work in a Service Desk ticket

## Learning Notes

This exercise reinforced the importance of checking audio output settings before performing advanced troubleshooting. When new monitors are connected via HDMI, Windows may automatically switch audio output to the monitor, even if the monitor does not contain speakers. Verifying the selected output device and mute status can quickly resolve many common sound-related incidents without requiring driver updates or software reinstallation.