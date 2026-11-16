# Moader user guide

Manage Switch 2 mods from your controller or a browser. Moader serves its web interface directly from the Switch, with a six-digit pairing code and no cloud account.

**Known issue in v0.1.1:** system error `2011-0102` has been reproduced after closing a homebrew host and launching Minecraft, before invoking Reload. Read the [release notes](Release-v0.1.1) and [validation record](Validation); publication does not establish a fix.

## Start here

1. **[Install Moader](Installation)** — choose the kurumuz ns2jb route on Linux/WSL, or ns2jb/mac2jb on macOS. The precompiled backend kit needs no compiler.
2. **[Learn the controls](Using-Moader#controller-controls)** — navigate the app, open Settings and turn the web interface on.
3. **[Connect a browser](Using-Moader#connect-a-browser)** — open the displayed Switch address and pair.
4. **[Import your first mod](Using-Moader#upload-your-first-mod)** — select the correct game Title ID, upload a ZIP, then enable it and read its apply state.

## Find what you need

| Guide | Covers |
| --- | --- |
| [v0.1.1 release notes](Release-v0.1.1) | Download choices, every change since v0.1.0-dev and the unresolved host-exit failure |
| [Changelog](Changelog) | Release history and the unpublished dev.5 candidate |
| [Installation](Installation) | Downloads, Linux/WSL and macOS setup, once-per-boot backend installation and updates |
| [CivSwitch entrypoint](CivSwitch-Entrypoint) | Existing Civ7 FS access, exact source profile, prerequisites and Moader validation status |
| [Using Moader](Using-Moader) | Every controller shortcut, browser pairing, ZIP formats/limits, removal, Settings, Advanced and Credits |
| [Troubleshooting](Troubleshooting) | Network/pairing problems, game names, pending changes, cache reloads, crashes and setup recovery |
| [Game-card checks](Game-Card-Checks) | Per-game copy selection, missing cards, game-key downloads, digital choices and verification limits |
| [Plugin reload](Plugin-Reload) | Reload the resident service, read progress, reconnect and recover from a failed replacement |
| [How Moader works](How-Moader-Works) | Console app, resident service, filesystem runtime, apply states and component lifetimes |
| [Frequently asked questions](FAQ) | Quick answers about reboot, live changes, removal and game errors |
| [Validation](Validation) | What was tested on hardware and what the host checks establish |
| [kaiHEN modifications](kaiHEN-Modifications) | The complete patch, plugin reload protocol, upstream base and shipped HEN/bootstrap hashes |

## Interface previews

| Console app | Browser |
| --- | --- |
| ![Console workbench](https://raw.githubusercontent.com/H644b/Moader/main/docs/images/native-workbench.png) | ![Browser workbench](https://raw.githubusercontent.com/H644b/Moader/main/docs/images/web-workbench.png) |

These are synthetic sample libraries rendered by the actual interfaces, rather than game or device captures. [Image provenance](https://github.com/H644b/Moader/blob/main/docs/images/README.md).

## Before expecting an in-game change

An enabled request and accepted routing are different from a visible game effect. Supported later file reads can change live, but a game may keep an asset in memory until a scene reload. Executable changes require a game relaunch. The running backend lasts until the console reboots; the saved library and preferences remain on SD.

## Project links

[Download v0.1.1](https://github.com/H644b/Moader/releases/tag/v0.1.1) · [Report a problem](https://github.com/H644b/Moader/issues/new/choose) · [Ask a question](https://github.com/H644b/Moader/discussions) · [Source code](https://github.com/H644b/Moader)

Contributors: [Building](Building), [Maintaining](Maintaining), [Contributing](Contributing), [Security](Security), [Credits and licenses](Credits-and-Licenses).
