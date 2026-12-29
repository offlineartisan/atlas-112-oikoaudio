# atlas-112-oikoaudio

**Painted filter** · Draw a spectral filter and add wow.

![Atlas 112 Painted filter CLAP editor with Root, Width, Wow and Depth controls](docs/screenshot.png)

[More in EQ and dynamics](https://github.com/offlineartisan/gedk-atlas#eq-and-dynamics) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [oikoaudio/oikoaudio](https://github.com/oikoaudio/oikoaudio) (Apache-2.0) as a real-time stereo CLAP plugin (Sampler / MIDI / Utility) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Rust monorepo with Weft (MIDI-playable drawable spectral filter), Wow (wow/flutter) & Inton (microtuning)

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-112-oikoaudio/releases) page:

- **Linux (`x86_64`)**: `atlas-112-oikoaudio-linux-x86_64.clap.tar.gz` — extract `atlas-112-oikoaudio.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-112-oikoaudio-macos-arm64.clap.tar.gz` — extract `atlas-112-oikoaudio.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=112 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_112_oikoaudio.so` to `atlas-112-oikoaudio.clap`.
On macOS, package `target/release/libatlas_112_oikoaudio.dylib` into `atlas-112-oikoaudio.clap/Contents/MacOS/atlas-112-oikoaudio`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
