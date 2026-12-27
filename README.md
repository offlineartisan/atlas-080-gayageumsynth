# atlas-080-gayageumsynth

Digital waveguide 12-string Korean gayageum synth

## Background

Built from [dhilowitz/GayageumSynth](https://github.com/dhilowitz/GayageumSynth) (MIT) as a real-time stereo CLAP plugin (Instrument / Synth) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-080-gayageumsynth/releases) page:

- **Linux (`x86_64`)**: `atlas-080-gayageumsynth-linux-x86_64.clap.tar.gz` — extract `atlas-080-gayageumsynth.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-080-gayageumsynth-macos-arm64.clap.tar.gz` — extract `atlas-080-gayageumsynth.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=80 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_080_gayageumsynth.so` to `atlas-080-gayageumsynth.clap`.
On macOS, package `target/release/libatlas_080_gayageumsynth.dylib` into `atlas-080-gayageumsynth.clap/Contents/MacOS/atlas-080-gayageumsynth`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
