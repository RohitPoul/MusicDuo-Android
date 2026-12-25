<div align="center">
  <img src="assets/logo.svg" alt="MusicDuo logo" width="120" height="120" />
  <h1>MusicDuo</h1>
  <p><strong>An offline-first audiophile music player for Android with a 64-bit DSP engine, FFmpeg Hi-Res decoding, EBU R128 ReplayGain, AutoEq import, and 20 independent queues.</strong></p>

  <p>
    <img src="https://img.shields.io/badge/Platform-Android%208.0%2B-3DDC84?style=flat-square&logo=android&logoColor=white" alt="Android 8.0+" />
    <img src="https://img.shields.io/badge/Kotlin-2.5.0-7F52FF?style=flat-square&logo=kotlin&logoColor=white" alt="Kotlin 2.5.0" />
    <img src="https://img.shields.io/badge/Media3-1.11.2-4285F4?style=flat-square" alt="Media3 1.11.2" />
    <img src="https://img.shields.io/badge/Audio-64--bit%20DSP%20%7C%2032--bit%20Float-9B8DFF?style=flat-square" alt="64-bit DSP and 32-bit Float PCM" />
    <img src="https://img.shields.io/badge/Status-v0.1.0--alpha-FF8E88?style=flat-square" alt="v0.1.0-alpha" />
  </p>

  <p>
    <a href="#why-musicduo">Why MusicDuo</a> ·
    <a href="#audio-engine--dsp">Audio Engine</a> ·
    <a href="#library-lyrics--tools">Library & Tools</a> ·
    <a href="#privacy--permissions">Privacy</a> ·
    <a href="#tech-stack">Tech Stack</a> ·
    <a href="#build">Build</a>
  </p>
</div>

---

## Why MusicDuo

Most local Android music players force a trade-off: either a barebones player with no serious audio tools, or a cluttered player from 2015 buried under dated menus and ad banners.

**MusicDuo** pairs a **modern Jetpack Compose Material 3 interface** with an **engineer-grade audio pipeline**—built strictly around local files you own, with no accounts, no ads, and no telemetry.

---

## Audio Engine & DSP

Every processing stage runs on **64-bit floating-point (`Double`)** math before handing **32-bit Float PCM** to Media3's audio sink. All DSP modules default to **OFF** so playback starts bit-clean until you enable them.

| Feature | Details |
| :--- | :--- |
| **FFmpeg Hi-Res Decoding** | Prefers native `nextlib-media3ext` FFmpeg decoders (`EXTENSION_RENDERER_MODE_PREFER`) with decoder fallback for full-precision **24-bit / 32-bit** FLAC, ALAC, WavPack, APE, AIFF, WMA, Opus, Vorbis, AC3, DTS, and more. |
| **64-Bit Forwarded DSP Pipeline** | Intercepts decoded PCM *before* `DefaultAudioSink` chooses its output path—so EQ, Auto-Preamp, Crossfeed, and ReplayGain run identically on **16-bit, 24-bit, 32-bit, and Float** streams without disabling 32-bit float output. |
| **Graphic & Parametric EQ** | **10-band, 15-band, and 31-band Graphic EQ** plus a **16-band Parametric EQ** (Peaking, Low Shelf, High Shelf, Low Pass, High Pass) with live magnitude-response graphing and **True Bypass**. |
| **Auto-Preamp & Bass Warmth** | Computes exact peak positive boost across the full log spectrum *and* every filter center/neighborhood (even ultra-narrow Q peaks) to prevent clipping, plus an independent 75 Hz low-shelf bass boost. |
| **Headphone Crossfeed** | Built-in stereo crossfeed presets (**Default**, **C.Moy**, **J.Meier**) with configurable cutoff frequency and feed level for natural speaker-like imaging on headphones/IEMs. |
| **AutoEq Import** | Directly imports standard **AutoEq / Equalizer APO `.txt`** headphone & IEM profiles into the 64-bit Parametric or Graphic EQ engine (with strict finite-value validation). |
| **True EBU R128 / ITU-R BS.1770-4 ReplayGain** | Pure-Kotlin 64-bit loudness scanner with exact channel-mask speaker weights, 400 ms gating blocks (75% overlap), Track / Album / Smart modes, and clipping prevention. |
| **Live Signal Telemetry** | Shows active decoder name, sample rate, bit depth, channel count, output encoding, and DSP pipeline status right inside the player. |

---

