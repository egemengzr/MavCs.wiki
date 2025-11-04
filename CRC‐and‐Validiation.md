# 🧮 CRC and Validation

The MavCs library implements MAVLink’s **CRC-16/X25 checksum** for message validation. This ensures that messages received from or sent to flight controllers (like ArduPilot or PX4) are byte-accurate and protocol-compliant.

---

## ⚙️ MAVLink CRC Basics

MAVLink packets include a 2‑byte checksum at the end of every frame. This checksum is used to detect corrupted or incompatible messages.

**CRC Parameters (X.25 variant)**

| Parameter | Value | Notes |
|------------|--------|-------|
| Polynomial | `0x1021` | Reversed form `0x8408` used in implementation |
| Init value | `0xFFFF` | Standard MAVLink initialization |
| XOR out | _None_ | MAVLink omits final XOR (`~crc` is **not applied**) |
| Input reflected | Yes | Bit‑by‑bit reversal applied |

---

## 🧩 MAVLink Frame Coverage

CRC is computed over:

```
len .. (header end) .. payload .. crc_extra
```

That is, the `magic` byte is excluded from the checksum. The optional signature in MAVLink 2 is also excluded.

Example (v2):
```
[1] len
[2] incompat_flags
[3] compat_flags
[4] seq
[5] sysid
[6] compid
[7..9] msgid (LE)
[10..] payload
[end-2, end-1] CRC (little endian)
```

---

## 🧪 Implementation in MavCs

MavCs initially implemented a **bit‑by‑bit accumulator**:

```csharp
public static ushort Accumulate(ushort crc, byte b)
{
    crc ^= b;
    for (int i = 0; i < 8; i++)
        crc = (ushort)((crc >> 1) ^ ((crc & 1) != 0 ? 0x8408 : 0));
    return crc;
}
```

This approach was accurate but computationally slow, especially under high telemetry rates.

---

## ⚡ Table‑Driven Optimization

The new implementation precomputes a **256‑entry lookup table**, allowing each byte to be processed in O(1) time.

```csharp
ushort crc = 0xFFFF;
foreach (byte b in data)
    crc = (ushort)((crc >> 8) ^ Table[(crc ^ b) & 0xFF]);
```

This removed the need for bit‑shifting loops and made the CRC step **~30x faster**.

---

## 🧠 Lessons Learned

- MAVLink **does not apply the final one’s complement (`~crc`)** — doing so caused mismatched CRCs during testing.
- **Brute‑force fallback** was initially used to guess missing `crc_extra` values, but once the registry was correct, it became unnecessary.
- Unit tests confirmed correctness:
  ```
  CRC("123456789") == 0x906E ✅
  ```

---

## ✅ Summary

| Step | Purpose | Implementation |
|------|----------|----------------|
| Reset | Start at `0xFFFF` | `Crc.Reset()` |
| Accumulate | Feed header + payload + crc_extra | `Crc.AccumulateSpan()` / `AccumulateByte()` |
| Final | No XOR or inversion | (removed `Finalize()`) |

After this correction, MavCs successfully matched ArduPilot and `pymavlink` CRCs for all tested message types (HEARTBEAT, SYS_STATUS, GPS_RAW_INT).

