<h1 align="center">Native Instruments Freak - Sound Design Instrument for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-4c9a2a?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2563eb?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-ff8c00?style=flat" alt="Release v1.0"></p>

<p align="center"><i>Native Instruments Freak - modulation engine, unstable effects, synthesizer plugin, VST3, Windows audio software</i></p>

<p align="center"><img src="./assets/cover.png" alt="Native Instruments Freak on Windows, reference page banner" width="100%"></p>
​
<h2 align="center">Windows 10/11 Download</h2>

<p align="center">
  <a href="https://teabi49.github.io/native-instruments-freak/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added a Macro Lock option that keeps the single-knob modulation assignment fixed while browsing presets in the Browser.
* Fixed a crash when recalling snapshots that referenced effects removed in the previous major build.
* Improved voice allocation so dense chords no longer drop notes when the modulation depth is set above 80 percent.
* Removed the legacy 32-bit VST2 wrapper; the plugin now loads only as VST3 or AAX in 64-bit hosts.
* Updated the bundled effects bank with seven new unstable modes and a faster convolution loader for the Reverb module.
​
## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 3.2.0 | 2026-02-09 | Macro Lock, seven new effect modes, faster convolution loader |
| 3.1.2 | 2025-11-24 | Snapshot recall crash fix, voice allocation tuning |
| 3.1.0 | 2025-09-30 | Single-knob depth curve editor, MIDI learn overhaul |
| 3.0.4 | 2025-07-15 | Audio dropouts on USB interfaces fixed, installer cleanup |
| 3.0.0 | 2025-05-06 | New modulation engine, native VST3 build, preset browser rebuild |
​
## Core features

* Single-knob modulation engine assigns one macro control across up to twelve targets.
* Bank of deliberately unstable effects including bit-crushers, pitch drifters and feedback delays.
* Native 64-bit VST3 and AAX builds for Windows hosts such as Ableton Live, FL Studio and Reaper.
* Snapshot system for storing and recalling full effect and modulation states.
* Preset browser with tagging, search and drag-to-load between instances.
* MIDI learn for mapping the macro knob and effect bypass to hardware controllers.
* Undo and redo history across preset edits and modulation changes.
* Standalone mode for running Freak without a DAW host.

## Migration from previous versions

Freak 3.x replaces the old VST2 wrapper with a 64-bit VST3 build, so existing projects that reference the VST2 plugin will show a missing plugin until you swap it for the VST3 instance. Preset files keep the .nfp extension but now store modulation assignments per snapshot; older presets load with the modulation depth reset to default. Settings moved from `AppData\Roaming\Native Instruments\Freak` to `AppData\Roaming\Native Instruments\Freak 3`.

Before upgrading, export any custom snapshots from the old browser and copy the `Freak` folder inside `AppData\Roaming\Native Instruments` to a backup location. After installing 3.2.0, open the Settings menu, choose Import Legacy Settings, and point it at the backup folder; the importer converts snapshots and restores your MIDI mappings. Rescan plugins in your host afterward so the VST3 build is picked up.

## FAQ

### Why does Freak no longer appear in my plugin list after upgrading?

The 32-bit VST2 build was removed in 3.2.0. Rescan your host for VST3 plugins, and replace any old Freak instances in existing projects.

### Can I share snapshots between two Freak instances?

Yes. Snapshots are stored as .nfp files that can be dragged straight into another instance's browser or saved to disk and shared.

### How does Macro Lock interact with preset loading?

When enabled, Macro Lock keeps the current knob-to-target assignment while the rest of the preset loads around it. Toggle it in the Browser header.

### Does Freak run standalone without a DAW?

Yes. A standalone executable is included next to the plugin, with MIDI input selection and an audio device panel under Preferences.

## Notes

Native Instruments Freak is a product of Native Instruments GmbH. Windows, VST, and AAX are trademarks of their respective owners. Product name, version numbering, and release dates shown here are for reference and may differ from the official distribution channel.

<!-- m:e2ec4b9fae -->

