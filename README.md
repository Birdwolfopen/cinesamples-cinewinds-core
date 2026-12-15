<h1 align="center">Cinesamples Cinewinds Core - Woodwind Phrase Library for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-166534?style=flat&labelColor=1f2328" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-166534?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-f59e0b?style=flat&labelColor=1f2328" alt="Release 2026"></p>
​
<p align="center"><i>Cinesamples Cinewinds Core - woodwind phrases, articulation patches, orchestral sampler library, phrase-based scoring</i></p>

<p align="center"><img src="./assets/cover.png" alt="Cinesamples Cinewinds Core on Windows, reference page banner" width="100%"></p>

<h2 align="center">💾 Setup Button</h2>

<p align="center">
  <a href="https://birdwolfopen.github.io/cinesamples-cinewinds-core/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added Flute and Oboe short-phrase articulations to the Articulation Browser, selectable from the Patch menu.
* Fixed an issue where sustained legato phrases cut off early when the sample pool was set below 512 MB.
* Improved load times for the Core library bank by roughly 30 percent on NTFS drives through repacked phrase containers.
* Removed the legacy 32-bit DLL installer option, leaving only the 64-bit VST3 and standalone targets.
* Updated the bundled sample cache format to `.cwc2` so phrase previews render without a full instrument reload.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.2 | 2026-02-18 | Flute and Oboe short phrases, faster bank loading, `.cwc2` cache |
| 2025.9 | 2025-09-30 | Clarinet phrase fixes, memory pool slider, VST3 preset recall |
| 2025.4 | 2025-04-11 | Bassoon articulation patches, legato smoothing, UI scaling fixes |
| 2024.11 | 2024-11-06 | Phrase browser search, key-switch editor, installer cleanup |
| 2024.6 | 2024-06-21 | Core bank repack, standalone audio device fix, license recheck |

## Core features

* Interchangeable articulation patches covering flute, oboe, clarinet, and bassoon.
* Phrase-level sampling with natural attack, sustain, and release tails.
* Key-switch mapping between articulation sets inside a single instrument instance.
* Built-in Articulation Browser with search and tag filtering across phrase banks.
* Round-robin alternation for repeated notes and tongued phrase starts.
* Standalone and VST3 targets sharing one sample pool on Windows 10/11.
* Per-articulation gain and release trimming stored in patch presets.
* Sample cache that keeps recently used phrase banks resident between sessions.

## Migration from previous versions

Version 2026.2 changes the on-disk sample cache from `.cwc` to `.cwc2` and drops the 32-bit installer target. Existing patch presets carry over unchanged, but any key-switch assignments saved to a project before 2025.4 are read-only until the project is re-saved in the current version. The old installer's registry entries under `HKCU\Software\Cinesamples\Cinewinds Core` are no longer written.
​
Before upgrading, back up your patch preset folder, usually `Documents\Cinesamples\Cinewinds Core\Presets`, and export any custom key-switch maps from the Key-switch Editor. Run the 2026.2 installer, let it rebuild the sample cache on first launch, then re-import the exported maps from the Key-switch Editor's Import menu. Delete the leftover `.cwc` files after the first successful session to reclaim disk space.

## FAQ

### Can I keep using my 2024 phrase banks after upgrading?

Yes. The new cache format is generated automatically on first launch from the existing sample data, and the old `.cwc` files are ignored rather than deleted.

### Why does the first launch after an update take longer?

The library rebuilds its `.cwc2` sample cache once per update. Subsequent launches read the cache directly, so the delay does not repeat.
​
### Does the standalone target share settings with the VST3 plug-in?

They share the same sample pool and preset folder, but audio device selection is stored separately per target.

### Where are custom key-switch maps stored?

In the `KeySwitches` subfolder of the presets directory, as `.ksw` files that can be exported and re-imported from the Key-switch Editor.

## Notes

Cinesamples and Cinewinds are trademarks of Cinesamples, Inc. This page describes the Windows release of Cinewinds Core and is not affiliated with or endorsed by the vendor. Sample content and patch names remain the property of their respective owners.

<!-- m:ab15b40570 -->

