# NFC chip UID for AFC and other ACE drivers

The OpenCubic beta exposes the physical NFC chip identifier for each slot. Two spools
can have the same material, color and SKU but different chip UIDs. Use the UID to look
up a tag in an inventory system. Keep the SKU for product identification.

| Firmware | Read cached information | UID location |
|---|---|---|
| ACE 1 Pro v1.1.3 beta | JSON `get_filament_info` | `result.uid` |
| ACE 2 Pro v1.0.8 beta | Protobuf `GET_FILAMENT_INFO` (command 13) | `FilamentInfoResponse.uid` (field 13) |

This is an extension to the **ACE protocol**. A driver connected through printer firmware
or a bridge needs that layer to decode and forward the field. Updating the ACE alone does
not add a UID to the printer UI, MQTT messages or a host API. The examples below describe
the ACE side of the connection. Integration with AFC has not been tested.

## Reading a slot

Use the existing connection and requests. No new command or change to the heartbeat is
required. Slots 1–4 use indices **0–3** within each ACE. Key cached data by ACE and slot.

1. On connection, read the status of each slot. Repeat when a slot changes state.
2. On removal or when identification starts, clear the previous UID. Discard delayed
   replies from a previous insertion, even if the slot index matches.
3. When identification ends, request filament information for both `IDENTIFIED` and
   `UNKNOWN`. A driver that only queries identified spools misses readable tags with
   unknown material.
4. Save the returned UID independently of SKU, color and material. A missing or empty
   field clears the cached UID. Older firmware may omit it entirely.

| State | ACE 1 `get_status` → `result.slots[i].rfid` | ACE 2 `GET_STATUS` (6) → `slot_status[i].filament` |
|---|---:|---:|
| Empty | 0 | 0 |
| Unknown material | 1 | 1 |
| Identified | 2 | 2 |
| Identifying | 3 | 3 |

The UID is in the **filament information response**. Status polling alone does not return it.

## ACE 1 Pro · JSON

Request information for the first slot.

```json
{"id":123,"method":"get_filament_info","params":{"index":0}}
```

Example response with unrelated fields omitted.

```json
{
  "id": 123,
  "code": 0,
  "result": {
    "index": 0,
    "rfid": 2,
    "uid": "04A1B2C3D4E5F6",
    "sku": "AHPEBW-102",
    "type": "PETG"
  },
  "msg": "success"
}
```

Match the response ID and check the response code before using `result`. The beta
returns `"uid":""` when no UID is available. Allow additional JSON properties.

## ACE 2 Pro · Protobuf

Both commands use the existing `RfidRequest` with `uint32 index = 1` and return
`FilamentInfoResponse`. Use the cached command for routine polling.

| Command | ID | Behavior |
|---|---:|---|
| `GET_FILAMENT_INFO` | 13 | Read the cached slot data. Check the slot state separately for material recognition. |
| `FILAMENT_IDENTIFY` | 68 | Attempt an active read. If `code` is `READFAILED` (6), the reply can still carry a UID. Treat material fields as unavailable. |

Add this line **inside the existing** `FilamentInfoResponse` and regenerate the bindings.
Keep fields 1–12 unchanged.

```proto
string uid = 13;
```

For nanopb, use `string uid = 13 [(nanopb).max_size = 21];` instead. This reserves
space for a terminating null byte. The current firmware reports 8 or 14 hex characters.
A proto3 decoder returns the default empty string when the field is absent. Likewise,
an omitted slot index defaults to zero.

For a manual decoder, field 13 uses wire type 2 (length-delimited). Its key byte is
`0x6A`. The next varint is the number of ASCII bytes. For example, the following
field decodes to `DC27D402`.

```text
6A 08 44 43 32 37 44 34 30 32
```

Parse the message by field number and wire type. Field order can vary and other
length-delimited fields may contain the same byte sequence. Check frame length and CRC
before decoding. Allow up to 256 bytes for a complete ACE 2 transmit frame, including
10 bytes of framing. The existing one-byte payload length remains unchanged.

## UID format and example code

The value is an uppercase hexadecimal string in chip byte order, without separators,
a prefix, cascade markers or check bytes. Preserve leading zeros. These examples use
a decoded JSON response and generated Python Protobuf bindings.

```python
import re

def chip_uid(value):
    if isinstance(value, str) and re.fullmatch(r"[0-9A-F]{8}(?:[0-9A-F]{6})?", value):
        return value
    return None

def ace1_uid(reply):
    if reply.get("code") != 0:
        return None
    return chip_uid(reply.get("result", {}).get("uid"))

def ace2_uid(reply, command):
    if reply.code != 0 and not (command == 68 and reply.code == 6):
        return None
    return chip_uid(getattr(reply, "uid", ""))
```

The OpenSpool `spool_id` and `OS-<UID>` fallback SKU remain separate from this field.
A tag can move between spools, and UIDs can be duplicated. Avoid treating the UID as
proof of ownership or as a guaranteed unique spool record.

## Beta testing

Use the [matching beta image](how-to-flash.md#choosing-an-nfc-beta-image). ACE 1 Pro
hardware reports are especially useful. The ACE 2 Pro has been tested on a Kobra X
with Anycubic and Bambu Lab spools in both neighbor positions.

- Insert a tagged spool, then replace it with a different spool of the same SKU.
  The UID should change. Removing the spool should clear it.
- Try a readable tag with an unknown material format. Report whether a UID is present
  even when the material remains unknown.
- For slots 1–2 or 3–4, first let one spool finish identification. Position its tag
  near the shared reader and insert the second spool. Repeat with the roles reversed.
  Try same-brand pairs as well as mixed pairs.

The firmware can select and silence a known neighbor before retrying. If two unknown
tags respond together, identification may need to wait for spool movement.

Report results in [OpenCubic issue #11](https://github.com/Jupsi/OpenCubic/issues/11).
Include the ACE model, beta filename, printer or driver version, slot numbers, tag
brands, recognition states and whether the two UIDs stayed distinct. If you have
no access to raw ACE responses, report the visible material and color separately.
You can redact UID values while keeping their lengths and distinguishing the tags.
