# `ply_mesh` — Pure Blood Zero-Alloc Stanford PLY 1.0 Parser & Writer

<!-- blood-libs:install:start -->
> **Install (Blood `v0.0.26`):** `blood pkg add github:Blood-Libs/ply-mesh@v0.1.0 --name ply_mesh` · Pure Blood (`caps: []`, `0 unsafe`, native + freestanding `wasm32-unknown-unknown`).
<!-- blood-libs:install:end -->

Complete, clean-room, zero-allocation streaming parser, strict header/schema model,
owned document loader, typed 3D mesh helpers, and canonical writer/encoder for
**Stanford PLY 1.0 (Polygon File Format)** across all three official encodings
(`ascii 1.0`, `binary_little_endian 1.0`, `binary_big_endian 1.0`), used in 3D meshes,
3D Gaussian Splatting point clouds, photogrammetry, and robotics — in pure **Blood `v0.0.26`**.

- **Pure & freestanding:** `caps: []`, `0 unsafe`, `0 extern service`, zero external
  dependencies (stdlib only), zero I/O — works identically on native LLVM, BIR VM, and
  freestanding `wasm32-unknown-unknown` (`0` host imports).
- **All 3 official encodings & all 16 scalar aliases:** `ascii 1.0`, `binary_little_endian 1.0`,
  `binary_big_endian 1.0`, LF (`\n`) and CRLF (`\r\n`), plus every official scalar alias
  (`char`/`int8`, `uchar`/`uint8`, `short`/`int16`, `ushort`/`uint16`, `int`/`int32`,
  `uint`/`uint32`, `float`/`float32`, `double`/`float64`).
- **Zero-allocation streaming across all 3 formats:**
  - `BinaryElementReader` (`@derive(Copy)`) + `BinaryListView` (`@derive(Copy)`) stream binary
    LE/BE scalars and variable-length polygon index lists without allocating a `Vec`.
  - `AsciiLineReader` (`@derive(Copy)`) + `AsciiTokenCursor` (`@derive(Copy)`) tokenize ASCII
    element lines over `[u8]` with exact single-rounding IEEE-754 `f32`/`f64` fast paths +
    `std.num.parse_f64_bytes` fallback and zero string allocations.
  - `PlyCursor` (`@derive(Copy)`) unifies all three encodings behind a single zero-alloc API,
    and `HeaderCursor` (`@derive(Copy)`) scans headers with zero allocations.
  - Proved under `@budget(max_heap_allocs: 0)` for `Ascii`, `BinaryLittleEndian`,
    `BinaryBigEndian`, and `HeaderCursor`.
- **Ergonomic owned & 3D mesh APIs:** `parse_document` (`PlyDocument` / `PropertyValue`),
  `read_vertices_xyz` (`Vec<Vertex3>`, with O(1) stride-skip fast path for binary meshes &
  Gaussian Splats), `read_faces_indices` (`Vec<FaceIndices>`), and canonical `PlyWriter` /
  `write_document` with exact round-trip fidelity across all 3 encodings.

## Installation

Add `ply_mesh` to your `package.blood`:

```blood
Package {
    name: "my_mesh_tool"
    src: "."
    deps: [
        Dep { name: "ply_mesh", git: "https://github.com/Blood-Libs/ply-mesh", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Zero-Alloc Streaming Parse (All 3 Encodings)

```blood
let header: ply_mesh.Header = ply_mesh.parse_header(ply_bytes)?
let cur: ply_mesh.PlyCursor = ply_mesh.PlyCursor.from_header(ply_bytes, header)

// Stream vertices (x, y, z: float; r, g, b: uchar) with 0 heap allocations
let v_count: u64 = header.elements[0u64].count
let i: u64 = 0u64
while i < v_count {
    let x: f32 = cur.read_f32()?
    let y: f32 = cur.read_f32()?
    let z: f32 = cur.read_f32()?
    let r: u8 = cur.read_u8()?
    let g: u8 = cur.read_u8()?
    let b: u8 = cur.read_u8()?
    cur.end_element()?
    i += 1u64
}

// Stream variable-length faces (triangles, quads, n-gons) with 0 heap allocations
let f_count: u64 = header.elements[1u64].count
let fi: u64 = 0u64
while fi < f_count {
    let arity: u64 = cur.read_list_count(.UChar)?
    let k: u64 = 0u64
    while k < arity {
        let idx: i32 = cur.read_list_i32()?
        k += 1u64
    }
    cur.end_element()?
    fi += 1u64
}
```

### High-Speed 3D Mesh Helpers

```blood
let vertices: Vec<ply_mesh.Vertex3> = ply_mesh.read_vertices_xyz(ply_bytes)?
let faces: Vec<ply_mesh.FaceIndices> = ply_mesh.read_faces_indices(ply_bytes)?
```

### Emit a Canonical Binary or ASCII PLY File

```blood
let hdr: ply_mesh.Header = ply_mesh.Header.new(.BinaryLittleEndian)
hdr.comments.push("Exported by ply_mesh 0.1.0")

