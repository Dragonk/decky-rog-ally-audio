# LEGACY — EasyEffects-based audio plugin

> **This is the old audio approach and it is no longer recommended.**
> It drives **EasyEffects** (a Flatpak application) as the DSP host, which adds a second
> audio application to the path, duplicates volume handling and requires EasyEffects to be
> running for the tuning to apply.
>
> **Use [Ally Audio](https://github.com/Dragonk/decky-ally-audio) instead.** It runs the same official Dolby
> tuning on native PipeWire with no EasyEffects, keeps the volume keys acting after the
> DSP, adds microphone enhancement and ships a single Plasma tray applet.
>
> This directory is kept for history and for users who explicitly want the EasyEffects
> variant. Nothing here receives fixes.

## What is in here

| Path | Content |
|---|---|
| `main.py`, `plugin.json`, `package.json` | Decky Loader plugin (the old `ROG Ally Audio`) |
| `runtime/` | EasyEffects session controller and its four user units |
| `presets/` | four EasyEffects presets generated from the ASUS tuning |
| `scripts/`, `tests/` | packaging and tests for the old plugin |
| `assets/` | thumbnail |
| `install-ROG-Ally-Audio-*.sh` | old one-shot installer (KDE tray runtime) |
| `.github/` | CI/release workflows for the old plugin (inactive here, GitHub only reads `/.github`) |

## Installing the legacy variant (not recommended)

1. Install the **ROG Ally Audio** plugin from Decky Loader (release ZIP or **Install Plugin
   from URL**).
2. Open it in the Quick Access Menu. If EasyEffects is missing, the Setup panel offers
   **Install EasyEffects and configure**. The plugin installs the user Flatpak, the Gaming
   Mode/KDE runtime and the session handoff itself — no terminal is required.
3. Keep Ally Audio disabled while using it — two DSPs in one path invalidates any listening
   test and will sound wrong.

The old one-shot `install-ROG-Ally-Audio-0.1.13-auto-kde-tray.sh` remains as a manual
fallback for CLI-only setups.

To remove it later: disable the plugin in Decky Loader, then
`systemctl --user disable --now decky-rog-ally-audio-*`.
