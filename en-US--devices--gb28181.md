# Connect a GB28181 device or downstream platform

## Registered HA device with no channels

Select the registered GB device in the access wizard and query its catalog. If heartbeats arrive but no channels appear, check catalog responses before INVITE and RTP. With an HA public address, SIP Via uses the advertised host and effective port even without a port override. A wildcard UDP listener on a local Keepalived member switches to the VIP when it arrives. Explicit listeners and external forwarding need separate checks.

GB28181 onboarding does not end at “registered.” The full route is device registration → catalog → channel activation → platform playback → device RTP → browser video.

![Illustration · Numbered GB28181 access information, registered resource tree, and inspector](https://raw.githubusercontent.com/wiki/chatop2020/AKStream.Next/media/docs-media/guided-flows/onboarding-gb28181.png)

Follow the numbers: ① choose GB28181 onboarding; ② open GB access information and enter the platform SIP values on the device; ③ after registration and catalog response, channels appear in the resource tree; ④ select a channel and verify device ID, media node, and online state.

## Before you start

- Plan the platform SIP IP, port, domain, and device ID.
- Confirm the device GB28181 version, transport, and video codec.
- Allow the device to reach the SIP port and allow the negotiated RTP range through the firewall.
- Across NAT, enter a public or mapped address the device can reach, never `127.0.0.1`.

## Complete onboarding route

```mermaid
flowchart LR
    A[REGISTER] --> B[Catalog response]
    B --> C[Activate unified channel]
    C --> D[INVITE playback]
    D --> E[RTP to MediaServer]
    E --> F[Browser playback]
```

## Step 1: copy platform SIP information

Open **Onboarding → GB28181 device** and record:

- SIP server address and port;
- SIP domain;
- platform ID or server ID;
- device ID format requirements;
- registration authentication and password.

These values must match current effective settings under **System → Protocol Services**.

## Step 2: enter settings on the device and register

Enter platform information on the GB page of the camera, NVR, or downstream platform. Save, return to AKStream.Next, and wait for the device in the registration list.

On success the page shows device ID, source IP, protocol version, registration time, and online state. For repeated REGISTER failures, check domain, IDs, and authentication instead of repeatedly deleting the device.

## Step 3: synchronize the catalog and activate channels

1. Query the catalog of the online device.
2. Wait for Catalog to return devices and channels.
3. Check name, channel ID, and state under **Pending channels**.
4. Confirm the current single managed media service, select runtime policy, and activate.
5. Confirm the unified video channel appears under **Asset details**.

An empty catalog can occur while registration is healthy. Check whether catalog reporting is enabled, channel IDs, and Catalog response logs.

## Step 4: start live playback

1. Select one activated channel in the asset tree.
2. Open live preview; the platform sends INVITE.
3. Check whether the device returns 200 OK and SDP.
4. Check whether RTP reaches the selected MediaServer port.
5. Finally check browser playback output.

When INVITE succeeds but RTP is missing, common causes are announced IP, RTP port, firewall, TCP/UDP mode, or SSRC.

## Common failures

| Symptom | Check |
|---|---|
| Registration always fails | SIP address, port, domain, device ID, password, and device time |
| Registered but no catalog | Catalog request/response, channel IDs, and catalog-report setting |
| Channel remains pending | Current managed service readiness, runtime policy and license capacity |
| INVITE is rejected | Channel online state, concurrency, SDP, and protocol version |
| INVITE succeeds but no video | RTP arrival, announced address, port range, transport mode, and codec |

## Success criteria

- Registration and renewal remain stable instead of appearing online briefly.
- Catalog channel count matches the real device.
- Repeated synchronization does not create duplicate unified channels.
- At least one channel succeeds from INVITE to RTP to browser playback.
- Required PTZ, recorded playback, alarm, or cascading is separately verified on the real device.

After live video works, verify [PTZ and talk](https://github.com/chatop2020/AKStream.Next/wiki/en-US--devices--control) or [recording playback](https://github.com/chatop2020/AKStream.Next/wiki/en-US--video--playback) as needed.

## Inviting again while a stop is unconfirmed

From 1.0.0.178, an invitation waits while the original BYE or local receiver closure remains unconfirmed. Failed or timed-out cleanup receives another attempt after approximately 30 seconds, up to four automatic attempts; an unconfirmed session remains pending afterward.

Check device reachability, the BYE response, and media-node close commands. Once the device recovers, stop the original session again to continue cleanup, then reopen preview. Do not delete session records to force ingress reuse. Normal stops and subsequent invitations retain the existing ingress and port allocation modes.

## View live device locations and video

The main **Device map** tab supports name/ID search, pagination and selection of up to 50 GB28181 devices. It reads the selected devices in one batch every second while visible. Pausing, leaving the page or hiding the browser tab stops polling. This refresh interval does not change device GPS reporting frequency or send per-second device commands.

Select a marker or device to view coordinates, device position time and server receive time. Offline devices, invalid coordinates, unknown timestamps and reports older than 30 seconds are identified explicitly. Updates preserve the map viewport; use **Fit all markers** to reframe it. Latest locations remain available when historical track storage is disabled.

Select **Open device video** to watch live video inside the map page and switch active channels. Map access requires `devices.view`; video requires `channels.view` and `streams.play`. Users with `channels.manage` may request stream startup. Closing the video window stops only this viewer, not shared streams or recording.

The map reuses the AMap key, security mode and proxy in system GPS settings and converts GPS coordinates before display. Missing configuration or network access produces an explanation while leaving the location list and video actions available. Supply your own valid AMap configuration for the live basemap.

`GET /api/v2/gb28181/mobile-position/devices?keyword=&page=1` returns 100 devices per page; `GET /api/v2/gb28181/mobile-position/latest?deviceIds=device1,device2` reads latest locations within the current cluster. Both require `devices.view` and exclude credentials and raw protocol messages.


## Repeated live requests and multipart queries

Concurrent starts reuse the pending session. Published streams are confirmed against the media service and reuse the existing SIP dialog without another RTP receiver. reused=true signals reuse; inviteCommand may be null after historical command retention. Use session.state to determine readiness. Stop the original session before changing an active transport or port. Catalog and RecordInfo can arrive in multiple packets; poll the same task for aggregate progress and completion.

## Location reports and trails

In the asset GPS tab, request a single fix or subscribe for updates. Reports may omit a channel ID. The default view prefers the selected channel, then falls back to device-level points. Choose either scope to verify the origin. The last hour and last day windows advance when queried. Repeated identical coordinates appear at one map location. Check timestamps in the table.

### Location and video window

Heartbeats and renewed registrations retain the last position. Check the fix time separately from device status. If AMap security settings are missing or conversion fails, the console labels a local estimate. Accuracy may vary near borders. Stored coordinates remain unchanged. Identical coordinates share one conversion.

Drag the video window by its title bar, use arrow keys to move and Home to reset. Minimize and restore preserve playback. Closing only releases this page's player.

### Browse position history

The list defaults to 20 rows per page. Choose 50 or 100, or jump to a page. The query limit controls the most recent points displayed. Paging leaves the map trail unchanged. Deleting the last point on the final page returns to the preceding page. Narrow layouts stack the map and list, wrapping fields and controls.
