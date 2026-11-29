# FIN-DSP Elektronika

**Free, modular live-visual (VJ) software — now being extended to Windows, macOS, and Linux.**

Elektronika Live is the intuitive free VJ software for visual performers. Create your own live video compositions using your Windows PC — just plug together modules from a list of over 30. It is also a MIDI video station: VJ with it, or add video MIDI events to a sequencer.

![Elektronika Live running on a modern Windows desktop](docs/images/elektronika-live.jpg)

This is a featured project of [FIN-DSP](https://fin-dsp.github.io/) — the music industry news and audio software discovery portal. Elektronika joins Tutka and our other featured projects as part of the FIN-DSP family.

## What it is

Elektronika is a modular live-visual environment. Think of it as a visual studio in the spirit of Propellerhead's Reason — but for video instead of audio. You patch modules together to build a live video rig: video players, mixers, renderers, 2D and 3D effects, audio in and out, MIDI, a sequencer, automix, mapping, and FreeFrame plugins.

- **30+ modules** — video players, mixers, renderers, 2D effects, 3D effects, audio in/out, MIDI, sequencer, automix, mapping, FreeFrame.
- **Reason-like patching** — simple but powerful. Plug modules together for endless combinations.
- **Built-in sequencer** — with presets and playlists of presets.
- **MIDI and keyboard mapping** — play video like an instrument. Software MIDI devices, DAW connection (Ableton).
- **OSC support** — modular real-time video with OSC query features.
- **Record your output** — with OBS (Open Broadcaster).

![The Elektronika main window, annotated](docs/images/main-interface.jpg)

## FreeFrame plugins

Elektronika hosts classic FreeFrame 1.0 plugins through its FreeFrame module — a 2D-effect wrapper with one video in and one video out. Pick an effect from a dropdown, tweak its parameters with 16 dials, bypass switch.

FreeFrame is an open-source, cross-platform real-time video-effects plugin API for VJ software, so one plugin works in many VJ hosts. Plugin sources include Pete Warden's 45 plugins, Syzygy Stripshow, IntrinsicFX, and more.

## The FIN-DSP vision

Elektronika is not a revival. Its author, **Renan Jegouzo** (Aestesis), has been building it since **1998** and is still quietly maintaining it — last update February 2026. What FIN-DSP is doing is bringing it to greater awareness, bringing in more developers, and extending it.

- **Port to macOS and Linux** — Elektronika is Windows-only today. The goal is a working build on all three platforms.
- **Modernize the build** — the project currently builds with old Visual Studio solution files only, with no documented build process. A CMake build and documented setup are part of the plan.
- **UI improvements** — making it look and feel like professional, modular VJ software.
- **More developers, more support** — opening the project up so a wider community can contribute.

## Get started

**Download the latest build (v2.76, Windows):**

- [elektronika 2.76 (.msi)](https://raw.githubusercontent.com/aestesis/elektronika/master/builds/elektronika-276.msi)

**Video tutorials:**

- First run walkthrough — [Getting Started with Elektronika, by Mick Swanson](https://www.youtube.com/watch?v=-9HVqixQ63s)
- Full tutorial series — [Elektronika Tutorials, by Alpha Tango Video (12 videos)](https://www.youtube.com/playlist?list=PL2pqzZLi_Zz6ifPnkNQwhqvGXPnOWWub0)
- Video sample — ["4 my bubu" by Renan Jegouzo (Dailymotion)](http://www.dailymotion.com/video/x3ep4o)

**Community and help:**

- [Facebook user group](https://www.facebook.com/groups/60437271717/)
- [Help and useful info (Facebook notes)](https://www.facebook.com/notes/aestesis-elektronika/useful-info-read-me/10151649638106718)
- [Aestesis web site](http://aestesis.org/)

## Contributing

Developers welcome — especially if you work on macOS or Linux, or on build tooling and UI. The port and the modernization are the work. Open an issue to say what you want to take on.

## Credits and license

Elektronika was created by **Renan Jegouzo** ([Aestesis](http://aestesis.org/)), © 1998. This fork is maintained by FIN-DSP with the author's work at its core. License: **Apache-2.0**.

Original project: [aestesis/elektronika](https://github.com/aestesis/elektronika)
