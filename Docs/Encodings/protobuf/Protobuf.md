# Protobuf encoding

This document specifies the SOIL message encoding using [Google Protocol Buffers](https://protobuf.dev).
The corresponding message definitions can be found in [soil.proto](soil.proto).
All definitions are contained in the protobuf package `soil`, e.g. the message type is `soil.PbMessage`.

> This encoding is implemented in the Swift core library, and for Java and Python in separate repositories next to their core libraries, but not for JavaScript (see [implementations](../Readme.md#implementations)).

### Table of contents

- [Message types](#message-types)
- [Message structure](#message-structure)
- [Data messages](#data-messages)
  - [Tree](#tree)
  - [Sample](#sample)
  - [Value](#value)
  - [Timestamp](#timestamp)
- [Request messages](#request-messages)
- [Deletion requests](#data-deletion-messages)
- [Subscription inclusion](#subscription-inclusion-messages)
- [Subscription exclusion](#subscription-exclusion-messages)
- [Subscription deletion](#subscription-deletion-messages)
- [Decoding rules](#decoding-rules)
- [Examples](#examples)
- [Value encoding](#value-encoding)

## Message types

There are currently six different messages in SOIL, defined in a protobuf enum:

```proto
enum PbMessageType {
    // Transmit a tree for a path (default if absent)
    DATA = 0;

    // Request a tree, including history
    REQUEST = 1;

    // Delete parts of a tree, including history
    DELETE = 2;

    // Request future updates for a path or tree
    SUBSCRIPTION_INCLUDE = 3;

    // Stop future updates for a path or tree
    SUBSCRIPTION_EXCLUDE = 4;

    // Clear subscription rules for a path or tree
    SUBSCRIPTION_CLEAR = 5;
}
```

Messages with an unknown message type are rejected.

## Message structure

All SOIL messages are encoded using the same protobuf message:

```proto
message PbMessage {
    PbMessageType type = 1;
    repeated string path = 2;
    optional double start_time = 3;
    optional double end_time = 4;
    optional uint64 count = 5;
    optional uint64 depth = 6;
    optional int64 id = 7;
    optional PbTree data = 8;
}
```

The fields correspond to the [message fields](../../Messages.md#message-fields) in the following way:

| Protobuf field | Message field | Encoding                                         |
|:---------------|:--------------|:-------------------------------------------------|
| `type`         | -             | The [message type](#message-types)               |
| `path`         | `path`        | The path components. An empty path has no entries |
| `start_time`   | `time`        | [Timestamp](#timestamp)                          |
| `end_time`     | `end`         | [Timestamp](#timestamp)                          |
| `count`        | `count`       | Unsigned integer                                 |
| `depth`        | `depth`       | Unsigned integer                                 |
| `id`           | `id`          | Signed 64-bit integer                            |
| `data`         | `data`        | [Tree](#tree), only used in data messages        |

The `id` is encoded as `int64`, i.e. as a varint of its two's complement bit pattern, like in the [binary encoding](../Binary.md#header-fields).
Negative ids are therefore always encoded with 10 bytes.

> The allowed value range for `id`, `count` and `depth` can differ depending on the platform, implementation and encoding.
> Applications are encouraged to use small, positive values for requests, and to check the compatibility of connected nodes (see [value ranges](../../Messages.md#message-fields)).

> Most fields are declared `optional`: Not setting the field indicates a `null` value,
> which is an important feature for the different message types.
> Decoders must check if the field was explicitly set, to distinguish "no value" from the default value.
> Encoders set a field if and only if it has a value, including default values like a `depth` of `0`.

All fields except `data` can be used with every message type, even if they currently have no meaning for that type, e.g. a `depth` in a data message.
Encoders write every field that is set, and decoders read every field that is present, regardless of the message type.
This way, encoders and decoders don't need to change if the fields are used by more message types in the future.
Components ignore fields that they don't use.

The `data` field is only used in data messages.
It is ignored in all other messages, and should not be sent.

## Data messages

Data messages use the following fields of a [generic message](#message-structure):

| Field        | Content                                                                 |
|:-------------|:------------------------------------------------------------------------|
| `type`       | Set to `DATA` (or omitted), see [message types](#message-types)         |
| `path`       | The top-level path of the transmitted `data`                            |
| `start_time` | The timestamp of the message, e.g. when it was created, or when a request was processed (see [messages](../../Messages.md#data-message)) |
| `count`      | The total number of messages of the response to the request with the `id` |
| `id`         | The id of the request to which this message responds                    |
| `data`       | The transmitted data, encoded as a [tree](#tree)                        |

Note that the fields `start_time`, `id`, and `count` can be `null`, in which case the respective field is not set.
A missing `data` field is decoded as an empty tree.

Unlike the [JSON encoding](../JSON.md#time), the `start_time` never applies to a sample.
Timestamps of samples are encoded within each [sample](#sample).

### Tree

Trees are used in [data messages](#data-messages), and are defined recursively:

```proto
message PbTree {
    // The samples at the node
    repeated PbSample samples = 8;

    // The children of that node
    map<string, PbTree> children = 9;
}
```

Each tree can contain a list of [samples](#sample), and a number of child trees, which are identified by their string component.

Senders should write the samples of a node sorted by timestamp, with the oldest sample first, but this is not required.
Receivers accept samples in any order.
If a child name appears multiple times in a node, then the last child is used.

### Sample

Samples are attached to [trees](#tree), and contain a value and an optional timestamp:

```proto
message PbSample {
    optional double time = 1;

    oneof value {
        sint64 integer = 2;
        double double = 3;
        string string = 4;
        bytes data = 5;
        PbPath path = 6;
        PbList list = 7;
        PbMap map = 8;
        PbNull null = 9;
    }
}
```

The `time` is encoded as a [timestamp](#timestamp).
A sample without `time` is decoded with a `null` timestamp, which is interpreted as the current time.
Decoders do not replace a missing timestamp with the current time.

The `value` is encoded as described in [value](#value).

### Value

Values are encoded using a protobuf `oneof`, which allows only one field to be set.
The same `oneof` is used in [samples](#sample), and in the `PbValue` message, which represents the elements of lists and maps:

```proto
message PbValue {
    oneof value {
        sint64 integer = 2;
        double double = 3;
        string string = 4;
        bytes data = 5;
        PbPath path = 6;
        PbList list = 7;
        PbMap map = 8;
        PbNull null = 9;
    }
}
```

The field numbers are identical in `PbSample` and `PbValue`, so that both messages encode a value in the same way.
Each SOIL type is mapped to one field:

| SOIL Type | Field     | Protobuf type | Content                                                       |
|:----------|:----------|:--------------|:--------------------------------------------------------------|
| Null      | `null`    | `PbNull`      | Always `NULL_VALUE`                                           |
| Integer   | `integer` | `sint64`      | 64-bit signed integer, encoded as ZigZag varint               |
| Double    | `double`  | `double`      | 64-bit IEEE 754 double, including NaN and infinity            |
| String    | `string`  | `string`      | UTF-8 string                                                  |
| Data      | `data`    | `bytes`       | Binary data                                                   |
| Path      | `path`    | `PbPath`      | The components of the path, see below                         |
| List      | `list`    | `PbList`      | The elements of the list as `PbValue`, see below              |
| Map       | `map`     | `PbMap`       | The entries of the map with `PbValue` elements, see below     |

Senders set exactly one field of the `oneof`.
Since a field of a `oneof` is always encoded once it is set, values like the integer `0`, an empty string, or an empty list are still transmitted.
The `null` value is encoded explicitly with the `null` field, which is set to `NULL_VALUE`:

```proto
enum PbNull {
    NULL_VALUE = 0;
}
```

Samples and values without any of the fields set are rejected.
Fields that are not defined in this document are [ignored](#decoding-rules), so a value of a type added in a future version
is rejected too, unless one of the fields above is also set.

#### Path

A path is encoded as `PbPath`, which contains a single repeated string with the path components,
since a protobuf `oneof` can't directly contain repeated fields:

```proto
message PbPath {
    repeated string components = 1;
}
```

#### List

Lists are encoded as `PbList`, with the elements in order:

```proto
message PbList {
    repeated PbValue values = 1;
}
```

Each element is a `PbValue`, so lists may contain arbitrary values, including `null`, and nested lists and maps.

#### Map

Maps are encoded as `PbMap`, using a protobuf map with string keys:

```proto
message PbMap {
    map<string, PbValue> values = 1;
}
```

Each element is a `PbValue`, so maps may contain arbitrary values, including `null`, and nested lists and maps.
The entries can appear in any order.
If a key appears multiple times, then the last entry is used.

### Timestamp

A timestamp is a `double` value of the seconds since January 1st, 1970 (UTC).
Non-finite timestamps (NaN and infinity) are not allowed.
Timestamps outside of the supported range of the receiver are clamped, see [timestamp range](../../Model.md#timestamp-range).
The timestamps of a component must survive an encoding round trip, see [timestamp precision](../../Model.md#timestamp-precision).

## Request messages

Request messages are sent to SOIL components to request data.
The following fields of a [generic message](#message-structure) are used:

| Field        | Description                                                                             |
|:-------------|:----------------------------------------------------------------------------------------|
| `type`       | Set to `REQUEST`, see [message types](#message-types)                                   |
| `id`         | The unique id to identify the request, used in response messages                        |
| `count`      | The maximum number of requested samples per node. Missing: All samples                  |
| `depth`      | The number of levels below the `path` for which to return data. Missing: Infinite depth |
| `start_time` | The start time of the requested interval (exclusive). Missing: Beginning of time        |
| `end_time`   | The end of the requested time interval (inclusive). Missing: End of time                |
| `path`       | The requested top-level path for which data is requested                                |

Note that the fields `id`, `count`, `depth`, `start_time` and `end_time` can be `null`,
in which case the respective field is not set.

## Data deletion messages

These messages are used to request the deletion of data from supported nodes.
The following fields of a [generic message](#message-structure) are used:

| Field        | Description                                                                            |
|:-------------|:---------------------------------------------------------------------------------------|
| `type`       | Set to `DELETE`, see [message types](#message-types)                                   |
| `count`      | The maximum number of samples to delete per node. Missing: All samples                 |
| `depth`      | The number of levels below `path` to include in the deletion. Missing: Infinite depth  |
| `start_time` | The start time of the interval to delete (exclusive). Missing: Beginning of time       |
| `end_time`   | The end of the time interval to delete (inclusive). Missing: End of time               |
| `path`       | The top-level path for which data is deleted                                           |

Note that `count`, `depth`, `start_time` and `end_time` can be `null`, in which case the respective field is not set.

## Subscription inclusion messages

These messages are used to subscribe to future updates.
The following fields of a [generic message](#message-structure) are used:

| Field   | Description                                                                               |
|:--------|:------------------------------------------------------------------------------------------|
| `type`  | Set to `SUBSCRIPTION_INCLUDE`, see [message types](#message-types)                        |
| `depth` | The number of levels below `path` to include in the subscription. Missing: Infinite depth |
| `path`  | The top-level path to subscribe to                                                        |

Note that `depth` can be `null`, in which case the field is not set.

## Subscription exclusion messages

These messages are used to unsubscribe from future updates.
The following fields of a [generic message](#message-structure) are used:

| Field   | Description                                                                                 |
|:--------|:--------------------------------------------------------------------------------------------|
| `type`  | Set to `SUBSCRIPTION_EXCLUDE`, see [message types](#message-types)                          |
| `depth` | The number of levels below `path` to exclude from the subscription. Missing: Infinite depth |
| `path`  | The top-level path to unsubscribe from                                                      |

Note that `depth` can be `null`, in which case the field is not set.

## Subscription deletion messages

These messages are used to delete subscription rules.
The following fields of a [generic message](#message-structure) are used:

| Field   | Description                                                                                  |
|:--------|:---------------------------------------------------------------------------------------------|
| `type`  | Set to `SUBSCRIPTION_CLEAR`, see [message types](#message-types)                             |
| `depth` | The number of levels below `path` for which to also clear the rules. Missing: Infinite depth |
| `path`  | The top-level path for which to remove the subscription rules                                |

Note that `depth` can be `null`, in which case the field is not set.

## Decoding rules

In addition to the rules of the [protobuf encoding](https://protobuf.dev/programming-guides/encoding/), the following rules apply to all messages:

- **Unknown types:** Messages with an unknown [message type](#message-types), and samples or values without a known [value](#value) field, are rejected.
- **Unknown fields:** Fields not defined in [soil.proto](soil.proto) are ignored, as is the `data` field in messages other than data messages.
  This applies to all data defined in this document, including [value encodings](#value-encoding).
  As in protobuf, a known field with an unexpected [wire type](https://protobuf.dev/programming-guides/encoding/#structure) is also treated as an unknown field.
- **Repeated occurrences:** Fields that appear multiple times are handled according to the standard protobuf behaviour:
  - For scalar fields (numbers, enums, strings and bytes), the last occurrence is used.
  - For message fields (e.g. `data`, `list` or `map`), all occurrences are [merged](https://protobuf.dev/programming-guides/encoding/#last-one-wins):
    Their scalar fields are overwritten by later occurrences, their message fields are merged, and their `repeated` fields are concatenated.
  - Of several fields of the same `oneof`, the one that appears last is used.
    A message field is only merged with earlier occurrences that no other field of the `oneof` follows.
  - For duplicate keys of maps and child names of trees, the last entry is used. The entries are not merged.
- **Equivalent strings:** Strings that are equivalent according to Unicode canonical equivalence are treated as equal, as described in [strings and names](../../Model.md#strings-and-names). Equivalent child names and map keys are handled as duplicates.
- **Strings:** Senders must write valid UTF-8. Receivers may reject messages with invalid UTF-8, as is the default for `proto3` in many protobuf libraries.
- **Nesting:** Receivers may limit the nesting depth of trees, lists and maps, to prevent excessive resource usage. Messages exceeding the limit are rejected.
- **Integers:** Integer values, ids, counts and depths that are too large for the receiver may be clamped to the supported range.
  Senders may likewise clamp values that don't fit into the protobuf type of their field, and encode negative counts and depths as `0`.

## Examples

All bytes are written as hexadecimal numbers.

A data message with a non-timestamped integer value (`42`) at the root path:

| `data` | `PbTree` | `samples` | `PbSample` | `integer` |
|:-------|:---------|:----------|:-----------|:----------|
| `42`   | `04`     | `42`      | `02`       | `10 54`   |

A data message with the double `1.5` for the path `["a"]`, with the timestamp `1700000000.125`:

```
12 01 61                            // path: "a"
42 14                               // data: PbTree (20 bytes)
   42 12                            //   samples: PbSample (18 bytes)
      09 00 00 08 40 FC 54 D9 41    //     time: 1700000000.125
      19 00 00 00 00 00 00 F8 3F    //     double: 1.5
```

A data message with two children, `a = 1` and `b = null`, at the root path:

```
42 16                               // data: PbTree (22 bytes)
   4A 09                            //   children: map entry (9 bytes)
      0A 01 61                      //     key: "a"
      12 04 42 02 10 02             //     value: PbTree with sample, integer: 1
   4A 09                            //   children: map entry (9 bytes)
      0A 01 62                      //     key: "b"
      12 04 42 02 48 00             //     value: PbTree with sample, null: NULL_VALUE
```

A request message with the id `7` for the path `["sensor"]` with depth `2`:

```
08 01                               // type: REQUEST
12 06 73 65 6E 73 6F 72             // path: "sensor"
30 02                               // depth: 2
38 07                               // id: 7
```

A subscription to all data (empty path, infinite depth):

```
08 03                               // type: SUBSCRIPTION_INCLUDE
```

## Value encoding

Single values can also be encoded independently of messages, e.g. to store them in files or databases.
The same representation as for values within messages is used.
Two variants exist:

### Tagged values

A tagged value is encoded as a serialized `PbValue` message.
This is the same representation as a single element of a [list](#list).

| Value                   | Encoding                             |
|:------------------------|:-------------------------------------|
| `Null`                  | `48 00`                              |
| `Int(5)`                | `10 0A`                              |
| `Double(1.5)`           | `19 00 00 00 00 00 00 F8 3F`         |
| `String("x")`           | `22 01 78`                           |
| `Data(0x01 0x02 0x03)`  | `2A 03 01 02 03`                     |
| `Path("a", "b")`        | `32 06 0A 01 61 0A 01 62`            |
| `List(Int(1), "x")`     | `3A 09 0A 02 10 02 0A 03 22 01 78`   |
| `Map("a" -> Int(1))`    | `42 09 0A 07 0A 01 61 12 02 10 02`   |

A tagged value is decoded like a `PbValue` within a message, following the [decoding rules](#decoding-rules):
Unknown fields are ignored, and if several fields of the `oneof` appear, then the last one is used.
Data that is not a valid protobuf message, or contains no field of the `oneof`, is rejected.

### Value content

If the type of a value is known from another source (e.g. a database column), then only the content of the value can be encoded, without its type.
The content is the payload of the corresponding `oneof` field, without the field tag and without a length prefix:

| SOIL Type | Content                                               | Example                                        |
|:----------|:------------------------------------------------------|:-----------------------------------------------|
| Null      | No data                                               | *No data*                                      |
| Integer   | ZigZag varint (`sint64`)                              | `Int(5)`: `0A`                                 |
| Double    | 64-bit IEEE 754 double, little endian (`double`)      | `Double(1.5)`: `00 00 00 00 00 00 F8 3F`       |
| String    | The UTF-8 bytes                                       | `String("x")`: `78`                            |
| Data      | The bytes                                             | `Data(0x01 0x02 0x03)`: `01 02 03`             |
| Path      | A serialized `PbPath`                                 | `Path("a", "b")`: `0A 01 61 0A 01 62`          |
| List      | A serialized `PbList`                                 | `List(Int(1), "x")`: `0A 02 10 02 0A 03 22 01 78` |
| Map       | A serialized `PbMap`                                  | `Map("a" -> Int(1))`: `0A 07 0A 01 61 12 02 10 02` |

The type must be provided when decoding, so the content is always decoded as the given type.
The content extends to the end of the data.
The contents of paths, lists and maps are protobuf messages, so the [decoding rules](#decoding-rules) apply to them, e.g. unknown fields are ignored.
The contents of the other types can't be followed by any other data.
