# Changelog

All notable changes to `ply_mesh` will be documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **Zero-allocation error taxonomy (`error.blood`):**
  - `@derive(Copy, Eq, Show)` `PlyError` carrying 1-indexed `line` and byte `offset`,
    and 30 structured `PlyErrorKind` variants with zero heap allocations on both success
    and failure paths.
- **Stanford PLY 1.0 header & schema model (`header.blood`):**
  - `Encoding` (`Ascii`, `BinaryLittleEndian`, `BinaryBigEndian`), `Version`, `ScalarType`
    covering all 16 official aliases (`char`/`int8`, `uchar`/`uint8`, `short`/`int16`,
    `ushort`/`uint16`, `int`/`int32`, `uint`/`uint32`, `float`/`float32`, `double`/`float64`),
    `PropertyType`, `PropertyDef`, `ElementDef` (with `fixed_stride`, `has_lists`,
    `find_property`), and `Header` (with `payload_offset`, `find_element`, `validate`).
  - Zero-allocation `@derive(Copy)` `HeaderCursor` + `HeaderLineView` and strict
    `parse_header` / `parse_header_with_max_count` supporting `\n` and `\r\n`, rejecting
    float list count types, duplicate elements/properties, non-`1.0` versions, and count
    overflows.
- **Zero-allocation streaming readers & owned/3D APIs (`reader.blood`):**
  - `BinaryElementReader` + `BinaryListView` (`@derive(Copy)`) for zero-alloc little-endian
    and big-endian scalar/list decoding.
  - `AsciiLineReader` + `AsciiTokenCursor` (`@derive(Copy)`) with fast exact single-rounding
    IEEE-754 `f32`/`f64` decimal parsing and `std.num.parse_f64_bytes` scientific fallback.
  - Unified `PlyCursor` (`@derive(Copy)`) supporting all 3 encodings through one zero-alloc
    cursor API.
  - Owned `PlyDocument` / `ElementBlock` / `ElementRecord` / `PropertyValue` /
    `parse_document` API and high-speed typed 3D mesh helpers `read_vertices_xyz` and
    `read_faces_indices`.
- **Canonical PLY writer/encoder (`writer.blood`):**
  - Reusable `PlyWriter` over `std.bytes.Bytes` and one-shot `write_document` emitting
    canonical `ascii 1.0`, `binary_little_endian 1.0`, and `binary_big_endian 1.0` with
    exact `write -> parse -> eq` round-trip fidelity.
- **Verification suite (36 tests):**
  - 12 header tests, 15 reader/writer/round-trip/error tests, 4 `@budget(max_heap_allocs: 0)`
    proofs covering all 3 encodings + `HeaderCursor`, and 5 `std.Tape` property round-trip
    and zero-trap fuzz tests.
