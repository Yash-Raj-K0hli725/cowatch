# CoWatch

**Watch videos together, in sync, from anywhere.**

CoWatch is a native Android watch-party app built entirely with **Kotlin** and **Jetpack Compose**. A host creates a party, uploads a video straight from their device, and the backend turns it into an HLS stream that everyone in the room can play back together.

![Kotlin](https://img.shields.io/badge/Kotlin-2.4-7F52FF?logo=kotlin&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-Material%203-4285F4?logo=jetpackcompose&logoColor=white)
![Hilt](https://img.shields.io/badge/DI-Hilt-34A853)
![Ktor](https://img.shields.io/badge/Networking-Ktor%203-087CFA)
![Media3](https://img.shields.io/badge/Player-Media3%20ExoPlayer-FF6F00)
![Min SDK](https://img.shields.io/badge/minSdk-24-green)
![Target SDK](https://img.shields.io/badge/targetSdk-37-green)

---

## Highlights

- **Large-file streaming upload with live progress.** Videos are piped from the `ContentResolver` straight into a Ktor `ChannelWriterContent` body, so even a multi-hundred-MB file never loads fully into memory. Byte-level progress is pushed through a `StateFlow` and shown as an animated percentage and progress bar.
- **Presigned-URL upload pipeline.** The app creates a room via REST, receives a presigned `upload_url`, `PUT`s the video directly to object storage, then notifies the backend (`/upload/complete/{roomId}`) to start processing. The API server never has to relay the file itself.
- **Type-safe, centralized networking layer.** A generic `Konnect<T>` wrapper around a shared Ktor `HttpClient` returns a sealed `XD<T>` result (`Succezz` / `XError` / `Loading`). It parses server error payloads and maps them, along with offline errors (`UnknownHostException`), to messages users can read, so callers never deal with raw exceptions.
- **MVVM with unidirectional data flow.** Hilt-injected ViewModels expose immutable `StateFlow`s. Composables collect them with `collectAsStateWithLifecycle()`, and screen state is modeled as a sealed `UI<T>` hierarchy (`IDLE`, `Loadin`, `Response`, `Message`).
- **Type-safe navigation.** Uses Navigation Compose with `@Serializable` route objects (`composable<ProcessEngine>` + `toRoute()`), so arguments are checked at compile time instead of passed as strings.
- **Custom animated toast system.** A global, flow-driven notification component (`Toaster`) with Warning / Success / Alert variants. It uses a combined slide + scale + fade spring-like animation (custom cubic-bezier easing) and dismisses itself.
- **Environment-aware builds.** `BASE_URL` is injected per build type through `BuildConfig` from `local.properties` (LOCAL for debug, PROD for release), so secrets and endpoints stay out of source control. Release builds use R8 minification and resource shrinking.
- **Modern Android platform APIs.** Edge-to-edge UI, the Photo Picker (`PickVisualMedia.VideoOnly`), no storage permissions needed, and a scoped network security config.
- **Custom design system.** Hand-built Compose components (custom dashed-border `Modifier`, reusable button), a custom color palette, and bundled Inter/Lato typography.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Language | Kotlin 2.4, Coroutines, Flow |
| UI | Jetpack Compose, Material 3, Compose Animation |
| Architecture | MVVM, Repository pattern, Unidirectional data flow |
| Dependency Injection | Dagger Hilt (+ KSP) |
| Networking | Ktor Client 3 (Android/OkHttp engines, Content Negotiation, Logging, WebSockets) |
| Serialization | Gson, kotlinx.serialization (navigation routes) |
| Media | Jetpack Media3 / ExoPlayer with HLS support |
| Navigation | Navigation Compose (type-safe routes) |
| Build | Gradle Kotlin DSL, Version Catalogs, R8 |

---

## Architecture

```
app/src/main/java/com/cranoxz/streamroom
├── core
│   ├── domain          # Sealed UI states, upload progress model + progress StateFlow
│   ├── navigations     # NavHost + @Serializable type-safe routes
│   └── network         # Shared Ktor client + generic Konnect<T> request wrapper
├── data/remote
│   ├── model           # Sealed XD<T> result type, request/response DTOs
│   └── repository      # PartyRepositoryImpl: create room, streaming upload, upload-complete
├── lobby               # Create-party screen (name + video picker) + ViewModel
├── processEngine       # Upload/processing screen with live progress + Hilt ViewModel
├── room                # Watch room: Media3 PlayerView + ExoPlayer lifecycle
├── toaster             # Global animated toast notifications
├── ui                  # Theme, typography, reusable components
└── util                # Media helpers (file name/size from content URIs), colors
```

### Party creation flow

```
Lobby ──(validate name + video)──▶ ProcessEngine screen
                                        │
                                        ├─ POST api/room/create        → room_id, upload_url
                                        ├─ PUT  upload_url (streamed)  → live % progress via StateFlow
                                        └─ PUT  api/room/upload/complete/{room_id}
                                                    │
                                                    ▼
                                    Backend transcodes → HLS → Watch Room (ExoPlayer)
```

---

## Getting Started

### Prerequisites
- Android Studio (recent stable or newer)
- JDK 11+
- A running CoWatch backend

### Setup
1. Clone the repository:
   ```bash
   git clone https://github.com/Yash-Raj-K0hli725/CoWatch.git
   ```
2. Add your backend URLs to `local.properties` in the project root:
   ```properties
   LOCAL=http://10.0.2.2:8080/
   PROD=https://your-production-host/
   ```
3. Open the project in Android Studio, sync Gradle, and run the `app` configuration.

---

## Roadmap

- [x] Party creation with name validation
- [x] Device video picker and streamed upload with live progress
- [x] Upload-complete handshake with backend
- [ ] Join a party by room code
- [ ] HLS playback in the watch room
- [ ] Real-time play/pause/seek sync over WebSockets
- [ ] In-room chat and presence

---

## Resume Bullet Points

> Short, factual descriptions of this project for a resume or portfolio.

- Built **CoWatch**, a native Android watch-party app in **Kotlin + Jetpack Compose**, following **MVVM** with **Hilt** dependency injection, **Coroutines/Flow**, and type-safe **Navigation Compose**.
- Built a **memory-efficient streaming video upload** with Ktor `ChannelWriterContent`. Files are piped directly from the `ContentResolver` to **presigned storage URLs**, and **real-time byte-level progress** is shown through `StateFlow`.
- Designed a **generic, type-safe networking layer** (`Konnect<T>`) over Ktor that returns sealed result types and turns HTTP and connectivity failures into messages users can read.
- Built a **3-step upload pipeline** (create room → direct-to-storage upload → completion callback), so the backend can transcode to **HLS** for playback with **Media3 ExoPlayer**.
- Built a **reusable animated notification system** and custom Compose components (custom `Modifier`s, theming, typography) for a consistent dark UI.
- Set up **per-environment builds** with `BuildConfig` fields read from `local.properties`, **R8** minification and resource shrinking, and Gradle **Version Catalogs**.
