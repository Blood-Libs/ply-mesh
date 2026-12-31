# NOTICE

`ply_mesh` (`Blood-Libs/ply-mesh`) is an independent, clean-room pure Blood
implementation of the Stanford PLY 1.0 (Polygon File Format), providing a
zero-allocation streaming parser across all three official encodings (`ascii 1.0`,
`binary_little_endian 1.0`, `binary_big_endian 1.0`), a strict header/schema model,
an owned document API, fast 3D mesh helpers, and a canonical PLY writer/encoder.

## Upstream Reference Studied

- **Project:** `ply-rs` (crate `ply-rs` `0.1.3`)
  - **Repository:** <https://github.com/Fluci/ply-rs>
  - **Commit SHA studied:** `49ce5bac405f866747e4c191fc62929ae4bda476`
  - **Crates.io tarball SHA-256:** `dbadf9cb4a79d516de4c64806fe64ffbd8161d1ac685d000be789fb628b88963`
  - **Original Author / Copyright:** Felice Serena <felice@serena-mueller.ch>
  - **Original License:** `MIT`

## Standards & Specifications Implemented

- **Stanford PLY 1.0 (Polygon File Format)** — Greg Turk / Paul Bourke specification:
  - Magic header (`ply`), format directive (`format ascii 1.0`, `format binary_little_endian 1.0`,
    `format binary_big_endian 1.0`), `comment`, `obj_info`, `element <name> <count>`,
    `property <scalar> <name>`, `property list <count_type> <item_type> <name>`, and `end_header`.
  - All 16 official scalar type aliases: `char`/`int8`, `uchar`/`uint8`, `short`/`int16`,
    `ushort`/`uint16`, `int`/`int32`, `uint`/`uint32`, `float`/`float32`, `double`/`float64`.
  - Both LF (`\n`) and CRLF (`\r\n`) line endings in headers and ASCII payloads.

This repository contains no code copied verbatim from the upstream Rust crate; all Blood
source files are original implementations written to match the Stanford PLY 1.0
specification and `ply-rs` interoperability, and are licensed under the MIT License
(see `LICENSE`).
