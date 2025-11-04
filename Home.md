# 🛰️ MavCs – Lightweight MAVLink library for .NET

MavCs is a minimal yet extensible MAVLink v1/v2 implementation written in C#. It focuses on **SOLID architecture**, **auto-discovered messages**, and **runtime extensibility**.

---

## 🚀 Features

- ✅ MAVLink v1 & v2 frame support (0xFE / 0xFD)
- ⚙️ Attribute-based message definitions (`[MavMessage(Id, CrcExtra)]`)
- 🧱 Auto-registered serializers and decoders
- 🌐 Async UDP transport layer
- 🧮 Table-driven CRC-16/X25 for fast checksum
- 🧰 Built-in message types (`HEARTBEAT`, `SYS_STATUS`, etc.)
- 🧪 Tested with ArduPilot `sim_vehicle.py` and `pymavlink`

---

## 🧩 Architecture Overview

| Layer     | Namespace              | Responsibility                        |
| --------- | ---------------------- | ------------------------------------- |
| Protocol  | `MavCs.Core.Protocol`  | Frame parsing, writing, CRC           |
| Messages  | `MavCs.Core.Messages`  | MAVLink message structures            |
| Runtime   | `MavCs.Core.Runtime`   | Encoder, Decoder, Message Factory     |
| Registry  | `MavCs.Core.Registry`  | Known message registry, CRC extras    |
| Transport | `MavCs.Core.Transport` | UDP / serial link handling            |
| LiveTest  | `MavCs.LiveTest`       | Integration runner (ArduPilot bridge) |

For more details on these layers, see:

- [Architecture](./Architecture.md) → High-level system structure and module interactions.
- [Message Registry](./Message-Registry.md) → How message attributes and CRC extras are discovered.
- [Frame Parsing](./Frame-Parsing.md) → MAVLink v1/v2 binary layout and TryParse logic.
- [Encoder & Decoder](./Encoder-Decoder.md) → How messages are serialized/deserialized.
- [CRC and Validation](./CRC-and-Validation.md) → Checksum, validation rules, and edge cases.
- [Contributing](./Contributing.md) → Adding new messages, tests, or core improvements.

---

## 📡 Example – Sending a Heartbeat

```csharp
await using var udp = new MavLinkUdpTransport(14550, "127.0.0.1", 14551);
var encoder = new MavLinkEncoder(new KnownMessages());
var buf = new ArrayBufferWriter<byte>();

var msg = new HeartbeatMessage {
    Type = 6, Autopilot = 8, BaseMode = 0x81,
    CustomMode = 0x11223344u, SystemStatus = 4, MavlinkVersion = 3
};

encoder.WriteV1(msg, sequence: 1, systemId: 255, componentId: 190, output: buf);
await udp.SendAsync(buf.WrittenMemory);
```

---

## 🧪 Live UDP Test

**Run ArduPilot SITL:**

```bash
sim_vehicle.py -v ArduCopter -L KSFO --out=udp:127.0.0.1:14551
```

**Then start MavCs LiveTest:**

```bash
dotnet run -p MavCs.LiveTest
```

Expected output:

```
➡️ Sent Heartbeat
⬅️ Decoded: SYS_STATUS
⬅️ Decoded: HEARTBEAT
```

---

## 🧮 CRC Implementation

MavCs uses **table-driven CRC-16/X25**\
(poly `0x1021`, reflected `0x8408`, init `0xFFFF`, xorout `0xFFFF`).

```csharp
crc = Crc.Reset();
crc = Crc.AccumulateSpan(crc, data);
```

Reference test vector:\
`CRC("123456789") == 0x906E` ✅

For deeper insight into how CRCs are computed and validated per frame version, see [CRC and Validation](./CRC-and-Validation.md).

---

## 📘 Documentation Roadmap

| Section                                       | Description                                      |
| --------------------------------------------- | ------------------------------------------------ |
| [Architecture](./Architecture.md)             | Explains system layers and relationships         |
| [Message Registry](./Message-Registry.md)     | Details attribute-based message discovery        |
| [Frame Parsing](./Frame-Parsing.md)           | Covers MAVLink v1/v2 decoding process            |
| [Encoder & Decoder](./Encoder-Decoder.md)     | Explains serialization/deserialization internals |
| [CRC and Validation](./CRC-and-Validation.md) | Describes CRC algorithms and rules               |
| [Contributing](./Contributing.md)             | How to extend or maintain the project            |

Use this order for learning the internals step-by-step.

---

## 📘 Related Links

- [MAVLink Protocol Specification](https://mavlink.io/en/)
- [ArduPilot Developer Docs](https://ardupilot.org/dev/docs/mavlink.html)
- [PX4 MAVLink Guide](https://docs.px4.io/main/en/middleware/mavlink.html)

---

> 🧭 Next: [Architecture →](./Architecture.md)

