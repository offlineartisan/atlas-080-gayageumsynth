# atlas-080-gayageumsynth

**Silk bridge** · Pluck strings through a resonant wooden body.

![Atlas 080 Silk bridge Deco Cabinet CLAP editor with Pluck, Bend, Damping and Bloom controls](docs/screenshot.png)

[More in Keys and strings](https://github.com/offlineartisan/gedk-atlas#keys-and-strings) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [dhilowitz/GayageumSynth](https://github.com/dhilowitz/GayageumSynth) (MIT) as a real-time stereo CLAP plugin (Instrument / Synth) with an embedded software-rendered Deco Cabinet UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Digital waveguide 12-string Korean gayageum synth

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-080-gayageumsynth/releases) page:

- **Linux (`x86_64`)**: `atlas-080-gayageumsynth-linux-x86_64.clap.tar.gz` — extract `atlas-080-gayageumsynth.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-080-gayageumsynth-macos-arm64.clap.tar.gz` — extract `atlas-080-gayageumsynth.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Editor

The **Deco Cabinet** panel uses GEDK’s native controls. Drag vertically to adjust a macro, hold Shift for finer changes, scroll to step, or right-click to restore its default.

## Build from Source

Use Rust 1.95+ and the [Atlas build kit](https://github.com/offlineartisan/gedk-atlas/tree/6544bfecb5038a3be0ee7e4e5ea670ba800785c5/build-kit) for the matching GEDK controls, DSP and fonts. From this checkout, run

```bash
git clone --depth 1 https://github.com/offlineartisan/gedk-atlas.git ../gedk-atlas
bash ../gedk-atlas/build-kit/build.sh .
```

The native CLAP file or Apple Silicon bundle is written to `dist/`. Mac builds are ad hoc signed.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
