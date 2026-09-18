# Platforms

| Platform | Binary in bundle | Validation |
|---|---|---|
| Windows x64 | `ICompression.dll` | 39 GML tests on **VM and YYC** (release pipeline; YYC pass is opt-in via `-YycTests`) |
| macOS arm64 + x86_64 (universal) | `libICompression.dylib` | Universal build + ad-hoc codesign + native C-ABI smoke test in CI |
| Linux x64 | `libICompression.so` | ELF build + native C-ABI smoke test in CI |

Tested with GameMaker IDE 2026.0.0.16 and Runtime 2026.0.0.23.

## macOS notes

- The bundled dylib is **ad-hoc signed**, which is enough for development on your own Mac. Distributing to other Macs requires signing your game (and the dylib) with an Apple Developer certificate and notarizing.
- Full GML runtime testing needs a windowed Mac GUI — headless CI runners cannot create the OpenGL context the GameMaker runner requires, which is why CI validates the dylib through its exported C ABI instead. To run the suite yourself: `gm-cli run project/ICompression.yyp --target=mac --runtime=vm` on a Mac.

## Linux notes

- Built on `ubuntu-latest` with clang; glibc-linked. The same native smoke test gates the CI build.
- Run the full GML suite locally with `gm-cli run project/ICompression.yyp --target=linux --runtime=vm` on a Linux desktop.

## Runner notes

- Windows VM and YYC are both covered; YYC testing is opt-in (`-YycTests -YycVsDevCmd <path-to-VsDevCmd.bat>`) because it needs a configured Visual Studio toolchain, and fresh unsigned YYC binaries can be quarantined by heuristic antivirus (allowlist the build output if the game fails to start with an access-denied error).
