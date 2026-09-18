# Limits and Safety

Hard caps enforced by the native library:

| Limit | Value |
|---|---|
| Decompressed size per entry | 256 MiB, including sparse-file holes |
| Raw decompression output | 256 MiB |
| Total full-extraction output | 1 GiB, including sparse-file holes |
| Entries scanned | 65,535 |
| Extraction path length | 4,096 UTF-8 bytes (entry name alone) |
| Simultaneously open archive writers | 64 |
| Listing page size | 16 entries |
| Listing path limit | 256 UTF-8 bytes |
| File API input size | none — file APIs stream in 1 MiB blocks |

## Extraction rejection rules

Full extraction (`ic_extract`) rejects, before any disk write:

- Absolute paths (leading `/`, `\`, or drive letters) and `..` segments
- Symlinks, hardlinks, and special files (devices, FIFOs)
- Per path segment: `:` (NTFS ADS syntax), DOS device names (`CON`, `PRN`, `AUX`, `NUL`, `COM1-9`, `LPT1-9`, with any extension), and trailing dots or spaces

## Operational notes

- Entry paths embedded in error messages are truncated to 256 bytes (UTF-8 boundary safe).
- File APIs write to a temporary file and rename on success — failures never leave partial or clobbered outputs.
- Extraction failure can leave files already written before the failure. Extract untrusted archives into a new temporary directory and rename it only after `ic_extract()` reports success.
- No exception can escape the native boundary into the GameMaker runner; failures return the API's documented error values.
