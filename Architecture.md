# 🧩 Architecture

MavCs follows a modular and SOLID-inspired architecture that separates MAVLink responsibilities into clear, self-contained layers. Each layer is designed for easy extensibility and testability.

---

## 🧱 Layer Overview

| Layer | Namespace | Responsibility |
|--------|------------|----------------|
| **Protocol** | `MavCs.Core.Protocol` | Frame parsing, writing, CRC handling |
| **Messages** | `MavCs.Core.Messages` | MAVLink message definitions and serialization attributes |
| **Runtime** | `MavCs.Core.Runtime` | Encoder, Decoder, and dynamic Message Factory |
| **Registry** | `MavCs.Core.Registry` | Known message registration and CRC extras lookup |
| **Transport** | `MavCs.Core.Transport` | Communication interfaces (UDP, serial, etc.) |
| **LiveTest** | `MavCs.LiveTest` | Integration and real-world validation using ArduPilot SITL |

---

## ⚙️ Design Principles

- **SOLID compliance:** Each class serves one clear responsibility.
- **Runtime extensibility:** New MAVLink message types are auto-discovered using `[MavMessage(Id, CrcExtra)]` attributes.
- **Version flexibility:** Full MAVLink v1 and v2 frame support with automatic version detection.
- **Transport independence:** MAVLink communication can occur over any stream-like transport.

---

## 🧩 Key Components

### `FrameBase`, `FrameV1`, and `FrameV2`
Defines the core binary MAVLink frame structure, with v2 supporting signatures and extended headers.

### `MavLinkEncoder` / `MavLinkDecoder`
Handle serialization and deserialization of message objects, automatically resolving CRC extras.

### `KnownMessages`
Discovers message definitions from loaded assemblies and maps message IDs to CRC_EXTRA values.

### `MavLinkUdpTransport`
Implements async UDP communication. Used by the LiveTest project to interact with ArduPilot.

---

## 🧪 Example Flow

```
Incoming UDP packet → FrameV2.TryParse → MavLinkDecoder → MavMessageFactory → Deserialized C# Message
```

This modular chain allows seamless parsing, logging, and forwarding of MAVLink traffic in both directions.

