# API integration: complete one real task first

These guides are for developers. Keep a scoped API token on your own backend, complete one small path from resource query to user-visible result, then look up the exact module endpoint. Clients receive only scoped short-lived addresses or one-use tickets.

```mermaid
flowchart LR
    A[Your backend] -->|API Token + HTTPS| B[AKStream.Next API]
    B --> C[Devices / channels / recordings / RTC]
    B -->|Short-lived playback or join ticket| D[Your browser or app]
    D --> E[MediaServer]
```

## Find APIs by business layer

| Layer | Goal | Guide |
|---|---|---|
| Current update | Check the installed version and the operations it actually provides | [Release notes](https://github.com/chatop2020/AKStream.Next/wiki/en-US--development--release-notes-1.0.0), [Capability boundaries](https://github.com/chatop2020/AKStream.Next/wiki/en-US--reference--compatibility) |
| AI-assisted development | Use public APIs, RTC SDKs and all public documentation with AI | [AI-assisted integration and customization](https://github.com/chatop2020/AKStream.Next/wiki/en-US--development--ai-skill) |
| Connection and identity | Reach the service, authenticate, and create tokens | [Call preparation](https://github.com/chatop2020/AKStream.Next/wiki/en-US--development--environment), [Authentication and errors](https://github.com/chatop2020/AKStream.Next/wiki/en-US--development--api-security) |
| Business backend integration | Use an API token for live video, recordings, deletion, and RTC without WebUI sign-in | [Five-minute path](https://github.com/chatop2020/AKStream.Next/wiki/en-US--development--third-party-start), [27-endpoint contract](https://github.com/chatop2020/AKStream.Next/wiki/en-US--development--api-third-party-contract) |
| System and operations | Inspect health, nodes, configuration, logs, and jobs | [System, operations, and node APIs](https://github.com/chatop2020/AKStream.Next/wiki/en-US--development--local-run) |
| Accounts and licensing | Manage users, roles, tokens, audit, and license limits | [Sign-in, accounts, security, and licensing APIs](https://github.com/chatop2020/AKStream.Next/wiki/en-US--development--repository) |
| Unified resources | Work with devices, channels, streams, and controls | [Device, channel, stream, and unified resource APIs](https://github.com/chatop2020/AKStream.Next/wiki/en-US--development--webui) |
| Recording | Schedule, search, play, download, clip, and merge | [Recording, file, clip, and storage APIs](https://github.com/chatop2020/AKStream.Next/wiki/en-US--development--database) |
| GB28181 | Registration, catalog, live view, playback, and control | [GB28181 APIs](https://github.com/chatop2020/AKStream.Next/wiki/en-US--development--add-module) |
| ONVIF | Discovery, profiles, PTZ, imaging, and events | [ONVIF APIs](https://github.com/chatop2020/AKStream.Next/wiki/en-US--development--testing-release) |
| Real-time collaboration | RTC/SFU rooms, participants, whiteboards, and recording | [RTC admission/media/control API](https://github.com/chatop2020/AKStream.Next/wiki/en-US--development--api-rtc), [recording/archive API](https://github.com/chatop2020/AKStream.Next/wiki/en-US--development--api-rtc-archive) |
| Recent channel picture | Query snapshots and deliver a scoped image | [Periodic snapshot API](https://github.com/chatop2020/AKStream.Next/wiki/en-US--development--snapshots) |

The bundled integration Skill contains the 1.0.0.189 public contract with 689 public operations covering business and management APIs. Use the matching assets and check the deployment version for fields and permissions. RTC SDK signatures come from the matching delivered types and sources.

## Recommended integration order

1. Call `/health` to verify basic reachability.
2. Create a dedicated least-privilege API token; do not store a person's password in an application.
3. Verify identity and permissions with `/api/v2/auth/me` or a read-only business API.
4. Complete one small workflow, such as list channel, start preview, confirm stream state, and stop preview.
5. Treat writes as submit, keep the returned ID, then poll or subscribe until a final state.
6. Add batching, retries, and concurrency only after the single-item flow is reliable.

## Boundaries

- HTTP `200` or `202` may mean accepted, not completed by the camera, media node, or recording worker.
- Internal, callback, and node-local APIs are not third-party extension points.
- Keep long-lived tokens on your server. Browsers should receive only short sessions or one-time tickets.

## Where exact fields come from

The plain-language pages help you select the correct API. The OpenAPI asset shipped with the deployed version defines exact fields, enums, request bodies, and response bodies. Postman assets are useful for integration tests. Generated SDKs still need application logic for final-state polling, files, WebSocket, SDP, timeouts, and retries.

Start with [call preparation](https://github.com/chatop2020/AKStream.Next/wiki/en-US--development--environment) and the [five-minute guide](https://github.com/chatop2020/AKStream.Next/wiki/en-US--development--third-party-start), then open the guide matching your task. For Web/H5, native mobile, or UniApp meetings, follow [RTC SDK integration](https://github.com/chatop2020/AKStream.Next/wiki/en-US--sdk--home).
