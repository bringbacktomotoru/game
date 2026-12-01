# Tomotoru Game Client

This repository preserves decompiled Android client code, scripts, resource representations, and metadata for **Tomotoru** (*Hello Kitty Happy Life*), originally published by CyberStep. The files describe the original Android **v1.0.4** client. This is a preservation record, not a complete Android project, APK builder, or game server.

The purpose is to document and preserve the client for research and historical reference. The game and its contents remain the property of their respective rights holders. This repository does not grant or imply permission to use or redistribute them, and no assets are relicensed here. **Do not redistribute the game assets or client files.**

## Repository layout

| Path | Contents |
| --- | --- |
| [`game/squirrel/`](game/squirrel/) | Decompiled Squirrel scripts arranged by game resource path. |
| [`game/java/`](game/java/) | Decompiled Android Java classes, including the SakanaGL bridge. |
| [`game/resources/`](game/resources/) | Android manifest, layouts, and other Android resources. |
| [`game/metadata/`](game/metadata/) | Resource index, package manifest, version, and structured game configuration. |
| [`CHANGELOG.md`](CHANGELOG.md) | Changes recorded for repository tags. |

## Related project components

This repository contains the preserved client material only. Separate repositories own the surrounding tools and services:

- [Builds][builds] — APK build workflows and releases.
- [Tools][tools] — APK builder, asset and bytecode tools, and tooling tests.
- [Offline][offline] — Java server embedded in standalone APKs.
- [Server][server] — JavaScript backend for online APKs.

See [APK releases and reproducibility][reproducibility] for historical build context. This repository does not contain the build tooling needed to assemble or run an APK.

## Integrity and releases

Clone or download this repository from GitHub, then inspect the recorded commit and tags with `git log --oneline --decorate` and `git tag --list`. To check Git's object database for corruption, run `git fsck --full`; to check for local edits, run `git status --short`. Git integrity checks do not establish the origin or legal status of the preserved material.

APK release checksums apply to the APK files published in [Tomotoru Builds][releases], not to every file in this repository. Follow [Installing APKs][installing] for APK checksum and signing guidance.

## APK editions

- The [build releases][releases] provide revival APKs. An offline edition embeds its server and can run without a separate server or Internet connection; an online edition requires its configured server.
- The [`v0.0.1` archive][base-release] contains the original Android v1.0.4 APK and binary assets, not either revival edition.
- For local server testing, see [Run tomoserver locally][local-server].

[builds]: https://github.com/bringbacktomotoru/builds
[releases]: https://github.com/bringbacktomotoru/builds/releases
[base-release]: https://github.com/bringbacktomotoru/builds/releases/tag/v0.0.1
[tools]: https://github.com/bringbacktomotoru/tools
[local-server]: https://github.com/bringbacktomotoru/tools#run-tomoserver-locally
[reproducibility]: https://github.com/bringbacktomotoru/tools#apk-releases-and-reproducibility
[installing]: https://github.com/bringbacktomotoru/builds#android-installation-warnings
[offline]: https://github.com/bringbacktomotoru/offline
[server]: https://github.com/bringbacktomotoru/server
