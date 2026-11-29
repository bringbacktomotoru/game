# Tomotoru Game Repository

This repository preserves the Android client for Tomotoru (*Hello Kitty Happy Life*), originally published by CyberStep. It contains decompiled client sources, game scripts and resource representations, Android resources, and metadata for the original Android v1.0.4 client; it is not the APK builder, server, or complete Android build project.

Before investigating or changing files, read the repository wiki: https://github.com/bringbacktomotoru/game/wiki. In particular, consult its [Game Repository Guide](https://github.com/bringbacktomotoru/game/wiki/Game-Repository), [Architecture](https://github.com/bringbacktomotoru/game/wiki/Architecture), [Asset Formats](https://github.com/bringbacktomotoru/game/wiki/Asset-Formats), and [Build and Tooling](https://github.com/bringbacktomotoru/game/wiki/Build-and-Tooling) pages.

## Practical guidance

- Keep changes scoped to this client-preservation repository. The related `tools`, `builds`, `offline`, and `server` repositories own tooling, APK publishing, and server implementations.
- Treat the checked-in Java and Squirrel files as decompiled/preserved client material, not as a standalone compilable application. Do not claim a client build or runtime test succeeded unless you have built and exercised an APK using the documented external tooling.
- Preserve original resource paths, identifiers, metadata, and game behavior. Generated/decompiled data can have cross-file references; use `game/metadata/resource_index.json` and `game/metadata/game_metadata.json` when tracing them.
- Do not replace or normalize large generated data, binaries, or legacy files without understanding their role and checking the wiki. Avoid unrelated reformatting.
- There is no repository-local test/build command or dependency manifest. For extraction, asset editing, Squirrel bytecode conversion, APK assembly, and tests, use the workflows documented in the wiki and the separate tools repository.
- Before committing, inspect `git status`, the current branch, and `origin`. Stage only files for the requested change; never include unrelated or pre-existing work.
