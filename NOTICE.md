# NOTICE

`wayland_wire` (`Blood-Libs/wayland-wire`) is an independent, clean-room pure Blood
implementation of the Linux Wayland binary wire framing protocol codec and Wayland XML protocol
specification parser, validator, canonical XML writer, and wire signature table generator.

## Upstream References Studied

- **Project:** `smithay/wayland-rs` (crates `wayland-scanner 0.31.11` and `wayland-backend 0.31.17`)
  - **Repository:** <https://github.com/smithay/wayland-rs>
  - **Commit SHA studied:** `6034b4fa5a70d0307023bc47aa8de89a75f420ee` (crates.io `wayland-scanner 0.31.11` and `wayland-backend 0.31.17` also inspected)
  - **Original Authors:** Elinor Berger and `smithay/wayland-rs` contributors
  - **Original License:** `MIT`
- **Project:** `MaxVerevkin/wayrs` (crate `wayrs-proto-parser 3.0.2`, benchmark parity reference)
  - **Repository:** <https://github.com/MaxVerevkin/wayrs>
  - **Original Authors:** MaxVerevkin and `wayrs` contributors
  - **Original License:** `MIT`

## Specifications Implemented

- **Wayland Protocol Wire Format Specification (Chapter 4)** — 8-byte message header
  (`object_id: u32`, `(size << 16) | opcode: u32`), all 8 wire argument types (`int`, `uint`,
  `fixed` signed 24.8 fixed-point, `string` length-prefixed NUL-terminated with 4-byte alignment,
  `object`, typed and untyped `new_id`, `array` with 4-byte alignment, and `fd` ancillary queue
  indexing), and `libwayland` signature strings (`since` prefix, `?` nullable marker, `i u f s o n a h`).
- **Wayland XML Protocol Specification (`wayland.dtd` / `wayland.xml` / `wayland-protocols`)** —
  `<protocol>`, `<copyright>`, `<description>`, `<interface>`, `<request>`, `<event>`, `<arg>`,
  `<enum>`, `<entry>`, `type="destructor"`, `since`, `deprecated-since`, `allow-null`, `interface`,
  `enum` (local and `interface.enum`), `bitfield`, and decimal/hexadecimal (`0x...`) entry values.

This repository contains no code copied verbatim from any upstream Rust crate; all Blood source
files are original implementations written in Blood `v0.0.26` and licensed under the MIT License
(see `LICENSE`).
