# Architecture

## 1. Components

SEE separates protocol encoding, transfer framing, and transport representations.

```text
Consumer application
        |
Public API
        |
Protocol core
  - envelope model
  - deterministic CBOR codec
  - validation and integrity
  - bounded compression
        |
Transfer engine
  - fragmentation
  - bounded reassembly
  - cancellation and expiration
        |
Transport adapters
  - file
  - clipboard
  - QR
  - WebRTC payload mapping
```

Transport-specific APIs live in the file, clipboard, QR, and WebRTC adapters.

## 2. Package entry points

The package exposes independent ESM entry points:

- `@weluvabid/signaling` — envelope, fragmentation, reassembly, limits and typed errors.
- `@weluvabid/signaling/file` — Blob/File import and export.
- `@weluvabid/signaling/clipboard` — clipboard adapter using an injected `ClipboardPort`.
- `@weluvabid/signaling/qr` — QR frame encoding and image decoding using the optional `qr` peer dependency.
- `@weluvabid/signaling/webrtc` — WebRTC description and ICE payload mapping, plus an ICE gathering observer.

## 3. Runtime strategy

The core uses Web Crypto for secure identifiers and SHA-256. Compression uses the standard Compression Streams API with the `deflate` format. Runtime requirements are Web Crypto, `Blob`, and stream support for the operations that use them. QR image decoding runs in a browser and accepts an already loaded `HTMLImageElement`.

## 4. Ownership and concurrency

Each `FragmentReassembler` instance owns its transfer state. Transfers are isolated by transfer ID and bounded by per-transfer and aggregate resource limits.

Input byte arrays are copied before being held across async operations. The reassembler owns fragment buffers and releases them on completion, failure, expiration, abort, and clear. A bounded cache keeps completed transfer IDs to prevent duplicate completion events.

## 5. Error handling

Public failures use `SignalingError` with a stable error code, safe details, and the original cause where an underlying operation failed. Malformed input, unsupported states, invalid transitions and resource-limit violations produce explicit errors.

## 6. Dependencies

SEE uses `cborg` for CBOR serialization and the optional `qr` peer dependency for QR encoding/decoding. Property-based tests and Playwright cover protocol behaviour and browser integrations.

## 7. Build and exports

The package publishes ESM entry points with TypeScript declarations. Export targets point to generated `dist` artifacts. The package file list includes `dist`, documentation, README, license, and security information; `scripts/verify-package.mjs` checks package contents and export targets.
