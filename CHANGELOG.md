# Changelog

Every published version, newest first. This file is on the publish
allow-list, so it travels with the package: it is the only thing a
consumer deciding whether to upgrade can read.

## 0.1.1 — 2026-11-29

### Changed

- grpcstatus and grpcmeta call `ascii.hex_value`, `ascii.hex_digit`, `ascii.is_lower` and `ascii.is_digit` where grpcstatus held a private `hex_value` and a table of hex digits, and grpcmeta tested lower-case letters and digits in line.  No signature and no answer changes.
- The toolchain floor is 0.26.3, the release that has these calls.

## 0.1.0 — 2026-11-03

### Fixed

- **A server answers as soon as it has read the request head.**
  `on_headers` on a server leaves the call in `GrpcHeadersSent` — the
  request head has crossed and the response head has not — instead of
  `GrpcOpen`, and `start_response` accepts a response head there, so a
  bidirectional call can start while the client is still sending.
  `trailers_only` is accepted there too, so a refusal goes out the
  moment the path is read.
- **A server's response head is tracked across the client's
  half-close.**  `start_response` after the half-close keeps the call
  `GrpcHalfClosedRemote` instead of reopening it; a second head is
  refused in every state; `send_message` and `finish_response` on a
  server are refused until the head has gone, because a trailers frame
  with no head before it carries no `:status`.
- A `grpc-timeout` value that names more nanoseconds than an Int holds is answered as the largest Int instead of overflowing the multiplication.

### Added

- `grpccall.response_started(c)` — whether a server's response head
  has gone out, which is what a host asks to choose between
  `trailers_only` and `finish_response`.  `GrpcCall` gains the field
  that holds it; the struct is opaque, and a caller builds one with
  `grpccall.call`.

This release requires novo 0.23.0 or later.

## 0.1.0 — 2026-10-11

**The implementation.**  Every body the interface release published as
`todo()` is written.  `novo test --isolate tests` is green over two
suites and 103 tests, no run reports a leak, and the merged per-line
coverage of `src/` is 661 of 662 instrumented lines — every line but
the one the marker below excuses.

### Added

- `grpcframe` — the five-byte prefix written into the caller's cursor
  and read back, both size limits checked before a byte is reserved,
  and the deframer: `feed` cuts every whole message out of what
  arrived, `finish` says how much the stream still owed, and `need` is
  the exact number the next chunk has to bring rather than a hint.
- `grpcstatus` — the seventeen codes through their numbers, their
  names and their decoding legs, the retryable subset, the two tables
  that map an HTTP status and an HTTP/2 reset onto a code, the
  percent-encoding of `grpc-message` in both directions, and the
  trailers value a call ends with.
- `grpcmeta` — metadata and its three name rules, refused rather than
  corrected, the `application/grpc` content type with its `+subtype`
  forms, and `grpc-timeout` in both directions with the eight-digit
  bound the unit grammar imposes.
- `grpcsvc` — `/package.Service/Method` built and parsed, the service
  and method descriptors over protobuf-nv's, the four streaming shapes
  and the message count each of them answers.
- `grpccall` — one call as a state machine: the two starts, the four
  receives, the sends and the half-close, the header sets it builds
  for the wire, and a refusal that names what was asked for and the
  state the call was actually in.
- `grpcerr` — the two refusal enums, their `message` impls and
  `decode_offset`, which is -1 rather than 0 for the variants that are
  about a stream rather than a byte in it.
- `tests/grpc_edge_tests.nv` — 36 tests over what the oracle suite
  leaves: all seventeen codes both ways, every variant of both enums
  rendered, the timeout grammar at its bound, a chunk boundary inside
  the five-byte prefix, the metadata rules name by name, and every
  send refusal a call answers.
- The toolchain floor moves to 0.20.2, the compiler this release was
  built, tested and measured against.

### Known

- **One `!` inside a struct literal is written as a `match` instead.**
  A struct literal whose earlier field allocates and whose later field
  ends in `!` leaks the earlier field's value when that `!` propagates
  an `Err`.  It is filed as
  `memory-perceus/a-bang-in-an-aggregate-literal-leaks-the-field-evaluated-before-it`
  and reproduced against 0.20.2 while this was written.
  `grpccall.trailers_of_headers` read `grpc-status-details-bin` with
  such a `!`, after the decoded `grpc-message`, and leaked one string
  per refused details value; the field is now read with a `match` and
  the literal holds names only.  Put back when the filing closes.
- **One line under `src/` is excused rather than covered.**
  `grpccall.on_trailers` refuses a message that arrived before any
  headers, and no peer can reach it: `on_data` refuses that message
  first.  The `// cov: skip` marker above the line says so.

