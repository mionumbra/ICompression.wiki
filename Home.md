# ICompression Wiki

ICompression is a native compression, decompression, and archive extension for GameMaker. Stream filters: gzip, bzip2, zstd, LZ4, xz. Archives: create/read ZIP, 7z, TAR; read-only RAR and every other format libarchive reads (cpio, ISO 9660, CAB, LHA, XAR, mtree, WARC).

- **[Installation](Installation)** — get the bundle into your project
- **[API Reference](API-Reference)** — every `ic_*` function, enum, and struct
- **[Limits and Safety](Limits-and-Safety)** — the hard caps and rejection rules
- **[Platforms](Platforms)** — Windows / macOS / Linux support and validation notes
- **[Building and Release](Building-and-Release)** — build from source, versioning, release flow

## Quick example

```gml
var compressed = ic_compress("Hello, GameMaker!", CompressionFormat.Zstd, CompressionLevel.Default);
var restored  = ic_decompress(compressed, CompressionFormat.Zstd);

var handle = ic_create("save.zip", CompressionFormat.Zip);
if (handle >= 0) {
    ic_add_data(handle, "save.dat", "binary-safe text");
    ic_close(handle);
}
```

## Current status

Pre-release. Latest: [`v1.0.13.1`](https://github.com/mionumbra/ICompression/releases/latest) — Windows x64, macOS (universal arm64+x86_64), Linux x64. CI: 39 GML tests (VM + YYC on Windows), native smoke tests on macOS/Linux, 94 release-preflight checks, 16 build-counter checks.
