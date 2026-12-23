<!-- Generated from docs/guide/Release-v2.0.0.md; run tools/build_wiki.py. -->

# Pandora Station v2.0.0

Watch your agent work in the built-in Code workspace and try a running build in Visual Monitor. **Mothlight** is an early playable 2D game that HarleyQwen built during development.

![Mothlight running in Visual Monitor](https://raw.githubusercontent.com/willmakes1/Pandora-Station/main/assets/docs/mothlight.png)

## Downloads

| Package | Setup |
| --- | --- |
| [Windows x64 + WSL2](https://github.com/willmakes1/Pandora-Station/releases/download/v2.0.0/Pandora-Station-Windows-v2.0.0.zip) | Extract the ZIP and run `Pandora.cmd`. [Windows guide](Installation) |
| [macOS 13+ · Apple silicon or Intel](https://github.com/willmakes1/Pandora-Station/releases/download/v2.0.0/Pandora-Station-macOS-v2.0.0.zip) | Native Python 3.12 and `bash Pandora.command setup`. [Mac guide](macOS) |
| [Source](https://github.com/willmakes1/Pandora-Station/releases/download/v2.0.0/Pandora-Station-Source-v2.0.0.zip) | [Run from source](Installation#run-from-source) |

[Checksums and release files](https://github.com/willmakes1/Pandora-Station/releases/tag/v2.0.0) · [First session](Getting-Started)

A new installation starts with a clean agent. Choose your own local model. Mothlight appears in the documentation only. [Orbit Garden](Orbit-Garden) is an example project you can import.

## What's new

- **[Code](Code-Workspace)** follows file reads and writes. Inspect the console, review changes and run a saved revision.
- **[Visual Monitor](Code-Workspace#visual-monitor)** opens supported live previews and keeps a local history of captures. Take control to try a build yourself.
- **[Harness](Home#how-the-pieces-fit)** tracks saved observations and project revisions, checks tool arguments and can retry eligible rejected requests.
- **[Agent workspace](Using-Pandora)** gives the model stream a full column. Attachments share a menu and queued updates live beside conversation history in Memory.
- **[Workspace tools](Code-Workspace)** include OpenCV for image processing in newly provisioned Linux workspaces.

## Upgrading

[Export a private backup](Agent-Profiles) before changing installations. Close the app before setup and keep the existing data folder, workspace and model cache. An existing profile keeps its saved settings. Check **Code → Runtimes** for optional tools your older workspace may need.

## Release history

For a new installation, see the [current packages](Installation). The pages below describe older builds. Some controls and setup instructions have changed.

| Version | Reference |
| --- | --- |
| v1.2.1 | [Maintenance update to the 1.2 series](Release-v1.2.0#maintenance-update) |
| v1.2.0 | [Code workspace and sharing](Release-v1.2.0) |
| v1.1.0 | [Profiles and project management](Release-v1.1.0) |
| v1.0.0 | [Independent agents and backups](Release-v1.0.0) |
| v0.3.0 | [Hardware profiles and web access](Release-v0.3.0) |
| v0.2.1 | [Mac support](Release-v0.2.1) |
| v0.2.0 | Early public release |
| v0.2.0-preview.1 | 0.2 preview |
| v0.1.0-preview.1 | 0.1 preview |

[Guide home](Home) · [Agent profiles](Agent-Profiles) · [Visual tour](Feature-Showcase)
