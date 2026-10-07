# Choose documents for your job

You do not need to read the directory from top to bottom. Find the row closest to your current job and complete only that route.

## Six common routes

| Who you are | Complete this first | Read in this order |
|---|---|---|
| First installer or field engineer | Show one device in the browser | [Choose installation](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--install) → [Initial setup](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--first-run) → [First video](https://github.com/chatop2020/AKStream.Next/wiki/en-US--start--first-value) |
| New to video systems | Understand devices, channels, streams, and recordings | [Core concepts](https://github.com/chatop2020/AKStream.Next/wiki/en-US--principles--home) → [Using the features](https://github.com/chatop2020/AKStream.Next/wiki/en-US--modules--home) |
| System administrator or operator | Make the system secure, observable, and recoverable | [Overview and inspection](https://github.com/chatop2020/AKStream.Next/wiki/en-US--operations--daily) → [Six security tasks](https://github.com/chatop2020/AKStream.Next/wiki/en-US--operations--security) → [Backup and rollback](https://github.com/chatop2020/AKStream.Next/wiki/en-US--operations--backup-upgrade) |
| Video business user | Watch live video, find recordings, and control devices | [Device onboarding](https://github.com/chatop2020/AKStream.Next/wiki/en-US--devices--home) → [Live preview](https://github.com/chatop2020/AKStream.Next/wiki/en-US--video--live) → [Recording and playback](https://github.com/chatop2020/AKStream.Next/wiki/en-US--video--recording) |
| API integration developer | Call the platform from your own business service | [API integration](https://github.com/chatop2020/AKStream.Next/wiki/en-US--development--home) → [Five-minute start](https://github.com/chatop2020/AKStream.Next/wiki/en-US--development--third-party-start) → [Find APIs](https://github.com/chatop2020/AKStream.Next/wiki/en-US--development--api-index) |
| Meeting client developer | Embed RTC in Web, Android, iOS, or UniApp | [RTC SDK integration](https://github.com/chatop2020/AKStream.Next/wiki/en-US--sdk--home) → [Backend tickets](https://github.com/chatop2020/AKStream.Next/wiki/en-US--sdk--identity) → [Acceptance](https://github.com/chatop2020/AKStream.Next/wiki/en-US--sdk--acceptance) |

## Do not combine these during the first implementation

- Do not create ONVIF, GB28181, and RTSP resources for the same camera at once.
- Do not configure recording, video wall, and RTC before the first video is stable.
- Do not expose every port to the Internet before understanding its purpose.
- Do not treat one successful HTTP response as proof that a device, stream, or recording is usable.

## If you do not know which route fits

Answer three questions:

1. What result do you need now: sign-in, video, recording, or API data?
2. What can you operate when it fails: server, camera, network, or business code?
3. Is this a short test or a long-running production system?

If you are still unsure, start with [First video](https://github.com/chatop2020/AKStream.Next/wiki/en-US--start--first-value). It connects installation, device, channel, stream, and browser in one route.
