# Open App Capability Protocol (OACP)

> [MCP](https://modelcontextprotocol.io/) gave AI agents tools on servers. OACP lets any mobile app extend its capabilities to any AI assistant.

Your app ships an `oacp.json` declaring what it can do. Any OACP-compatible assistant discovers it via Android [`ContentProvider`](https://developer.android.com/reference/android/content/ContentProvider) and invokes actions via [`Intent`](https://developer.android.com/reference/android/content/Intent)s. On-device. No cloud. No vendor lock-in.

```
"Hey Hark, what's the weather?"
    -> AI resolves intent from oacp.json
    -> sendBroadcast() to weather app
    -> App returns data in background
    -> Assistant speaks: "Currently 22 degrees, partly cloudy"
```

## Repos

| | |
|---|---|
| **[oacp](https://github.com/OpenAppCapabilityProtocol/oacp)** | Protocol spec, docs, example app. **Start here.** |
| **[hark](https://github.com/OpenAppCapabilityProtocol/hark)** | Open-source voice assistant built on OACP (Flutter, on-device AI) |
| **[oacp-android-sdk](https://github.com/OpenAppCapabilityProtocol/oacp-android-sdk)** | Kotlin SDK for adding OACP to any Android app |

## Apps with OACP

[Breezy Weather](https://github.com/OpenAppCapabilityProtocol/breezy-weather) | [Binary Eye](https://github.com/OpenAppCapabilityProtocol/BinaryEye) | [Voice Recorder](https://github.com/OpenAppCapabilityProtocol/Voice-Recorder) | [Libre Camera](https://github.com/OpenAppCapabilityProtocol/librecamera) | [Wikipedia](https://github.com/OpenAppCapabilityProtocol/apps-android-wikipedia) | [ArchiveTune](https://github.com/OpenAppCapabilityProtocol/ArchiveTune) | [Live Darbar](https://github.com/0xharkirat/live_darbar)

## Add OACP to your app

[Getting Started Guide](https://github.com/OpenAppCapabilityProtocol/oacp/blob/main/docs/getting-started.md) | [Protocol Spec](https://github.com/OpenAppCapabilityProtocol/oacp/blob/main/protocol/SPEC.md) | [Example App](https://github.com/OpenAppCapabilityProtocol/oacp/tree/main/examples/example_oacp_test)
