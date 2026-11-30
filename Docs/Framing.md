# Framing

[Encodings](Encodings/Readme.md) convert each SOIL message into a separate block of binary data.
Many transport layers (e.g. WebSockets or UDP) already preserve these message boundaries, and can transmit the encoded messages directly.
Other transport layers (e.g. TCP sockets or serial links) only provide a continuous stream of bytes.
A framing is then needed to package each encoded message into a frame, so that the receiver can detect the messages in the stream.

The framing is independent of the message encoding, and can be combined with any encoding.

## Sync byte framing

The standard framing of SOIL places a sequence of sync bytes and the length of the message in front of each encoded message.

#### Structure

`SYNC | LENGTH | PAYLOAD`

#### Fields

| Field     | Length              | Content                                                              |
|:----------|:--------------------|:---------------------------------------------------------------------|
| `SYNC`    | 1 or more bytes     | A fixed sequence of bytes marking the start of a frame. Default: `AA 55` |
| `LENGTH`  | 2 bytes             | The number of bytes in `PAYLOAD`, as an unsigned 16-bit integer (big endian) |
| `PAYLOAD` | `LENGTH` bytes      | The encoded message                                                  |

The sync bytes can be configured, but must be identical for the sender and the receiver.

The maximum payload length is 65535 bytes, the largest value of `LENGTH`.
Components may agree on a smaller maximum length, e.g. to limit the memory needed for buffers.
Larger messages can't be framed, and must be rejected by the sender, or split into multiple messages (see [arbitrary message size](Messages.md#arbitrary-message-size)).

The framing contains no checksum.
It is assumed that the transport layer ensures the [integrity](Messages.md#data-integrity--completeness) of the data.

### Decoding

The receiver buffers the incoming bytes, and extracts frames with the following steps:

1. Search the buffer for the `SYNC` sequence. If it isn't found, then the buffered bytes are discarded, except for the last bytes that match the start of the `SYNC` sequence (e.g. a trailing `AA` for the default sync bytes). These bytes may be the start of a frame that continues in the next received data.
2. Discard all bytes before the `SYNC` sequence.
3. Wait until the `SYNC` sequence and `LENGTH` are available, and read `LENGTH`.
4. If `LENGTH` exceeds the maximum payload length, then the `SYNC` sequence is not the start of a valid frame. Discard its first byte, and continue with step 1.
5. Wait until the complete `PAYLOAD` is available.
6. Remove the frame from the buffer, and pass the `PAYLOAD` to the message decoding. Continue with step 1.

The `PAYLOAD` may contain the `SYNC` sequence.
This is not an issue while the receiver is synchronized, since it only searches for the sync bytes after the end of the previous frame.
If the receiver loses synchronization (e.g. after it started receiving in the middle of a frame), then it may detect a frame at a wrong position.
The message decoding will then most likely fail, and the receiver resynchronizes with the following frames.

It is recommended to use a receive buffer that can hold at least two frames of the maximum length.
The receiver must not overwrite buffered bytes of an incomplete frame when new data arrives.
If more data is received than fits into the buffer, then it is processed in parts:
After all complete frames are extracted, the buffer contains less than one frame, so that there is always space for the next part.

### Example

The binary encoded data message `00 00 01 01 54` (the [integer `42` at the root path](Encodings/Binary.md#examples)) is framed with the default sync bytes as:

| `SYNC`  | `LENGTH` | `PAYLOAD`        |
|:--------|:---------|:-----------------|
| `AA 55` | `00 05`  | `00 00 01 01 54` |