let ve: ply_mesh.ElementDef = ply_mesh.ElementDef.new("vertex", 3u64)
ve.add_property(ply_mesh.PropertyDef.scalar("x", .Float))?
ve.add_property(ply_mesh.PropertyDef.scalar("y", .Float))?
ve.add_property(ply_mesh.PropertyDef.scalar("z", .Float))?
hdr.elements.push(move ve)

let fe: ply_mesh.ElementDef = ply_mesh.ElementDef.new("face", 1u64)
fe.add_property(ply_mesh.PropertyDef.list("vertex_indices", .UChar, .Int))?
hdr.elements.push(move fe)

let w: ply_mesh.PlyWriter = ply_mesh.PlyWriter.with_capacity(.BinaryLittleEndian, 256u64)
w.write_header(hdr)?
w.write_f32(0.0f32); w.write_f32(0.0f32); w.write_f32(0.0f32); w.end_element()
w.write_f32(1.0f32); w.write_f32(0.0f32); w.write_f32(0.0f32); w.end_element()
w.write_f32(0.0f32); w.write_f32(1.0f32); w.write_f32(0.0f32); w.end_element()
w.write_list_i32(.UChar, [0i32, 1i32, 2i32])?
w.end_element()

let wire_bytes: [u8] = w.as_bytes()
```

## Module Overview

| File | Responsibility |
|---|---|
| `error.blood` | Zero-alloc `@derive(Copy, Eq, Show)` `PlyError` (with `line` & byte `offset`) and 30-variant `PlyErrorKind`. |
| `header.blood` | `Encoding`, `Version`, `ScalarType` (all 16 official aliases), `PropertyType`, `PropertyDef`, `ElementDef`, `Header`, zero-alloc `HeaderCursor`, and strict `parse_header`. |
| `reader.blood` | Zero-alloc `BinaryElementReader`, `BinaryListView`, `AsciiLineReader`, `AsciiTokenCursor`, unified `PlyCursor`, fast exact ASCII numeric parsers, owned `PlyDocument` / `PropertyValue` / `parse_document`, and `read_vertices_xyz` / `read_faces_indices`. |
| `writer.blood` | Reusable `PlyWriter` over `std.bytes.Bytes` and `write_document` emitting canonical `ascii 1.0`, `binary_little_endian 1.0`, and `binary_big_endian 1.0`. |
| `header_tests.blood` | 12 tests covering all 3 encodings, all 16 scalar aliases, CRLF/LF, 3DGS 62-float schema, `HeaderCursor`, and strict error validation. |
| `reader_writer_tests.blood` | 15 tests covering Greg Turk cube, extreme signed/unsigned values, binary LE/BE byte order, `BinaryListView`, 3DGS meshes, `PlyCursor`, round-trips, and error diagnostics. |
| `property_tests.blood` | 9 tests: 4 `@budget(max_heap_allocs: 0)` proofs across all 3 encodings + `HeaderCursor`, and 5 `std.Tape` property round-trip & zero-trap fuzz tests. |

## Parity vs Upstream (`Fluci/ply-rs` `0.1.3`)

| Feature | `ply-rs` `0.1.3` (Rust) | `ply_mesh` `0.1.0` (Blood) |
|---|---|---|
| Encodings (`ascii`, `binary_little_endian`, `binary_big_endian`) | Yes | Yes |
| All 16 official scalar aliases (`char`/`int8` .. `double`/`float64`) | Yes | Yes |
| `comment` / `obj_info` + LF & CRLF | Yes | Yes |
| Strict rejection of float list count types & duplicate names | Partial (overwrites in `KeyMap`, checks float count at payload time) | Strict at header parse time (`InvalidListCountType`, `DuplicateElement`, `DuplicateProperty`) |
| Streaming payload reader | Allocates `String` / `Vec` per line & list via `peg` + `PropertyAccess` | **Zero-alloc** `BinaryElementReader`, `BinaryListView`, `AsciiLineReader`, `PlyCursor` (`@budget(max_heap_allocs: 0)`) |
| Owned dynamic document (`DefaultElement` / `PlyDocument`) | Yes (`LinkedHashMap<String, Property>`) | Yes (`PlyDocument` / `ElementRecord` / `PropertyValue`) |
| Typed 3D mesh fast helpers (`read_vertices_xyz`, `read_faces_indices`) | Manual `PropertyAccess` | Built-in with binary stride-skip fast path |
| Canonical writer (`ascii`, `binary_little_endian`, `binary_big_endian`) | Yes (`io::Write`) | Yes (`std.bytes.Bytes`, pure `caps: []`) |
| Count-overflow & anti-DoS preallocation guards | Unbounded `count` | Explicit `DEFAULT_MAX_ELEMENT_COUNT` + `MAX_PREALLOC_CAP` |

## Limitations

- **In-memory slice input:** Readers operate on `[u8]` for zero-allocation, zero-I/O freestanding compatibility; callers processing multi-gigabyte point clouds from disk should memory-map or chunk externally.
- **Strict PLY 1.0:** Only version `1.0` is accepted per the Stanford PLY specification.

## Credits & License

Independent clean-room pure Blood implementation inspired by [`Fluci/ply-rs`](https://github.com/Fluci/ply-rs) (MIT). See [`NOTICE.md`](NOTICE.md) and [`LICENSE`](LICENSE) (MIT).