## 0.0.5 — 2026-10-25

A call that passes a variable to a `var` parameter now writes the `var` marker, which the 0.21.1 compiler asks for (E2050).  The package needs Novo 0.21.1 or later.  A file that names a sibling module's type, function or constant now has the `use` line for that module (E2033, E2003).  No signature and no behaviour changed.

## 0.0.4 — 2026-09-28

The dependency ranges move to the dependencies' current releases.  A
pre-1.0 caret range admits only the release it names, so the old
ranges held this package on interface releases, and a program could
not take this package beside those packages' current releases.  No
signature in this package changed.

- protobuf-nv: `^0.0.1` to `^0.1.0`.

## 0.0.3 — 2026-09-25

The package builds with novo 0.11.  Every body is still `todo()`.

- The lock file moves leb128-nv 0.1.5 to 0.1.7, varint-nv 0.1.4 to 0.1.6
  and zigzag-nv 0.1.4 to 0.1.5.  leb128-nv 0.1.5 and varint-nv 0.1.4
  write into lists through names that are not declared `var`, which novo
  0.11 refuses (E2038), so this package did not build with novo 0.11
  against them.  No requirement in the manifest changed.
- A `mut` parameter is written `var`, the spelling `novo fmt` writes.
  The two spellings mean the same thing, and no signature changed.

## 0.0.2 — 2026-09-15

README rewritten to the package README style guide (docs/writing-a-readme.md); no change to the interface.

## 0.0.1 — 2026-09-11

The **interface**, before anyone implements it.  Every signature, every
type and every effect row is published; every body is `todo()`, and the
release is stamped `NOT IMPLEMENTED — interface only`.  Adding this
package works and calling it panics.

- Five modules.  `grpcframe` is the five-byte length prefix and the
  deframer that reads it back; `grpcstatus` is the seventeen codes and
  the two trailers that carry one; `grpcmeta` is metadata, the content
  type and `grpc-timeout`; `grpcsvc` is `/package.Service/Method` over
  protobuf-nv's descriptors; `grpccall` is one call as a state machine.
- **`GrpcAction` is the load-bearing interface.**  Every call function
  answers a step holding the call, the events the caller learned and
  the actions the host must perform.  Nothing here writes a byte
  anywhere, and a host that walks the action list in order has
  implemented gRPC.
- **What the host provides is written down**: an HTTP/2 stream —
  HEADERS, DATA, TRAILERS, per-stream flow control, RST_STREAM — plus
  the clock and the compression.  Header pairs and byte chunks are the
  whole of the interface between the two, so a host can drive this
  package over any HTTP/2 implementation it has.
- **HTTP/2 is a named gap.**  `http-codec-nv` is HTTP/1.1 and cannot
  carry gRPC: no request trailers, no two independent directions, no
  per-stream flow control.  The missing package is `http2-nv` — frames,
  HPACK, the stream machine, flow control — and it is not a gRPC
  package, which is why it does not belong here.  `grpc-nv` is the
  `host` layer above both.
- **Five things a wrong implementation gets wrong quietly** are each a
  test: the length is big-endian while the protobuf inside it is not;
  `M` is minutes and `m` is milliseconds; `grpc-message` is
  percent-encoded; a trailers-only response is a HEADERS frame and a
  client that assumed otherwise waits forever; a proxy must decrement
  the deadline, because `grpc-timeout` is a duration and not an
  instant.
- **A status is not a transport fault**, and the two are different
  types.  `is_retryable` is true for `UNAVAILABLE` and nothing else —
  `DEADLINE_EXCEEDED` is false because the deadline may have passed
  after the work succeeded.
- **`GrpcFrameHead` is not a `@value` struct**, and the comment on it
  says why: a header read is fallible, so it is a `Result` payload, and
  a `@value` struct cannot be one (E2015).
- Depends on protobuf-nv for `PbService`, `PbMethod` and `PbStreaming`
  — a caller that fetched a descriptor from a reflection service hands
  the same values here.  No compression dependency: the flag says that
  a message is compressed and `grpc-encoding` says with what.
- No device claim: gRPC needs HTTP/2, and a device that could afford
  HPACK's dynamic table and per-stream flow control would not be using
  gRPC.
- Every value is from `PROTOCOL-HTTP2.md` or `grpc/status.proto`.

### Design notes

- The implementation this interface was checked against is `tonic`
  (Rust, MIT), whose codec half covers the same ground: the framing,
  the status codes, the metadata rules and the call state machine.
  gRPC's own `PROTOCOL-HTTP2.md` and `grpc/status.proto` are the
  specification.