## Library, Lyrics & Tools

- **20 Independent Playback Queues:** Musicolet-style persisted queues via Room. Keep separate queues for albums, workouts, commutes, or audiobooks—each remembers its own track list, index, exact millisecond position, shuffle state, and repeat mode.
- **Universal Local Format Support:** Scans internal storage and SD cards for **MP3, FLAC, OPUS, OGG, M4A, AAC, ALAC, WAV, MKA/WebM, AMR, MIDI, WMA, APE, WavPack (`.wv`), AIFF, and DSD**.
- **Built-In Tag & Cover Editor (`AudioTagPatcher`):** Edit metadata and front cover art directly in your local files (supports ID3 and FLAC/Vorbis tags) without leaving the app.
- **Synced Lyrics + Offline Auto-Sync Analyzer:**
  - Extracts embedded lyrics and parses local LRC files.
  - **100% offline DSP Lyrics Auto-Sync:** Decodes audio into 50 ms full-band and vocal-band (300 Hz–3.4 kHz) RMS frames, then cross-correlates your LRC timestamps against the vocal envelope across `±15s` to fix out-of-sync lyrics with zero AI and zero cloud calls.
  - **Optional Web Lyrics (LRCLIB):** Strictly opt-in and only runs when you enable it and manually tap Search.
- **Local Wi-Fi Google Cast:** Built-in zero-dependency HTTP/1.1 streaming server with RFC 9110 byte-range (`206`/`416`) seeking. Scopes 128-bit capability tokens strictly to the active Cast session, binds only to your LAN IPv4 interface (never `0.0.0.0`), and revokes access immediately on disconnect.
- **Six Curated Themes & Generative Posters:** **Pastel Cream**, **iPhone Glass**, **iPhone Midnight**, **AMOLED Black (`#000000`)**, **Pastel Matcha**, and **Pastel Dusk**—plus 5 generative artwork styles (*Vinyl Sleeve*, *Retro Cassette*, *Liquid Aurora*, *Swiss Poster*, *Sound Ripple*) for tracks without embedded art.
- **Portable `.musicduo.json` Backup:** Android Auto Backup is intentionally disabled (`allowBackup="false"`) so device-bound MediaStore IDs never corrupt after restore. Export and import your global preferences, 64-bit DSP settings, and fingerprint-matched per-song profiles in a clean JSON bundle.
- **Extras:** Sleep timer, per-song custom DSP/ReplayGain profiles, playback speed control, smart playlists, folder browser, bookmarks, and Material 3 playback controls.

---

## Privacy & Permissions

MusicDuo is **offline-first** with no analytics, no ads, and no background network activity.

| Permission | Why It Exists |
| :--- | :--- |
| `READ_MEDIA_AUDIO` / `READ_EXTERNAL_STORAGE` | Scans local music files on internal storage and SD cards. |
| `WRITE_EXTERNAL_STORAGE` *(Android 8–9 only)* | Direct tag and cover-art editing on legacy Android versions. |
| `INTERNET` | **Strictly opt-in.** Used *only* when you enable Web Lyrics (LRCLIB) and manually tap Search. |
| `ACCESS_LOCAL_NETWORK` *(Android 17+)* | Optional local Wi-Fi streaming to Google Cast / Chromecast receivers. |
| `FOREGROUND_SERVICE_MEDIA_PLAYBACK` / `POST_NOTIFICATIONS` / `WAKE_LOCK` | Reliable background playback, lock-screen controls, Bluetooth, and Android Auto. |

---

## Tech Stack

- **Language & Build:** Kotlin `2.5.0`, AGP `9.1.0`, KSP `2.3.16`, `minSdk 26` / `targetSdk 37`
- **UI & Navigation:** Jetpack Compose (BOM `2026.12.00`), Material 3, Navigation 3, Coil 3, Palette
- **Playback & Audio:** Jetpack Media3 `1.11.2` (ExoPlayer, `MediaLibraryService`, Cast), `nextlib-media3ext` (FFmpeg), custom `HiRes64BitAudioProcessor` & `EbuR128LoudnessMeter`
- **Persistence:** Room `2.8.5` (multi-queues, playlists, song stats, bookmarks, folder rules, per-song profiles) & DataStore `1.3.0`

---

## Build

> **Note:** Source code is being published progressively. Once cloned, build and run unit tests with:

```powershell
.\gradlew.bat assembleDebug testDebugUnitTest
```
