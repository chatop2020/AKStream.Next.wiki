# Use the features: choose by the job you need to do

Once [installation and first setup](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--home) are complete and you can sign in, find your task here. Each guide starts with where to click and what success looks like, then explains permissions and troubleshooting. Developers can move to [API integration](https://github.com/chatop2020/AKStream.Next/wiki/en-US--development--home).

```mermaid
flowchart LR
    A["Onboard device or URL"] --> B["Create video channel"]
    B --> C["Live view / display wall"]
    C --> D["Snapshot or recording"]
    D --> E["Search and replay"]
    B --> F["Meeting: people and media"]
    G["System: users, nodes, settings"] --> A
    G --> C
    G --> F
```

| Task | Product entry | Read this group |
|---|---|---|
| Add ONVIF, GB28181, or RTSP cameras and NVRs | **Access management** | [Devices and channels](https://github.com/chatop2020/AKStream.Next/wiki/en-US--devices--home) |
| Preview, display wall, snapshots, recordings, replay | **Asset details, Video Wall, Recording Center** | [Watch and record](https://github.com/chatop2020/AKStream.Next/wiki/en-US--video--home) |
| Meet, manage members, share screens, chat, use a whiteboard | **RTC** (Video meeting in the development UI) | [Using a meeting](https://github.com/chatop2020/AKStream.Next/wiki/en-US--video--rtc) |
| Manage nodes, permissions, settings, jobs, and alarms | **System management, User permissions** | [System administration](https://github.com/chatop2020/AKStream.Next/wiki/en-US--modules--platform) |
| Troubleshoot, back up, upgrade, and recover | **System management** | [Operations and troubleshooting](https://github.com/chatop2020/AKStream.Next/wiki/en-US--operations--home) |

If devices, channels, and online streams are still confusing, spend two minutes on [Core concepts](https://github.com/chatop2020/AKStream.Next/wiki/en-US--principles--home). Starting live view does not automatically create a recording; a channel recording and a meeting recording have separate workflows.
