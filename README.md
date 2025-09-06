# gate-entry-log

![platform](https://img.shields.io/badge/platform-Android-3DDC84) ![language](https://img.shields.io/badge/Kotlin-1.9-7F52FF) ![minSdk](https://img.shields.io/badge/minSdk-24-blue) ![license](https://img.shields.io/badge/license-MIT-green)

Logs every decision for the attendees to an append-only file, with no images, and can purge by age. Matches ticket holders to the photo they registered with at the gate.

> Work in progress. Things move around between releases.

## Features

- Append-only JSON-lines decision log
- Never writes images
- Size-based rotation
- Purge by age

## Quick start

- **SDK:** Download the Android SDK from the FaceOnLive repo (https://github.com/FaceOnLive/Face-Recognition-SDK-Android) and copy the aar files into `app/libs/`.
- **Licence:** Licence: ask FaceOnLive for a key for your machine code, then set `face.license=` in `local.properties`.
- **Build:** Android Studio Hedgehog or newer with JDK 17. Open the project and wait for the sync.
- **Device:** Run it on a real arm64 phone. The emulator camera is not good enough for liveness.
- **Try it:** Identify a few photos, then watch the history fill. *Purge* removes old entries.

## Configuration

| Setting | Value | What it does |
|---|---|---|
| `Policy.MATCH` | 0.78 | similarity needed to count as the same attendee |
| `Policy.LIVENESS` | 0.50 | liveness score needed before a match is even tried |
| `Policy.COOLDOWN_SEC` | 5 | seconds before the same attendee can trigger again |
| `Policy.MAX_FAILS` | 4 | failed tries before it hands over to a person |

Tune these on photos from your own devices before trusting them.

## Project layout

- `App.kt`
- `AuditLog.kt`
- `FaceSdk.kt`
- `MainActivity.kt`
- `Policy.kt`
- `Ui.kt`

## Roadmap

- [x] Append-only JSON-lines decision log
- [ ] Daily summary screen
- [ ] Share the log as a file
- [ ] Hash-chain entries so tampering shows up
- [ ] Configurable retention in settings

## Related

Built on the on-device FaceOnLive SDK ([Android SDK](https://github.com/FaceOnLive/Face-Recognition-SDK-Android), [liveness SDK](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Android)). Nothing is uploaded for the check itself.

Related: [idv-agent](https://github.com/faceonlive/idv-agent) runs ID document reading, liveness and 1:1 matching end to end if you want more than the on-device check.

## License

MIT. See `LICENSE`.
