<h1 align="center">Output Analog Strings - Cinematic String Instrument for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-2ea44f?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1f6feb?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-f59e0b?style=flat" alt="Version 2026"></p>

<p align="center"><i>Output Analog Strings - analog strings, Kontakt instrument, cinematic pads, synth strings, modulation engine</i></p>

<p align="center"><img src="./assets/cover.png" alt="Output Analog Strings on Windows, reference page banner" width="100%"></p>

<h2 align="center">📀 Click to Install</h2>

<p align="center">
  <a href="https://olga-alekseev.github.io/output-analog-strings/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added a per-layer tape saturation stage in the Modulation panel with three deck profiles and independent drive and mix controls.
* Fixed a voice-stealing bug that dropped the release tail when more than 48 notes were held with the ensemble engine enabled.
* Improved sample streaming so large multi-layer patches load roughly 30 percent faster from the library browser.
* Removed the legacy 32-bit standalone host, leaving the VST3 and AAX plug-ins as the supported targets.
* Updated the bundled Kontakt dependency check to accept Kontakt 7.10 and later without a re-scan prompt.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.3 | 2026-02-18 | Tape saturation stage, faster patch loading, release tail fix |
| 2026.2 | 2026-01-07 | New analog bow articulations, browser tag filters, preset sort fix |
| 2026.1 | 2025-11-12 | Modulation matrix redesign, LFO sync modes, MIDI learn mapping |
| 2025.4 | 2025-09-03 | Oscillator drift controls, 12 new pads, installer cleanup |
| 2025.3 | 2025-07-22 | Ensemble engine CPU reduction, AAC preview export, crash fix |

## Core features

* Layers analog string ensemble recordings with three synth oscillator sections in a single patch.
* Ships an eight-slot modulation matrix routing LFOs, envelopes, and velocity to any parameter.
* Includes a built-in ensemble engine with per-voice detune, spread, and bow noise controls.
* Provides a dual filter section with ladder and state-variable models plus key tracking.
* Supports drag and drop assignment of modulation sources directly onto front-panel knobs.
* Stores patches as .oaspreset files with snapshots for up to 16 variations per instrument.
* Runs as VST3 and AAX plug-ins inside 64-bit Windows hosts on Windows 10 and 11.
* Exposes global tuning, polyphony, and voice-steal settings in the Settings panel.

## Migration from previous versions

Version 2026.3 drops the 32-bit standalone host and moves user settings from the old ProgramData folder to the per-user AppData location. Patches saved as .oasbank in 2025.x releases are read-only in the new browser and must be re-saved as .oaspreset. The browser tag filters from 2026.2 are preserved, but custom tags attached to old banks are not carried over automatically.

Before upgrading, open the browser, select each bank, and use Export Presets to write .oaspreset copies to a folder outside the library. Then run the 2026.3 installer, launch the plug-in once, and use Import Presets in the browser menu to bring those files back in. A backup of the old settings folder is kept as OutputAnalogStrings_Backup in Documents.
​
## FAQ

### Can I run the ensemble engine and synth oscillators on separate MIDI channels?

Yes. Each of the eight layers has its own MIDI channel field in the Layer panel, so you can drive strings from one track and oscillators from another inside the same instance.

### What happens to my old .oasbank libraries after upgrading to 2026.3?

They load read-only. Open the bank, then use Export Presets to write the contents as .oaspreset files, which the current browser reads and edits normally.

### Does the modulation matrix support more than one destination per source?

Yes. A single LFO or envelope can be assigned to several destinations, each with its own depth and polarity in the matrix rows.

### How large is the full sample library on disk?

The complete installed library takes about 14 GB, and the installer allows selecting individual layer groups if you want to reduce that footprint.
​
## Notes

Output Analog Strings is a product of Output, and Kontakt is a product of Native Instruments. Product names and trademarks are the property of their respective owners. Feature availability can differ between plug-in formats and host applications, so check the release notes for your format before upgrading.

<!-- m:c8734eaad0 -->

