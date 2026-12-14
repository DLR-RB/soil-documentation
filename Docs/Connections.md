# Connections

A connection transmits SOIL messages between two components.
SOIL doesn't define a transport layer, but makes some [assumptions](Messages.md#transport-layer-requirements) about it.
This document describes how the implementations build connections from layers, and how connections are used.

## Layers

Connections are built from layers, each of which converts the data of the layer below:

```
Transport (bytes) → Framing (frames) → Encoding (messages) → Components
```

| Layer     | Provides                                     | Description                                                                                          |
|:----------|:---------------------------------------------|:-----------------------------------------------------------------------------------------------------|
| Transport | A stream of bytes, or separate binary blocks | The underlying communication, e.g. a TCP socket, a serial link, or a WebSocket                       |
| Framing   | Frames (blocks of binary data)               | Splits a stream of bytes into frames, see [framing](Framing.md)                                      |
| Encoding  | Messages                                     | Converts each frame to a message, and each message to a frame, see [encodings](Encodings/Readme.md)  |

A connection is therefore either a stream connection (bytes), a frame connection (frames) or a message connection (messages).
Transports that already preserve message boundaries (e.g. WebSockets or UDP) provide frames directly, and don't need a framing.
Components are always connected to a message connection, e.g. as a [hosted or remote component](Components.md#hosted-and-remote-components).

Additional layers can be inserted, as long as they provide the same kind of data as the layer they wrap.
For example, the [security](Security.md) implementations encrypt the frames of a frame connection, and authenticate a message connection:

```
Transport → [Framing] → Encryption → Encoding → Authentication → Components
```

Each layer only depends on the type of data it receives, so the framings, encodings and transports can be combined freely.
Both sides of a connection must use the same layers with the same configuration (e.g. the same encoding), since SOIL doesn't negotiate them.

## Lifecycle

A connection is **opened** by the transport layer, e.g. when a client connects to a server.
SOIL defines no messages to open a connection, or to announce the capabilities of a component (see [capabilities](Messages.md#capabilities)).
As soon as the connection is open, both sides can send any message.
The layers of a connection may be set up after the transport was opened.
Implementations should then buffer the data received in the meantime, so that no messages are lost.

A connection is **closed** by either side, or by the transport layer, e.g. after a network error.
When exactly a connection is considered closed depends on the transport layer.
SOIL defines no messages to close a connection.

When a connection is closed, all state associated with it ends:

- The [subscription](Subscriptions.md#lifetime-of-subscriptions) of the remote component is removed.
- Outstanding [requests](Messages.md#handling-responses) receive no further messages, and complete with the data received so far (at the latest after their timeout).
- [Request ids](Messages.md#handling-responses) may be reused on a new connection.

A component that connects again starts with a new connection, and needs to send its subscription rules again.
SOIL doesn't identify components across connections, so the new connection is not associated with the previous one, unless the transport layer or an [authentication](Security.md#authentication) does so.

## Splitting responses

The responder is free to split a [response](Messages.md#responses) into an arbitrary number of messages, and the requester collects them into a single tree.
Responses can therefore also be split into messages that contain a single sample each, e.g. for encodings that can't represent trees, or for devices with limited memory.
Each message then contains the path of the node, and one of its samples.
Nodes without samples and without children (e.g. in responses with `count = 0`) are sent as messages without samples, so that the structure of the tree is preserved.

The splitting can also be done by a separate layer between a component and a connection:
The layer collects all messages of a response, splits them into messages with a single sample, and sets the new total `count` in every message.
Only responses can be split this way, since other data messages are processed independently of each other.

Splitting is one way to support [limited implementations](Messages.md#limited-implementations).
