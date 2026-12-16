**[Download the latest release](https://github.com/fullbann/undertow/releases/latest)**

# Undertow

**Presets in the MPC's PRESET menu, in folders (new in 1.6.3).** The factory presets also come as MPC preset files (`Presets/NNN-Folder-Name.xpl`), so they show in the MPC's own PRESET menu sorted into folders, as well as on the plugin's own screen. On its first load the plugin points these files at wherever it was installed, so they work from an SD card, the SSD or internal storage. Restart the MPC once after installing so it finds them.

![Undertow presets in the MPC's PRESET menu](docs/screen-presets.png)


An altered stereo delay for Akai MPC / Force standalone, by Fullban. Built with the MPC Plugin SDK.

![Undertow 1.6.2 on an MPC XL](docs/screenshot-xl.png)

Four modes (Analogue, Tape, Lo-Fi, Reverse) with **Time, Sync** (tempo divisions), **Repeats** (up to runaway feedback), **Tone, Degrade, Spread, Mix** and a **Tails** switch that lets echoes ring out or cuts them with the input. Nine factory presets.

### New in 1.6.2
* New skin: brass knobs over the guitar-and-carriage photos, lit Mode buttons, a slide Tails switch, a Sync drop-down with the current tempo under it, and an ECHO VU meter.
* **Silent when idle**: the tape/analogue hiss now follows the sound, so Undertow makes no noise of its own when nothing is playing.
* **Output** knob (-12 to +12 dB, default +6 dB, with a soft ceiling so it cannot clip) and a **Noise** knob for the hiss level (50 % = as before).
* Lo-Fi uses a mu-law style crush, so fading echoes keep their shape instead of breaking into crackle.
* Built with MPC Plugin SDK 1.2. Old projects load as before (new parameters are appended).

Inspired by the general idea of "altered delay" pedals (a DigiTech Obscura-style feature set). It is an original implementation and is **not affiliated with or endorsed by DigiTech/HARMAN or anyone else**.

## Install

* **Open MPC catalog** (root-modded devices): install from the catalog page, or unzip the release zip and run `install.sh`.
* **Official route** (MPC OS 3.10.1+, Preferences → Enhancements (Beta) → Enable Enhancements and VST2 Support): copy the `Fullban - VST - Undertow` folder from the release into a `VST2 Plugins` folder on a drive.

## Build

```
release/build.sh
```

## Status (honest notes)

* Passes the SDK host-simulator tests and catalog checks. Not benchmarked for CPU on a device yet.
* Parameter positions are fixed from 1.0.0 (new parameters are appended only).

## Licence

MIT, see `LICENSE`; SDK files see `LICENSE-SDK` and `THIRD_PARTY.md`.

Made by Fullban · built with Claude
