# OpenMotorcycle

**Open-source software and hardware for motorcycles and riders.**

We build tools that riders can test with the phones, helmets and electronics they already own. Our first question is simple: when you speak inside a helmet, which microphone is the phone actually using, and can another rider understand you?

## Intercom · First prototype

Our Android prototype includes a four-second offline microphone check and a self-hosted voice room built with LiveKit and Go. The microphone check plays back the sample locally without saving it to a file. The prototype is private while we test audio routing and two-way calls on real devices.

The first milestone is a repeatable, stationary test with two phones and two headsets. We want to measure speech clarity, mute behavior, recovery after Bluetooth disconnects and battery use before road testing.

## Public projects

These repositories are open for planning. The table describes our goals.

| Repository | First goal |
| --- | --- |
| [wind-denoise](https://github.com/OpenMotorcycle/wind-denoise) | Compare helmet microphone placement and speech enhancement using the same phrases. |
| [dashboard](https://github.com/OpenMotorcycle/dashboard) | Explore a customizable display for navigation and ride data. |
| [ride-tracker](https://github.com/OpenMotorcycle/ride-tracker) | Keep ride logs on the device and review routes after a trip. |
| [telemetry](https://github.com/OpenMotorcycle/telemetry) | Capture and replay motorcycle sensor readings for analysis. |
| [hardware](https://github.com/OpenMotorcycle/hardware) | Prototype a glove-friendly handlebar remote and share the design files. |
| [awesome-motorcycle](https://github.com/OpenMotorcycle/awesome-motorcycle) | Collect useful projects, test methods and hardware compatibility notes. |

## Get involved

Have a headset to test or an open motorcycle project to share? [Open an issue](https://github.com/OpenMotorcycle/.github/issues/new) in our community repository. For audio reports, include the phone, Android version, headset model and what you heard. Keep contact details, recordings and precise location data out of public reports.

---

**中文简介** · OpenMotorcycle 是面向骑手的摩托车开源软硬件社区。我们从头盔对讲和风噪测试起步，后续计划探索车把控制器、骑行数据和仪表。欢迎用中文或英文分享测试经验，所有设备操作请在停车后完成。
