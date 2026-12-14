# SOIL Encodings

SOIL defines encodings to convert SOIL messages to binary data, and vice versa.
Different encodings exist, depending on the use case, and they can be mixed and matched with different [framings](../Framing.md) and transport layers.

## Message encodings

The following message encodings are currently defined for SOIL:

- [JSON](JSON.md): Standard JSON encoding, useful for debugging, fast integration, and simple devices
- [Compact JSON](Compact%20JSON.md): Like JSON, but with short field names and integer enums, for smaller messages.
- [Binary](Binary.md): A compact binary format specifically designed for SOIL.
- [Protobuf](protobuf/Protobuf.md): Binary format using Google Protocol Buffers, with good cross-platform support.

A message encoding provides two operations:
- **Encode:** Convert a [message](../Messages.md) to binary data
- **Decode:** Convert binary data to a message, or reject the data if it is not a valid message

It's also possible to define custom encodings to match existing systems.
Implementations usually provide a common interface for message encodings, so that custom encodings can be used in place of the standard ones.

### Implementations

The following table shows which [implementations](../../Readme.md#implementations) support which message encodings:

| Encoding                              | [Swift](https://github.com/DLR-RB/soil-core-swift) | [JavaScript](https://github.com/christophhagen/soil-core-js) | [Java](https://github.com/DLR-RB/soil-core-java) | [Python](https://github.com/DLR-RB/soil-core-python) |
|:--------------------------------------|:-----:|:----------:|:----:|:------:|
| [JSON](JSON.md)                       | ✓     | ✓          |  ✓   |   ✓    |
| [Compact JSON](Compact%20JSON.md)     | ✓     | ✓          |  ✓   |   ✓    |
| [Binary](Binary.md)                   | ✓     | ✓          |  ✓   |   ✓    |
| [Protobuf](protobuf/Protobuf.md)      | ✓     | -          |  ✓   |   ✓¹   |

¹ The Protobuf encoding is provided in a separate repository, not in the core libraries. The Swift and Java implementation is part of the core library, since it implements the wire format without dependencies.

The Swift and JavaScript implementations also provide the [value encodings](#value-encodings) for their supported message encodings.

## Value encodings

Single [values](../Model.md#value) can also be encoded independently of messages, e.g. to store them in files or databases.
A value encoding uses the same representation as the values within messages of the corresponding message encoding.
There are two variants:

- **Tagged value:** The encoded data contains the [type](../Model.md#value) of the value, followed by its content.
  The data is self-describing, so a tagged value can be decoded without additional information.
- **Value content:** The encoded data contains only the content of the value, without its type.
  This is useful if the type is known from another source, e.g. a database column.
  The type must then be provided when decoding, and the content is always decoded as the given type.

Value encodings are currently defined for [JSON](JSON.md#value-encoding), [Compact JSON](Compact%20JSON.md#value-encoding), [Binary](Binary.md#value-encoding), and [Protobuf](protobuf/Protobuf.md#value-encoding).
As with messages, decoders reject data that isn't a valid value of the expected type, including additional data after the encoded value.
An exception are unknown fields of the protobuf encoding, which are [ignored](protobuf/Protobuf.md#decoding-rules) like in protobuf messages.
