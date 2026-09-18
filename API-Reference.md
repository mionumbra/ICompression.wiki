# API Reference

All functions live in the global scope as `ic_*` (the `ICompression_API` script). Enums:

```gml
enum CompressionFormat { Zip = 0, SevenZ = 1, Gzip = 2, Zstd = 3, Lz4 = 4,
                         Xz = 5, Tar = 6, Raw = 7, Bzip2 = 8, Rar = 9 }
enum CompressionLevel  { Fastest = 0, Default = 1, Optimal = 2 }
```

## Text stream compression (Base64 text, string-safe)

| Function | Returns | Notes |
|---|---|---|
| `ic_compress(data, format, level)` | `String` | Compress a string; result is Base64 |
| `ic_decompress(data, format)` | `String` | Removes exactly one compression layer; format must match |
| `ic_compress_file(src, dst, format, level)` | `Bool` | Streaming; temp file + rename, no partial outputs |
| `ic_decompress_file(src, dst, format)` | `Bool` | Streaming; mismatched framing fails |

String APIs are text-only — never pass data containing NUL bytes (use the buffer APIs).

## Buffer stream compression (binary-safe)

| Function | Returns | Notes |
|---|---|---|
| `ic_compress_buf(input, output, format, level)` | `CompressResult` | Whole-buffer compress |
| `ic_compress_buf_range(input, in_off, in_len, output, out_off, format, level)` | `BufferResult` | Explicit byte ranges |
| `ic_decompress_buf(input, output, format)` | `CompressResult` | Whole-buffer decompress |
| `ic_decompress_buf_range(input, in_off, in_len, output, out_off, format)` | `BufferResult` | Pass the actual compressed byte count |

Decompression removes exactly one layer: nested archives/streams inside gzip/zstd/xz etc. come back unchanged after the outer layer. `Raw` copies bytes. A valid empty compressed stream succeeds with zero output; missing or mismatched framing and trailing garbage fail. With `Zip`/`SevenZ`/`Tar`/`Rar`, decompression yields the first regular entry.

## Archives

| Function | Returns | Notes |
|---|---|---|
| `ic_create(archive, format)` | `Real` (handle, `>= 0` on success) | Create ZIP/7z/TAR writer |
| `ic_add_file(handle, path, entry)` | `Bool` | Add a file from disk (streams) |
| `ic_add_data(handle, entry, data)` | `Bool` | Add string data |
| `ic_add_buf(handle, entry, data, offset, length)` | `Bool` | Add buffer range |
| `ic_close(handle)` | `Bool` | Finalize the archive |
| `ic_list(archive)` | `ArchiveEntry[]` | First page only (16 entries) |
| `ic_list_page(archive, offset)` | `ListResult` | Paginated listing; follow `next_offset` while `has_more` |
| `ic_extract(archive, output_dir)` | `ExtractResult` | Full extraction with safety checks |
| `ic_extract_file(archive, entry, output)` | `Bool` | Extract one entry to a file |
| `ic_extract_mem(archive, entry)` | `String` | Extract one entry to a string |
| `ic_extract_buf(archive, entry, output, offset)` | `BufferResult` | Extract one entry into a buffer |
| `ic_shutdown()` | — | Cleanup for abandoned writer handles (auto-registered) |

Reading accepts every libarchive format; creation is ZIP/7z/TAR only; RAR creation is rejected.

## Utility

| Function | Returns | Notes |
|---|---|---|
| `ic_detect(buffer)` | `CompressionFormat` | Magic-byte detection; other readable formats report `Raw` |
| `ic_detect_file(path)` | `CompressionFormat` | File variant |
| `ic_from_ext(name)` | `CompressionFormat` | Format from a filename/extension |
| `ic_to_str(format)` | `String` | Display name for a format |

## Result structs

- `ArchiveEntry` — `filename`, `compressed_size` (always `-1`, unknown), `uncompressed_size`, `is_directory`, `crc32` (always `0`, unknown) — libarchive exposes neither per entry.
- `CompressResult` — `success`, `original_size`, `compressed_size`, `format`, `ratio`
- `BufferResult` — `success`, `bytes_written`, `bytes_required`, `error_message`
- `ExtractResult` — `success`, `files_extracted`, `error_message`
- `ListResult` — `success`, `entries` (`ArchiveEntry[]`), `next_offset`, `has_more`, `error_message`
