# 📦 Frame Parsing (MAVLink v1 & v2)

This document describes how **MavCs** parses MAVLink frames (both v1 and v2). The goal is to transform raw byte streams (typically from UDP) into structured `FrameV1` or `FrameV2` objects in a reliable and performant way.

---

## Overview

- **Little-endian**: Multi-byte fields (msgid, CRC, etc.) are little-endian.
- **Magic byte**: v1 → `0xFE`, v2 → `0xFD`. This byte determines the protocol version.
- **Strict validation**: Length, header, payload, CRC, and optional signature are verified.
- **Zero-trim (v2 only)**: MAVLink 2 allows trailing zero bytes in the payload to be truncated. The parser must handle this gracefully.
- **Signature (optional)**: For MAVLink 2, if `incompat_flags & 0x01 != 0`, a 13-byte signature follows the CRC.

---

## MAVLink v1 Frame Layout

```
[0]  magic = 0xFE
[1]  len
[2]  seq
[3]  sysid
[4]  compid
[5]  msgid (1 byte)
[6..] payload (len bytes)
[end-2, end-1] CRC (LE)
```

**CRC coverage (v1)**  
`len .. msgid .. payload + crc_extra`  
(`magic` is **excluded** from the CRC calculation)

**Parsing steps (v1)**
1. Validate magic byte and minimum header size.
2. Read `len`, compute expected total length = `1 + HeaderV1Size + len + 2`.
3. Extract header fields.
4. **CRC**: start from `0xFFFF`, accumulate `len..compid+msgid` + payload + `crc_extra(msgid)`.
   No final XOR is applied.
5. Compare computed CRC with frame CRC (little-endian).
6. If valid, instantiate `FrameV1 { ... Payload = ... }`.

---

## MAVLink v2 Frame Layout

```
[0]  magic = 0xFD
[1]  len
[2]  incompat_flags
[3]  compat_flags
[4]  seq
[5]  sysid
[6]  compid
[7..9] msgid (24-bit, LE)
[10..] payload (len bytes)
[end-2, end-1] CRC (LE)
[opt 13] signature (if incompat_flags bit0 = 1)
```

**CRC coverage (v2)**  
`incompat_flags .. msgid(3) .. payload + crc_extra`  
(`magic` and `len` are excluded; the optional signature is excluded as well.)

**Parsing steps (v2)**
1. Validate magic and header length.
2. Read `len`, `incompat/compat`, `seq/sys/comp`, and `msgid (24-bit)`.
3. If `incompat_flags & 0x01 != 0`, add +13 to expected total size.
4. **CRC**: start at `0xFFFF`, accumulate from `incompat_flags` through `msgid` and payload, then add `crc_extra(msgid)`. No XOR.
5. Compare with frame CRC. If valid, extract optional signature.
6. Instantiate `FrameV2 { ... Payload = ..., Signature = ... }`.

> Note: `len` is **not** included in the MAVLink 2 CRC computation.

---

## Robustness & Error Handling

- **Incomplete data** → returns `false` until the full frame is available.
- **Unknown magic** → drops one byte and retries (resynchronization).
- **CRC mismatch** → frame rejected (previous brute-force fallback removed).
- **Signature mismatch** → rejected if signature bit is set but 13 bytes missing.

---

## Performance Notes

- **Table-driven CRC** (256-entry lookup) replaces bit-by-bit accumulation.
- Parsing is single-pass and allocation-free (except payload copy).

---

## Common Pitfalls

- **v1 vs v2 CRC scope** → v1 includes `len`; v2 excludes it.
- **Missing `crc_extra`** → causes consistent CRC mismatches.
- **Zero-trim (v2)** → `len` reflects only the non-zero payload.
- **`msgid` width** → 8-bit for v1, 24-bit for v2.

---

## Example Pseudo-code

### v1 TryParse
```csharp
bool TryParseV1(ReadOnlySpan<byte> buf, out FrameV1 f) {
    if (buf.Length < 1 || buf[0] != 0xFE) return false;
    if (buf.Length < 1 + HeaderV1Size) return false;
    byte len = buf[1];
    int total = 1 + HeaderV1Size + len + 2;
    if (buf.Length < total) return false;

    byte seq = buf[2], sys = buf[3], comp = buf[4], msg = buf[5];

    ushort crc = 0xFFFF;
    crc = AccSpan(crc, buf.Slice(1, HeaderV1Size));
    crc = AccSpan(crc, buf.Slice(1 + HeaderV1Size, len));
    crc = AccByte(crc, Registry.CrcExtra(msg));

    int ci = total - 2;
    ushort got = (ushort)(buf[ci] | (buf[ci + 1] << 8));
    if (crc != got) return false;

    f = new(...) { /* header + payload */ };
    return true;
}
```

### v2 TryParse
```csharp
bool TryParseV2(ReadOnlySpan<byte> buf, out FrameV2 f) {
    if (buf.Length < 1 || buf[0] != 0xFD) return false;
    if (buf.Length < 1 + HeaderV2Size) return false;

    byte len = buf[1];
    bool signed = (buf[2] & 0x01) != 0;
    int baseTotal = 1 + HeaderV2Size + len + 2;
    int total = baseTotal + (signed ? 13 : 0);
    if (buf.Length < total) return false;

    uint msgId = (uint)(buf[7] | (buf[8] << 8) | (buf[9] << 16));

    ushort crc = 0xFFFF;
    crc = AccSpan(crc, buf.Slice(2, HeaderV2Size - 1));
    crc = AccSpan(crc, buf.Slice(1 + HeaderV2Size, len));
    crc = AccByte(crc, Registry.CrcExtra(msgId));

    int ci = 1 + HeaderV2Size + len;
    ushort got = (ushort)(buf[ci] | (buf[ci + 1] << 8));
    if (crc != got) return false;

    f = new(...) { /* header + payload [+ signature] */ };
    return true;
}
```

---

## Related Components

| Component | Role |
|------------|------|
| `KnownMessages` | Provides `crc_extra` for message IDs |
| `Crc` | Contains Reset, AccumulateSpan, AccumulateByte (no final XOR) |
| `MavLinkDecoder` | Automatically selects v1 or v2, handles stream resync |

---

## Summary
MavCs parses MAVLink v1 and v2 frames accurately, efficiently, and in full compliance with the protocol specification. Correct field offsets, CRC coverage, and `crc_extra` values ensure bit-for-bit compatibility with **ArduPilot**, **PX4**, and **pymavlink** reference implementations.
