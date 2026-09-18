# Installation

The release ZIP (`ICompression-<version>.zip` from [Releases](https://github.com/mionumbra/ICompression/releases)) is a versioned resource bundle, not a `.yymps` file. Every file ships with a SHA-256 entry in `SHA256SUMS.txt`, and the whole archive has a `.zip.sha256` sidecar — verify before installing.

## Contents

- `ICompression.dll` (Windows x64), `libICompression.dylib` (macOS universal), `libICompression.so` (Linux x64)
- `ICompression.ext` + the `ICompression` extension resource
- The `ICompression_API` script resource (typed public API)
- The `ExtensionCore` runtime (extension resource, `ExtensionCore_api` and `ExtensionCore_exports` scripts, readme note) — from the official `gamemaker.extension_core` package (Apache 2.0)
- Dependency license texts and `build-info.json` (source revision, tool versions, test counts)

## Install into your project

1. Unpack the ZIP.
2. Copy the bundled resource directories into your GameMaker project (extensions and scripts go to their matching folders).
3. Add the resources to your project's `.yyp` — or use GameMaker's Local Package workflow to wrap the staged resources as a `.yymps` and import that.

Do **not** copy only the DLL: the public typed GML API lives in the bundled scripts, and the `ExtensionCore` runtime provides the native wire layer.

## Requirements

- GameMaker IDE 2026+ (tested with IDE 2026.0.0.16, Runtime 2026.0.0.23)
- Windows: a compatible Microsoft Visual C++ Redistributable (the DLL uses the dynamic CRT)
- macOS: the bundled dylib is ad-hoc signed, which is enough for development; distribution to other Macs needs proper codesigning/notarization of your game
