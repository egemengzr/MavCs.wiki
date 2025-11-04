# ⚙️ Encoder & Decoder (MAVLink Serialization)

This document describes how **MavCs** converts between MAVLink messages and raw binary frames using `MavLinkEncoder`, `MavLinkDecoder`, and `MavMessageFactory`. The goal is to handle both MAVLink v1 and v2 formats with correctness, efficiency, and minimal allocation.

---

## 1. Overview

MAVLink communication in **MavCs** follows a two-stage pipeline:

- **Encoding:** Converts a high-level message (e.g., `HeartbeatMessage`) into a serialized `FrameV1` or `FrameV2` binary stream.
- **Decoding:** Parses a raw byte stream from a transport layer (e.g., UDP) back into a strongly-typed message object.

### Components

| Component | Role |
|------------|------|
| `MavLinkEncoder` | Serializes a message into MAVLink frame format |
| `MavLinkDecoder` | Extracts frames and validates CRC/version |
| `MavMessageFactory` | Deserializes payloads into concrete message classes |
| `KnownMessages` | Provides `crc_extra` for correct frame validation |

---

## 2. Encoding Pipeline

### Basic Flow

1. Select protocol version (`WriteV1` or `WriteV2`).
2. Allocate a `FrameBase` (either `FrameV1` or `FrameV2`).
3. Write header fields: magic, len, seq, sysid, compid, msgid.
4. Serialize the message payload (fields in wire order).
5. Append CRC (computed using table-driven X.25 CRC + `crc_extra`).
6. Optionally append signature (v2 only).

### Example: WriteV1

```csharp
var encoder = new MavLinkEncoder(new KnownMessages());
var buf = new ArrayBufferWriter<byte>();
encoder.WriteV1(hb, sequence: seq++, systemId: 255, componentId: 190, output: buf);
await udp.SendAsync(buf.WrittenMemory);
```

### Key Details
- **CRC-extra** is fetched via `KnownMessages.GetCrcExtra()`.
- Payloads are written directly using reflection or cached field maps.
- Sequence number is provided externally to ensure sync with the vehicle.
- The encoder is stateless — can be reused concurrently.

---

## 3. Decoding Pipeline

### Basic Flow

1. The `MavLinkDecoder` reads from an input span.
2. Magic byte determines version (0xFE → v1, 0xFD → v2).
3. The corresponding `FrameV1.TryParse()` or `FrameV2.TryParse()` is called.
4. CRC is computed and verified against the frame.
5. If valid, the frame is passed to `MavMessageFactory.TryDeserializeFrame()`.

### Message Deserialization

The `MavMessageFactory` uses reflection to map the `MessageId` field to a concrete class annotated with `[MavMessage(Id = ..., CrcExtra = ...)]`. Fields are populated sequentially according to MAVLink’s defined field order and data sizes.

Example:
```csharp
if (factory.TryDeserializeFrame(parsedFrame, out var msg))
{
    Console.WriteLine($"Decoded: {msg.GetType().Name}");
}
```

---

## 4. Error Handling & Safety

| Case | Handling |
|------|-----------|
| Partial frames | Decoder returns `false` until complete frame arrives |
| CRC mismatch | Frame rejected; logged for diagnostics |
| Unknown msgid | Frame ignored (no registered message class) |
| Version mismatch | Detected via magic byte; auto-recovered |

**Type safety:** all decoded messages are instantiated as strongly-typed classes implementing `IMavMessage`. Field deserialization respects struct layout, endianness, and numeric precision.

---

## 5. Performance & Design Notes

- Uses **table-driven CRC** (256-entry lookup) to avoid bitwise loops.
- Employs **`System.Buffers.ArrayBufferWriter`** and **`Span<byte>`** APIs for zero-allocation I/O.
- Reflection calls are **cached** per message type to minimize overhead.
- The encoder/decoder layers are transport-agnostic and thread-safe.

---

## 6. Example Workflow

```
┌────────────────────────────────────┐
│ Application Message (e.g. Heartbeat) │
└──────────────┬─────────────────────┘
               │ Encode
               ▼
┌────────────────────────────────────┐
│ MavLinkEncoder → FrameV1/V2 (binary) │
└──────────────┬─────────────────────┘
               │ Send via UDP/TCP/Serial
               ▼
┌────────────────────────────────────┐
│ MavLinkDecoder → Frame parse + CRC │
│ MavMessageFactory → Object rebuild │
└────────────────────────────────────┘
```

---

## 7. Summary

The encoding and decoding subsystems form the backbone of MavCs communication. Together, they ensure **bit-perfect MAVLink compliance**, low latency, and seamless interoperability with existing ground control systems such as **QGroundControl**, **Mission Planner**, and **pymavlink**.