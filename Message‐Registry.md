# 🧾 Message Registry

The **Message Registry** module in MavCs handles discovery and mapping of all known MAVLink messages. Its purpose is to connect message identifiers (`msgId`) with their corresponding C# types and CRC extra values.

---

## 🧠 Overview

Every MAVLink message type (e.g., `HEARTBEAT`, `SYS_STATUS`, `ATTITUDE`) has two key identifiers:

| Property | Description | Example |
|-----------|-------------|----------|
| **msgId** | Unique numeric ID for the message | `0` → `HEARTBEAT` |
| **crc_extra** | One-byte checksum seed used in MAVLink CRC | `0x32` for `HEARTBEAT` |

MavCs discovers and manages this metadata dynamically using **reflection** and a custom `[MavMessage]` attribute.

---

## 🧩 The `[MavMessage]` Attribute

Each message class in `MavCs.Core.Messages` is decorated with a `MavMessageAttribute`:

```csharp
[MavMessage(Id = 0, CrcExtra = 0x32)]
public sealed class HeartbeatMessage : IMavMessage { ... }
```

This associates the class with its MAVLink `msgId` and `crc_extra`. The reflection-based registry later collects these at runtime.

---

## 🧱 KnownMessages Class

The **KnownMessages** registry centralizes message metadata:

```csharp
public sealed class KnownMessages : IMessageRegistry
{
    private static readonly ConcurrentDictionary<uint, byte> _crcExtra = new();

    public byte? GetCrcExtra(uint messageId)
        => _crcExtra.TryGetValue(messageId, out var extra) ? extra : null;

    private static void EnsureInitialized()
    {
        Assembly asm = typeof(MavMessageAttribute).Assembly;
        foreach (Type t in asm.GetTypes())
        {
            var attr = t.GetCustomAttribute<MavMessageAttribute>();
            if (attr is null) continue;
            _crcExtra[attr.Id] = attr.CrcExtra;
        }
    }
}
```

When `KnownMessages` is instantiated, it scans all message types once and caches their CRC extras. This ensures:
- ✅ Fast lookups during decoding
- ✅ No need for code generation or hard-coded tables
- ✅ Thread-safe initialization (via `ConcurrentDictionary`)

---

## 🔍 Usage in Encoding and Decoding

- **Encoding**: `MavLinkEncoder` requests the CRC extra from `KnownMessages` before finalizing the checksum.
- **Decoding**: `MavLinkDecoder` verifies incoming frames by recomputing CRC with the correct `crc_extra`.

Example flow:
```csharp
var registry = new KnownMessages();
var encoder = new MavLinkEncoder(registry);
var decoder = new MavLinkDecoder(registry);
```

---

## 🧮 Why It Matters

MAVLink's safety relies heavily on the CRC_EXTRA byte — if sender and receiver disagree on it, the frame is rejected.

By having `KnownMessages` generate the table automatically, MavCs:
- Prevents silent message corruption
- Guarantees forward compatibility for new message types
- Allows external assemblies to contribute new messages dynamically

---

## ✅ Summary

| Concept | Role | Implementation |
|----------|------|----------------|
| `MavMessageAttribute` | Defines MAVLink message metadata | Used in `Core.Messages` |
| `KnownMessages` | Discovers and caches message info | Reflection + `ConcurrentDictionary` |
| `crc_extra` | Ensures frame compatibility | Injected in encoder/decoder CRC routines |

> Once `KnownMessages` was integrated, all CRC mismatches due to missing seeds disappeared — this was a critical step toward full interoperability with ArduPilot and PX4.

