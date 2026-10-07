# Third-party API: working in five minutes

> These APIs are for your backend. Do not sign in to the WebUI to copy cookies, and never give a long-lived API token to a browser, packaged app, or player.

Prepare the AKStream.Next HTTPS base URL and an administrator-issued `ak_pat_` API token.

```mermaid
sequenceDiagram
    participant Backend as Business backend
    participant API as AKStream.Next API
    participant Media as MediaServer
    participant Player as Browser or player
    Backend->>API: Query resources with Bearer API Token
    Backend->>API: Request a resource-bound short URL
    API-->>Backend: Playback URL with ak_ticket
    Backend-->>Player: Return only the short URL
    Player->>Media: Play HLS/FLV/fMP4
    Media->>API: Validate ticket and resource through OnPlay
    API-->>Media: Allow or deny
```

## Step 1: verify the token

```bash
export AK_BASE='https://ak.example.com'
export AK_TOKEN='ak_pat_<complete-token>'

curl --fail-with-body --silent --show-error \
  -H "Authorization: Bearer $AK_TOKEN" \
  -H 'Accept: application/json' \
  "$AK_BASE/api/v2/third-party/capabilities"
```

A successful response lists the token's current effective permissions and supported integration categories. A `401` means the token is invalid, expired, revoked, outside its allowed IP range, or is a WebUI session token instead of an API token.

## Step 2: list a channel and play it

List channels first:

```bash
curl --fail-with-body --silent --show-error \
  -H "Authorization: Bearer $AK_TOKEN" \
  "$AK_BASE/api/v2/third-party/channels?page=1&pageSize=50"
```

If a regular RTSP/ONVIF channel is offline and the token has `channels.manage`, start it:

```bash
curl --fail-with-body --silent --show-error -X POST \
  -H "Authorization: Bearer $AK_TOKEN" \
  "$AK_BASE/api/v2/third-party/channels/camera-001/start"
```

An accepted start command is not proof that media is ready. Query `/api/v2/third-party/streams` until `state` is `Online`, then create a playback lease whose URLs stay stable:

```bash
curl --fail-with-body --silent --show-error -X POST \
  -H "Authorization: Bearer $AK_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{"protocols":["http-flv","http-fmp4","hls"],"leaseSeconds":120,"absoluteLifetimeSeconds":43200}' \
  "$AK_BASE/api/v2/third-party/channels/camera-001/playback-lease"
```

Each `sources[].url` may be returned to the current user's player. At `renewAfter`, renew the lease without changing the URL:

```bash
curl --fail-with-body --silent --show-error -X POST \
  -H "Authorization: Bearer $AK_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{"leaseSeconds":120}' \
  "$AK_BASE/api/v2/third-party/playback-leases/<leaseId>/renew"
```

Renewal changes only the timestamps; the player does not reset its source. Create a new lease after `absoluteExpiresAt`, expiry, revocation, or loss of the original API-token grant. The original `/playback` endpoint remains available for simple non-renewable links.

## Step 3: grant permissions by task

| Business task | Recommended minimum permissions |
|---|---|
| Synchronize channels and state | `channels.view`, `streams.view` |
| Play an already-online live stream | Add `streams.play` |
| Start or stop regular channels | Add `channels.manage` |
| Search and play recordings | `recordings.view`, `recordings.play` |
| Download recordings | Add `recordings.download` |
| Clip/merge and restore soft-deleted files | Add `recordings.manage` |
| Soft-delete, hard-delete, or delete clip outputs | Add `recordings.delete` |
| GB28181 live view and PTZ | `devices.view`, `devices.control` |
| Create RTC rooms and issue join tickets | `rtc.manage` |
| Configure outbound Webhooks | Read with `system.view`; manage with `system.config.manage` |

Do not grant `*` to routine integrations. Give every system its own named token, owner, expiry, and allowed IP range. Deploy the replacement token before revoking the old one.

## Continue by task

- [Live playback](https://github.com/chatop2020/AKStream.Next/wiki/en-US--development--third-party-live): regular channels, GB28181, HLS, HTTP-FLV, HTTP-fMP4, and ticket renewal.
- [Recordings, clips, and deletion](https://github.com/chatop2020/AKStream.Next/wiki/en-US--development--third-party-recording): search, play, download, clip/merge, soft-delete, restore, and hard-delete.
- [RTC integration](https://github.com/chatop2020/AKStream.Next/wiki/en-US--development--third-party-rtc): business subject tickets, RTC tokens, WHIP/WHEP, active playback, and meeting archives.
- [Third-party API reference by task](https://github.com/chatop2020/AKStream.Next/wiki/en-US--development--third-party-reference): endpoints, permissions, main input, and completion checks.
- [GB28181 APIs](https://github.com/chatop2020/AKStream.Next/wiki/en-US--development--add-module) / [ONVIF APIs](https://github.com/chatop2020/AKStream.Next/wiki/en-US--development--testing-release): discovery, catalog, PTZ, presets, snapshot URIs, alarms, and talkback.
- [Async commands and events](https://github.com/chatop2020/AKStream.Next/wiki/en-US--development--async) / [Outbound Webhooks](https://github.com/chatop2020/AKStream.Next/wiki/en-US--operations--outbound-webhook): final-state polling, event deduplication, signing, retries, and replay.
- [OpenAPI, Postman, and SDKs](https://github.com/chatop2020/AKStream.Next/wiki/en-US--development--assets): exact fields, models, and importable test assets for the deployed version.

For every non-2xx response, preserve the HTTP status, `code`, `message`, and `traceId`. Never log a complete token or a URL containing `ak_ticket`.
