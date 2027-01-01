# `wayland_wire` — Pure Blood Zero-Alloc Wayland Binary Wire Codec & XML Protocol Parser

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/wayland-wire/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/wayland-wire/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/wayland-wire@v0.1.0 --name wayland_wire`
> **Docs & Benchmarks:** [blood-libs.github.io/wayland-wire/](https://blood-libs.github.io/wayland-wire/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Parsers, Queries & Languages

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.266 ms | 0.583 ms | **Blood 2.19× faster** |
| WASM32 `Oz` gz | 20.1 KiB | 38.2 KiB | -47% |
| Native ELF / RSS | 197.5 KiB / 1916 KiB | 383.2 KiB / 2412 KiB | -48% ELF |
| LLVM Tests | 22/22 passed (0.91s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Clean-room, zero-allocation **Linux Wayland binary wire framing codec** and **Wayland XML protocol
specification parser, validator, signature generator, and canonical XML writer** in pure
**Blood `v0.0.26`**, inspired by `smithay/wayland-rs` (`wayland-scanner 0.31.11` &
`wayland-backend 0.31.17`) and benchmarked 1:1 against `wayrs-proto-parser 3.0.2`.

## What's Included

- **Zero-Alloc Wayland Binary Wire Codec (`wire.blood`):**
  - 8-byte wire message framing (`object_id: u32`, `(size << 16) | opcode: u32`, Little & Big endian, strict `size >= 8` and `size % 4 == 0` validation).
  - All **8 Wayland wire argument types**: `int` (`i32`), `uint` (`u32`), `fixed` (`i32` signed 24.8 fixed-point with exact `fixed_to_f64` / `f64_to_fixed` / `fixed_to_int` / `fixed_from_int`), `string` (`len` incl. NUL + bytes + `'\0'` + 0..3B padding; `len == 0` = null), `object` (`u32`, `0` = null), typed `new_id` (`u32`) and untyped `new_id` `(interface, version, id)`, `array` (`len` + bytes + 0..3B padding), and `fd` (ancillary FD queue index).
  - Streaming `@derive(Copy)` `WireMessageIter`, `SigIter` (Wayland signature strings such as `"2?os"`, `"usun"`, `"ifsaoh"`, `"uN"`), `ArgReader` (with optional strict zero-padding, UTF-8 validation, and FD count checks), and `SliceWireWriter` (direct into caller `mut [u8]` with automatic 8-byte header backpatching), plus growable `WireWriter` over `std.bytes.Bytes`.
- **Wayland XML Protocol Parser & Validator (`spec_xml.blood`, `spec.blood`):**
  - Fast zero-dependency XML 1.0 scanner over `[u8]` / `str` using SIMD-backed `std.bytes.find_byte*` — parses `<protocol>`, `<copyright>`, `<description>`, `<interface>`, `<request>`, `<event>`, `<arg>`, `<enum>`, `<entry>`, `type="destructor"`, `since`, `deprecated-since`, `allow-null`, `interface`, `enum` (`local` or `interface.enum`), `bitfield`, decimal & `0x...` hex values, comments, CDATA, BOM, `<!DOCTYPE>`, and named/numeric XML entities.
  - Protocol consistency validator (`validate_protocol`, `validate_protocols`, `ValidationOptions.strict()` / `ValidationOptions.extension()`) enforcing unique names, `version >= 1`, `allow-null` only on `string`/`object`, `interface` only on `object`/`new_id`, `enum` only on `int`/`uint`, cross-protocol interface and enum resolution, monotonic `since` versions, and single `new_id` constraints.
  - Wire signature generator (`MessageSpec.wire_signature`, matching `wayland-scanner` / `libwayland`) and O(1) `SignatureTable` backed by `std.SecureMap` for decoding binary wire streams directly from parsed XML protocols.
- **Canonical XML Writer & Table Formatter (`writer.blood`):**
  - `write_protocol_xml` / `write_protocol_xml_into` emitting canonical indented XML 1.0 that round-trips cleanly through `parse_protocol_xml`, plus `format_signature_table`.

## Design Highlights

- **Pure & freestanding:** `caps: []`, `0 unsafe`, `0 extern service`, zero external dependencies (`std` only), zero Unix socket / disk I/O — runs identically on native LLVM, BIR VM, and freestanding `wasm32-unknown-unknown` (`0` host imports).
- **Proven zero-allocation wire path:** `WireHeader`, `WireMessageView`, `WireMessageIter`, `SigIter`, `ArgReader`, `WireArgView`, and `SliceWireWriter` are `@derive(Copy)` and perform **0 heap allocations** on both success and failure paths (verified by `@budget(max_heap_allocs: 0)` tests in the Blood BIR VM).
- **Verified against real upstream Wayland XMLs:** Tested on `wayland.xml` (core protocol), `xdg-shell`, and 15 additional protocol specifications from `smithay/wayland-rs` with full canonical XML round-trip equality.

## Installation

Add `wayland_wire` to your `package.blood`:

```blood
Package {
    name: "my_wayland_tool"
    src: "."
    deps: [
        Dep { name: "wayland_wire", git: "https://github.com/Blood-Libs/wayland-wire", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Zero-Alloc Binary Wire Encoding & Decoding

```blood
// Encode messages into a caller-provided slice with 0 heap allocations
let storage: Vec<u8> = Vec.filled<u8>(256u64, 0u8)
let dst: [u8] = storage.slice_mut(0u64, 256u64)
let sw: wayland_wire.SliceWireWriter = wayland_wire.SliceWireWriter.new()

// wl_registry@2.bind(name=1, interface="wl_compositor", version=6, id=3)
sw.begin_message(mut dst, 2u32, 0u16)?
sw.write_uint(mut dst, 1u32)?
sw.write_untyped_new_id(mut dst, "wl_compositor", 6u32, 3u32)?
let _ = sw.finish_message(mut dst)?

// Stream messages and decode arguments zero-alloc via Wayland signature
let mit: wayland_wire.WireMessageIter = wayland_wire.WireMessageIter.new(
    storage.view_of()[0u64..sw.bytes_written()],
)
loop {
    let .Some(msg) = mit.next()? else { break }
    let ar: wayland_wire.ArgReader = msg.arg_reader_str("usun")?
    loop {
        let .Some(arg) = ar.next()? else { break }
        let _ = arg
    }
    ar.finish()?
}
```

### Parsing Wayland XML Protocols & Decoding Wire Streams by `(interface, opcode)`

```blood
let proto: wayland_wire.Protocol = wayland_wire.parse_protocol_str(wayland_xml)?
wayland_wire.validate_protocol(proto, wayland_wire.ValidationOptions.strict())?

// Build O(1) (interface, request|event, opcode) -> wire signature table
let table: wayland_wire.SignatureTable = wayland_wire.SignatureTable.from_protocol(proto)
let reader: wayland_wire.ArgReader = table.arg_reader_for("wl_pointer", true, msg)?

// Emit canonical XML round-trip
let canonical_xml: str = wayland_wire.write_protocol_xml(proto)
```

## Module Overview

| File | Responsibility |
|---|---|
| `error.blood` | Zero-allocation `@derive(Copy, Eq, Show)` `WaylandError` taxonomy, checked `u64` math, 4-byte alignment, and decimal/hex `u32` helpers |
| `wire.blood` | `WlFixed` 24.8 math, `WireHeader`, `WireMessageView`, `WireMessageIter`, `validate_wire_stream`, `SigIter`, `ArgReader`, `SliceWireWriter`, and owned `WireWriter` |
| `spec.blood` | Wayland protocol AST (`Protocol`, `InterfaceSpec`, `MessageSpec`, `ArgSpec`, `EnumSpec`, `EnumEntry`), `validate_protocol` / `validate_protocols`, `MessageSpec.wire_signature`, and `SignatureTable` (`std.SecureMap`) |
| `spec_xml.blood` | Fast zero-dependency Wayland XML 1.0 parser (`parse_protocol_xml`, `parse_protocol_str`) with BOM, comments, CDATA, DOCTYPE, and entity decoding |
| `writer.blood` | Canonical XML 1.0 emitter (`write_protocol_xml`, `write_protocol_xml_into`) and `format_signature_table` |
| `wire_tests.blood` | 9 unit test suites: `wayland-backend` parity cycle, 24.8 fixed-point edge cases, 0..3B padding & nulls, untyped `new_id`, FDs, multi-message streaming, Big-Endian, `SigIter`, and corruption rejection |
| `spec_tests.blood` | 7 unit test suites: core `wayland.xml`, `xdg-shell` cross-validation, canonical XML round-trip, XML-driven wire decoding, entities/CDATA/BOM/DOCTYPE, validator errors, and malformed XML rejection |
| `property_tests.blood` | 6 suites: `@budget(max_heap_allocs: 0)` proofs, `std.Tape` property tests (fixed-point, wire round-trip, XML round-trip), and zero-trap fuzzing |

## Feature Parity vs Upstream

| Capability | `wayland_wire` (Blood) | `smithay/wayland-rs` (`wayland-scanner` / `wayland-backend`) | `wayrs-proto-parser 3.0.2` |
|---|:---:|:---:|:---:|
| Pure runtime library (`wasm32`, 0 host imports) | Yes (`caps: []`) | No (`proc-macro` / `std::os::unix::io`) | Yes (`quick-xml`) |
| Zero-alloc binary wire decode (`WireMessageIter` + `ArgReader`) | Yes (`@budget(0)`) | Private (`rs/wire.rs`, allocates) | No |
| Zero-alloc binary wire encode (`SliceWireWriter`) | Yes (`@budget(0)`) | Private (`rs/wire.rs`) | No |
| All 8 wire arg types + untyped `new_id` + 24.8 `Fixed` | Yes | Yes | N/A |
| Little-Endian & Big-Endian wire support | Yes | Native-endian only | N/A |
| Wayland XML parser (`wayland.xml`, `xdg-shell.xml`, extensions) | Yes | Compile-time proc-macro only | Yes |
| `<copyright>` & `<arg>`/`<entry>` nested `<description>` | Yes | Yes | Partial (`copyright` skipped) |
| Protocol consistency validator (single & multi-protocol) | Yes | Partial (panics in macro) | No |
| Wire signature generator & O(1) `SignatureTable` | Yes | Codegen only (`c_interfaces.rs`) | No |
| Canonical Wayland XML round-trip writer | Yes | No | No |
| Unix domain socket / `SCM_RIGHTS` transport & object map | Out of scope (pure codec) | Yes (`wayland-backend`) | Out of scope |

## Scope & Known Limitations

- **Pure protocol & wire layer only:** `wayland_wire` intentionally performs no Unix domain socket I/O, `SCM_RIGHTS` ancillary file descriptor passing, `mmap`/SHM allocation, or client/server object ID lifecycle dispatch. File descriptors are represented as zero-based indices into the caller's ancillary FD queue (`WireArgView.Fd(u32)`).
- **XML 1.0 subset:** External DTD entity expansion (`<!ENTITY ...>`) is intentionally unsupported to prevent XXE/billion-laughs attacks; standard XML 1.0 entities (`&lt;`, `&gt;`, `&amp;`, `&quot;`, `&apos;`, `&#NNN;`, `&#xHHH;`) and `<![CDATA[...]]>` are fully supported.

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `wayrs-proto-parser` 3.0.2 using identical fixtures, identical FNV-1a 64-bit output checksums (`2363747619579392162`), ABBA interleaving, and `5×` liveness gates. Full harness and all 196 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 191-wayland-wire Benchmark Workload (Wayland XML Protocol Specification Parsing & AST Fold)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.266 ms/call | 0.583 ms/call | **Blood 2.19× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1916 KiB | 2412 KiB | -21% |
| **Native ELF binary** (stripped release) | 197.5 KiB | 383.2 KiB | -48% |
| **Release build time** (cold) | 1.9s | 4.3s | 2.3× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.415 ms/call | 0.774 ms/call | **Blood 1.86× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 77.8 KiB / **25.5 KiB** | 119.6 KiB / 42.6 KiB | -40% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 48.7 KiB / **20.1 KiB** | 90.4 KiB / 38.2 KiB | -47% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=22 executed=22 passed=22 failed=0 skipped=0 refused=0` (0.91s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 2.19× faster natively** (`0.266 ms` vs `0.583 ms`) and **Blood is 1.86× faster in WASM32** (-47% `Oz` gz), with `0 unsafe`, `caps: []`, -48% native ELF, and -21% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## License

Licensed under the **MIT License** (see [LICENSE](LICENSE)). See [NOTICE.md](NOTICE.md) for upstream references and acknowledgments.
