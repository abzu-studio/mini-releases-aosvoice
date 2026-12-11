<div align="center">

# aosvoice

**Push-to-talk control of the desktop through Claude.**<br>
The voice of [Agent OS](https://github.com/abzu-studio/agent-os), on its own.

[![Release](https://img.shields.io/github/v/release/abzu-studio/mini-releases-aosvoice?label=release&color=3341c9&style=flat-square)](https://github.com/abzu-studio/mini-releases-aosvoice/releases/latest)
[![Signed](https://img.shields.io/badge/builds-signed-3341c9?style=flat-square)](https://github.com/abzu-studio/agent-os/blob/main/docs/supply-chain.md#tool-releases)
[![Rust](https://img.shields.io/badge/rust-LTO-0c1117?style=flat-square)](https://github.com/abzu-studio/agent-os/tree/main/tools/crates/aosvoice)
[![License: MIT](https://img.shields.io/badge/license-MIT-0c1117?style=flat-square)](LICENSE)

[Install](#install) · [Releases](https://github.com/abzu-studio/mini-releases-aosvoice/releases) · [Agent OS](https://github.com/abzu-studio/agent-os) · [Issues](https://github.com/abzu-studio/agent-os/issues)

</div>

Talk to Agent OS. Hold **Super+Space** and speak, or tap it, speak, and tap
again. Claude does it and answers aloud. Part of the `claude` module: voice
drives Claude Code's streaming session, so it installs with it.

- **Hearing:** on this machine, one model: Parakeet TDT 0.6B v3 (int8,
  ONNX Runtime) on the CPU, so the GPU stays free for games. English,
  Spanish and 23 more European languages, detected per sentence.
- **Doing:** Claude Code (`claude -p`, your subscription) with the Agent OS
  MCP server, `aosvoice mcp`: workspaces, windows, launching apps, volume
  and mic, media, Bluetooth, theme and light/dark, system load. Plus web
  search. Nothing else: no shell, no file edits. A session within ten
  minutes of the last resumes the conversation.
- **Speaking:** Kokoro 82M (ONNX Runtime, CPU), phonemes from espeak-ng
  (English, or Latin American Spanish by the reply). One voice of its own in
  both languages: a blend of Kokoro voices, overridable in
  `~/.config/aosvoice/voice` (default `af_kore:0.6 af_nicole:0.25 am_fenrir:0.15`).
  Claude tags each reply's mood (calm, warm, upbeat, serious), which sets the pace.
- **Look:** no window. Light runs along the screen's edges: it breathes with
  your voice while listening, gathers to the bottom while transcribing, two
  comets circle while Claude thinks, a fast flash and a chip naming
  the action when it acts, and sound waves on the bottom edge while it
  talks, under a caption. Clicks pass through.

![speaking](preview.png)

## Cost

Nothing runs until the key is pressed: the press starts `aosvoice daemon`,
which exits a minute after the last exchange, unloading the models and
ending Claude. The overlay's surfaces exist only while voice is active.
While active: about 1 GB RAM (1.2 GB at peak) for Parakeet and Kokoro, no GPU, and
the overlay redraws at the display's rate on the CPU.

## Module

`aostalk` sits on the modules workspace (Super+`): the live state, the
conversation so far, and settings for the voice, the Claude model and spoken or text-only replies. Settings live in
`~/.config/aosvoice/config` and apply at the next key press; the daemon
writes state and log to `$XDG_RUNTIME_DIR/aosvoice/`, which aostalk watches
with inotify, so it idles at zero CPU.

![aostalk](aostalk.png)

## Pieces

- `aosvoice down|up|cancel`: key events (Hyprland binds), starting the daemon if needed.
- `aosvoice mcp`: the MCP server (stdio).
- `aosvoice speak TEXT`: say a line in the configured voice.
- `--preview FILE.ppm PHASE`, `--tts FILE TEXT`, `--stt FILE`: checks. The
  preview draws over `AOSVOICE_BG` (a P6 PPM screenshot) at clock `AOSVOICE_T`.
- Models (1 GB) come from the `fetch` list into `~/.local/share/aosvoice/` (install.sh).
- Packages: onnxruntime-cpu, espeak-ng.

## Install

In [Agent OS](https://github.com/abzu-studio/agent-os) it is already there. On its own, on any x86-64 Linux with
a Wayland desktop: download the latest release, check its signature against
the Agent OS release key, and put it on your `PATH`.

```sh
u=https://github.com/abzu-studio/mini-releases-aosvoice/releases/latest/download
curl -fLO $u/aosvoice-x86_64.tar.gz -fLO $u/SHA256SUMS -fLO $u/SHA256SUMS.sig
curl -fLo release-signers https://raw.githubusercontent.com/abzu-studio/agent-os/main/.github/release-signers
ssh-keygen -Y verify -f release-signers -I release@agent-os -n file -s SHA256SUMS.sig < SHA256SUMS && sha256sum -c SHA256SUMS
tar xf aosvoice-x86_64.tar.gz && install -Dm755 -t ~/.local/bin aosvoice/aosvoice
```

## Source

This repository is a read-only mirror of
[`tools/crates/aosvoice`](https://github.com/abzu-studio/agent-os/tree/main/tools/crates/aosvoice), updated on every change
to it. Issues, ideas and pull requests go to [Agent OS](https://github.com/abzu-studio/agent-os).
