# atlas-042-juce-plugins

**Mix bus** · Shape mix bus compression with a linked detector.

![Atlas 042 Mix bus CLAP editor with Input, Attack, Release and Ceiling controls](docs/screenshot.png)

[More in EQ and dynamics](https://github.com/offlineartisan/gedk-atlas#eq-and-dynamics) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [jcurtis4207/Juce-Plugins](https://github.com/jcurtis4207/Juce-Plugins) (MIT) as a real-time stereo CLAP plugin (Audio Effect) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — 12 mixing/FX plugins (Clipper, Comp, De-esser, MultiBandComp, Tilt-EQ, etc.)

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-042-juce-plugins/releases) page:

- **Linux (`x86_64`)**: `atlas-042-juce-plugins-linux-x86_64.clap.tar.gz` — extract `atlas-042-juce-plugins.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-042-juce-plugins-macos-arm64.clap.tar.gz` — extract `atlas-042-juce-plugins.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=42 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_042_juce_plugins.so` to `atlas-042-juce-plugins.clap`.
On macOS, package `target/release/libatlas_042_juce_plugins.dylib` into `atlas-042-juce-plugins.clap/Contents/MacOS/atlas-042-juce-plugins`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
