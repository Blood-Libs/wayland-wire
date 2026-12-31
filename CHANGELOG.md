# Changelog

All notable changes to `wayland_wire` (`Blood-Libs/wayland-wire`) will be documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **Zero-Allocation Error Taxonomy & Checked Binary Helpers (`error.blood`):**
  - `@derive(Copy, Eq, Show)` `WaylandError` covering wire framing, signature syntax, argument
    decoding/encoding, XML parsing, and protocol consistency validation without heap allocations.
  - Checked `u64` addition, 4-byte upward alignment (`align4_u64`, `pad4_len`), byte equality,
    XML whitespace trimming, and decimal/hexadecimal `u32` parsing.
- **Wayland Binary Wire Protocol Codec (`wire.blood`):**
  - 8-byte `WireHeader` (`object_id`, `size`, `opcode`, Little/Big endian) and zero-copy
    `WireMessageView` / `WireMessageIter` (`@derive(Copy)`) + `validate_wire_stream`.
  - Exact signed 24.8 fixed-point math (`WlFixed`, `fixed_to_f64`, `f64_to_fixed`, `fixed_to_int`,
    `fixed_from_int`, `fixed_from_int_checked`) with saturation and NaN safety.
  - Complete Wayland signature parser (`SigIter` supporting leading `since` digits, `?` nullable
    modifiers, `i u f s o n a h`, and `'N'` shorthand for untyped `new_id`) and zero-alloc
    `ArgReader` covering all 8 wire argument types, untyped `new_id`, null strings/objects,
    strict zero-padding validation, UTF-8 checking, and FD queue bounds enforcement.
  - Zero-allocation `@derive(Copy)` `SliceWireWriter` (with automatic 8-byte header backpatching)
    and growable owned `WireWriter` over `std.bytes.Bytes`.
- **Wayland XML Protocol Parser, Validator & Signature Table (`spec.blood`, `spec_xml.blood`):**
  - Fast zero-dependency XML scanner (`parse_protocol_xml`, `parse_protocol_str`) backed by
    `std.bytes.find_byte*` supporting UTF-8 BOM, XML declarations, `<!DOCTYPE>`, comments, CDATA,
    XML 1.0 attribute normalization, named and numeric XML entities, and all Wayland XML elements
    (tested against `wayland.xml` and 15 real upstream protocol XML files).
  - Consistency validator (`validate_protocol`, `validate_protocols`, `ValidationOptions`)
    checking duplicate names, `version >= 1`, `allow-null` legality, `interface` and `enum`
    reference resolution across single or multi-protocol sets, monotonic `since` versions,
    `since <= interface.version`, destructor event policy, and single `new_id` rules.
  - `MessageSpec.wire_signature` (`wayland-scanner` compatible) and `SignatureTable` backed by
    `std.SecureMap` for O(1) `(interface, is_event, opcode)` lookup and direct `ArgReader` creation.
- **Canonical XML Writer & Table Formatter (`writer.blood`):**
  - `write_protocol_xml` / `write_protocol_xml_into` producing indented round-trip-exact XML 1.0,
    plus `format_signature_table`.
- **Verification Suite (`wire_tests.blood`, `spec_tests.blood`, `property_tests.blood`):**
  - 22 VM tests covering all 8 wire types, `wayland-backend` parity cycle, Big/Little endianness,
    core `wayland.xml` + `xdg-shell` cross-validation, canonical XML round-trip, XML-driven wire
    decoding, error/corruption rejection, `@budget(max_heap_allocs: 0)` proofs across
    `SliceWireWriter` + `WireMessageIter` + `ArgReader` + `validate_wire_stream`, `std.Tape`
    round-trip property tests, and zero-trap fuzzers.
