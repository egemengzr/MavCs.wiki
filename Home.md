# 🛰️ MavCs – Lightweight MAVLink library for .NET

MavCs is a minimal yet extensible MAVLink v1/v2 implementation written in C#.  
It focuses on **SOLID architecture**, **message auto-discovery**, and **runtime extensibility**.

---

## 🚀 Features
- ✅ Full MAVLink v1/v2 frame support (magic 0xFE / 0xFD)
- ⚙️ Attribute-based message definitions (`[MavMessage(Id, CrcExtra)]`)
- 🧱 Auto-registered serializers and decoders
- 🌐 UDP transport layer with async I/O
- 🧮 Table-driven CRC-16/X25 for fast checksums
- 🧰 Ready-to-use messages (e.g. `HEARTBEAT`, `SYS_STATUS`)
- 🧪 Tested with ArduPilot `sim_vehicle.py` and `pymavlink`

---

## 🧩 Architecture Overview
MavCs is structured in independent layers:

| Layer | Namespace | Responsibility |
|--------|------------|----------------|
| Protocol | `MavCs.Core.Protocol` | Frame parsing/writing, CRC |
| Messages | `MavCs.Core.Messages` | Message definitions |
| Runtime | `MavCs.Core.Runtime` | Encoder, Decoder, Message Factory |
| Registry | `MavCs.Core.Registry` | Known message registry, CRC extras |
| Transport | `MavCs.Core.Transport` | UDP, serial or simulated links |
| LiveTest | `MavCs.LiveTest` | Integration runner (ArduPilot bridge) |

---

## 📡 Example: Sending a Heartbeat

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