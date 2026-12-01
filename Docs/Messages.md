# Messages

SOIL defines abstract messages to exchange data between components.
These messages may be encoded in different forms, and exchanged via different communication protocols.
Some components may send JSON messages over WebSockets, while others may communicate via custom protocols over proprietary RF links.

To support these scenarios, the messages are designed to be:
- universal (no new messages for new use cases)
- independent (only implement required functionality)
- primitive (few fields, low complexity)

The message structures in this document are only described conceptually.
The exact arrangement, identification and representation of the messages is defined by the [encodings](Encodings/Readme.md).

### Notation

In this document, the following data types are used:
- `Optional<T>`: A type that either contains a value of type `T`, or no value (e.g. `null`, `nil`, `None`)
- `Array<T>`: An ordered list of elements of type `T`. May contain an arbitrary number of elements, including zero.
- `Map<K,V>`: A mapping of keys of type `K` to values of type `V`. Each key only exists once. May contain an arbitrary number of key-value pairs, and may be empty.
- `Date`: A representation of a point in time. Includes date and time information.
- `UInt`: An unsigned integer number. May be zero, but not negative. The allowed value range depends on the implementation.
- `Int`: A signed integer number. May be negative. The allowed value range depends on the implementation.

## Message types

There are currently these different message types defined:

| Type                                                    | Usage                               |
|:--------------------------------------------------------|:------------------------------------|
| [Data message](#data-message)                           | Transmit samples for paths          |
| [Request message](#data-request-message)                | Request samples, including history  |
| [Deletion message](#data-deletion-message)              | Delete samples, including history   |
| [Subscription inclusion](#subscription-rules)           | Include a path in a subscription    |
| [Subscription exclusion](#subscription-rules)           | Exclude a path from a subscription  |
| [Subscription deletion](#deleting-subscription-rules)   | Delete rules of a subscription      |

## Message fields

All message types are built from the same set of fields.
The purpose of a field depends on the message type, e.g. `time` is the start of the requested interval in a request message.

| Field   | Type                      | Used by                                      |
|:--------|:--------------------------|:---------------------------------------------|
| `path`  | `Array<String>`           | All messages                                 |
| `data`  | `Optional<SampleTree>`    | Data messages                                |
| `time`  | `Optional<Date>`          | Data, request and deletion messages          |
| `end`   | `Optional<Date>`          | Request and deletion messages                |
| `count` | `Optional<UInt>`          | Data and request messages                    |
| `depth` | `Optional<UInt>`          | Request, deletion and subscription messages  |
| `id`    | `Optional<Int>`           | Data, request and deletion messages          |

Fields that are not used by a message type should not be sent, and are ignored by the receiver.
The details of each field are described with the message types below.

Some general rules apply to all messages:
- **Negative numbers:** `count` and `depth` can't be negative, while `id` may be negative. If an encoding allows negative numbers for these fields, then they are treated as `0`.
- **Value ranges:** The allowed value range for `id`, `count` and `depth` can differ depending on the platform, implementation and [encoding](Encodings/Readme.md).
  Applications are encouraged to use small, positive values for requests, and to check the compatibility of connected nodes.
- **Duplicate entries:** If an encoded message contains the same key multiple times (e.g. a child name of a tree, or a key of a map value), then the last occurrence is used.
- **Duplicate samples:** If a message contains several samples with the same timestamp for a node, then the last one in the message wins (see [unique timestamps](Model.md#unique-timestamps)).

## Data message

Data messages are used to transmit samples, and as responses to requests.
A data message has the following fields:

| Field     | Type                       | Description                                                                                |
|:----------|:---------------------------|:-------------------------------------------------------------------------------------------|
| `path`    | `Array<String>`            | The path of the root node of the transmitted `data`. Defaults to an empty array            |
| `data`    | `Optional<SampleTree>`     | The data being transmitted. Defaults to an empty tree                                      |
| `time`    | `Optional<Date>`           | The timestamp of the message itself, see below                                             |
| `count`   | `Optional<UInt>`           | The total number of messages of the response or [group](#arbitrary-message-size) identified by `id` |
| `id`      | `Optional<Int>`            | The id of the request to which this message responds, the id of a [group](#arbitrary-message-size) of messages, or a request for an [acknowledgement](#acknowledgements) |

The `data` field consists of a sample tree, as defined in the [Data Model](Model.md).

The `time` field is the timestamp of the message, e.g. to indicate when a response or acknowledgement was created.
It is not associated with any sample in `data`, and has currently no defined effect.
Receivers may ignore it.

## Data request message

The second message type is used to request data from another component.
These requests can concern a single value, but can also target a larger section of the path tree, and are also used to query historic data.

 > Note: Not all components may support request messages. If requests are not supported, then the messages will simply be ignored.

A request message has the following fields:

| Field     | Type             | Description                                                                                                       |
|:----------|:-----------------|:------------------------------------------------------------------------------------------------------------------|
| `path`    | `Array<String>`  | The path to be requested.                                                                                         |
| `time`    | `Optional<Date>` | The start date of the interval (exclusive). Beginning of time is assumed if omitted.                              |
| `end`     | `Optional<Date>` | The end date of the interval (inclusive). End of time is assumed if omitted                                       |
| `count`   | `Optional<UInt>` | The maximum number of samples to include for each node in the tree. All matching samples are returned if omitted. |
| `depth`   | `Optional<UInt>` | The number of levels below the path to include. All values of the sub-tree are requested if omitted.              |
| `id`      | `Optional<Int>`  | The request id to identify the response(s)                                                                        |

### Depth

If `depth == 0`, then the component should only return the value for the exact `path` provided.
If `depth` is omitted, then the full sub-tree below (and including) `path` is requested.
If `depth` is set to a positive value, then the specified number of levels below `path` are also requested.
If the path `a, b` is requested with a depth of `1`, then `a, b, c` should also be returned, but not `a, b, c, d`.

### Range intervals and limiting

The `time` and `end` fields select the samples of each node, while `count` limits the number of returned samples per node.
The start (`time`) is always exclusive, while the `end` is always inclusive.
This has been chosen so that clients can [continue their queries](#continuing-a-query) from the last received sample.

The order in which the samples are selected depends on the provided fields:

| `time`         | `end`          | Selected samples (timestamp `t`) | Order                     |
|:---------------|:---------------|:---------------------------------|:--------------------------|
| omitted        | omitted        | All samples                      | Ascending (oldest first)  |
| set            | omitted        | `time < t`                       | Ascending (oldest first)  |
| omitted        | set            | `t <= end`                       | Descending (newest first) |
| `time < end`   | `time < end`   | `time < t <= end`                | Ascending (oldest first)  |
| `time > end`   | `time > end`   | `end <= t < time`                | Descending (newest first) |
| `time == end`  | `time == end`  | No samples                       | -                         |

If `count` is set, then the first `count` samples are returned in the order given above.
For example, the newest sample at or before a date `T` is requested with `end = T`, `count = 1`, and no `time`.
Samples without a timestamp are treated as having the timestamp "end of time" (see [Data Model](Model.md#sample)).

### Continuing a query

A requester can retrieve a large number of samples in several steps, by limiting each request with `count`.
The next request starts at the last sample received for a node:

| Order of the query | `time` of the next request                | `end` of the next request                                                                   |
|:-------------------|:------------------------------------------|:--------------------------------------------------------------------------------------------|
| Ascending          | The timestamp of the newest received sample | Unchanged                                                                                  |
| Descending         | The timestamp of the oldest received sample | The `end` of the previous request. If the first request had no `time`, a date before all samples |

For a query that only provided `end`, the first request therefore selects the samples with `t <= end`, and the following requests use the received timestamp as `time`, and an early date as `end`, to continue in descending order.

Unless the data is changed between the requests, no samples are skipped or repeated, since a node holds only [one sample per timestamp](Model.md#unique-timestamps), and the responding component recognizes its own timestamps [after the round trip](Model.md#timestamp-precision).
Requesters should send the timestamp exactly as received.
A requester that represents timestamps less precisely than the responding component may receive a sample again, or miss samples next to it.

Since `count` applies to each node individually, each node is continued separately, e.g. with a `depth` of `0`.
A sample without a timestamp is the last one in ascending order, so an ascending query is complete once it is received.

### Responses

Components respond to requests with [data messages](#data-message).
They are free to split the response into an arbitrary number of messages, e.g. one message for each node of the requested tree, or a fixed number of samples per message.
It is recommended to sort the samples within the messages in the order given [above](#range-intervals-and-limiting).

If `id` is present in the request, then components are expected to include the same `id` in all responses related to this request.
Additionally, the `count` field should be set in each response to the total number of messages in the response, to allow the requesting component to track that all responses have been received.
If `count` is supplied, then the requesting component will consider the request completed once `count` messages have been received.
If no `count` is supplied, then the requesting component has to decide when the request is completed, e.g. after some timeout.
It is valid (but not advised) for `count` to increase with subsequent messages in the same request, e.g. if a component can't fully determine the number of messages in a request before starting the response.

If the `id` field is present, then components should respond with at least one message.
If no data is available for the request, then a single message with the requested path, no data, and a `count` of `1` is sent.
The response may include a `time` to indicate when the response was created.

## Data deletion message

The deletion of data is requested in almost the same way as a data request.
The same rules for the [depth](#depth) and the [interval](#range-intervals-and-limiting) apply, except that there is no limit.

| Field     | Type             | Description                                                                                          |
|:----------|:-----------------|:-----------------------------------------------------------------------------------------------------|
| `path`    | `Array<String>`  | The path to be deleted                                                                               |
| `time`    | `Optional<Date>` | The start date of the interval (exclusive). Beginning of time is assumed if omitted.                 |
| `end`     | `Optional<Date>` | The end date of the interval (inclusive). End of time is assumed if omitted                          |
| `depth`   | `Optional<UInt>` | The number of levels below the path to delete. All values of the sub-tree are deleted if omitted.    |
| `id`      | `Optional<Int>`  | A request for an [acknowledgement](#acknowledgements) once the deletion is completed                 |

## Acknowledgements

Components may support acknowledgements, but are not required to.
An acknowledgement is a [data message](#data-message) with the `path` and `id` of the acknowledged message, and without data.
It may contain a `time` to indicate when the message was processed.
An acknowledgement is sent once the message has been processed, e.g. after received data has been stored, or after a deletion has been completed.

Acknowledgements may be requested for:
- [Data messages](#data-message) containing at least one sample, with an `id` that is not a response to a request of the receiving component
- [Deletion messages](#data-deletion-message) with an `id`

A data message without any samples is never acknowledged, even if it has an `id`.
This also applies to trees that only consist of empty nodes.
Since acknowledgements contain no samples, they are never acknowledged themselves, which prevents two components from endlessly answering each other.

Components that don't support acknowledgements ignore the `id` of these messages.
Note that [access control](Access%20control.md) may require components to acknowledge messages that were not actually processed.

## Subscriptions

Subscriptions are an optional SOIL feature to request continuous updates from components when new values at specified paths are available.
Establishing and managing subscriptions is done with a separate set of messages, while the actual data updates use the [data messages](#data-message) defined above.

> Subscriptions are an optional feature not supported by all components. Subscription messages are ignored if not supported.

Subscriptions define areas of the data tree that the component is interested in.
This is done by including or excluding sub-trees with an optional depth, to construct the desired subscription pattern.
There are three operations:
- Include a sub-tree in the subscription
- Exclude a sub-tree from the subscription
- Delete rules of the subscription

Including and excluding paths will create the subscription, if it doesn't exist yet.

Subscriptions are configured per component:
Each component has a single subscription with each other component, which consists of all the inclusion and exclusion rules it sent.
Subscriptions have no identifier, the subscribing component is identified by the transport layer.

Components currently don't respond to subscription messages.

For a more detailed description of the features, see [subscriptions](Subscriptions.md).

### Subscription rules

Both messages for inclusion and exclusion have the following fields:

| Field          | Type             | Description                                                                                                 |
|:---------------|:-----------------|:------------------------------------------------------------------------------------------------------------|
| `path`         | `Array<String>`  | The path to include or exclude                                                                              |
| `depth`        | `Optional<UInt>` | The number of levels below the path to target. The full tree below the path is included/excluded if omitted |

### Deleting subscription rules

A subscription deletion request can be used to remove all inclusion and exclusion rules of a subscription in a subtree.

| Field          | Type             | Description                                     |
|:---------------|:-----------------|:------------------------------------------------|
| `path`         | `Array<String>`  | The path for which to delete subscription rules |
| `depth`        | `Optional<UInt>` | The number of levels below the path to target. If omitted, all rules at and below the path are deleted |

The `depth` selects the paths of the rules to delete: All rules are removed whose path is the given `path`, or at most `depth` levels below it.
The `depth` of the individual rules has no effect on their deletion.

To completely remove a subscription, issue a request with an empty path (the root path) and no depth.

## Additional Notes

### Message implementations

Systems using SOIL are free to implement these messages however they see fit.
Key-value based formats like [JSON](Encodings/JSON.md) and [Protobuf](Encodings/protobuf/Protobuf.md) are available, as are location-based formats (like a [binary format](Encodings/Binary.md)).
It is also left to the implementations to distinguish the message types from one another.
There are various ways to achieve this, and SOIL provides no restrictions here.

### Transport layer requirements

The protocols and implementations to exchange messages can be freely chosen, but SOIL makes some assumptions that are relevant for developers implementing communication layers for SOIL messages.

#### Arbitrary message size

Due to its generic nature, a single SOIL message may grow arbitrarily large.
The transport layer should allow the transmission of messages up to a reasonable upper limit that depends on the concrete mission requirements.
Alternatively, it may split the binary data of messages, and recombine it on the receiver side.
Components may also split large data messages into smaller data messages, grouped using an `id` and a `count`.
This feature may not be supported by all components.

#### Message boundaries

The encodings produce one binary message at a time.
If the transport layer only provides a continuous stream of bytes (e.g. a TCP socket or a serial link), then a [framing](Framing.md) is needed to detect the boundaries of the messages.

#### Data integrity & completeness

It is assumed that the transport layer provides adequate guarantees that the messages are delivered without modifications, e.g. that no data is modified, deleted, or added.
This is usually done through integrity checks, error correction, and retransmission.

#### Lossless delivery

It is assumed that messages between components are delivered without loss, i.e. all messages sent are also delivered.

#### Message order

There are no assumptions about the message order. Messages may be delivered in any order to the components receiving them.

Responses are matched to their request using the `id`, and can be tracked with the `count`, so their order doesn't matter.
The effect of other messages can however depend on the order in which they are processed:

- **Subscription rules:** A rule [replaces an earlier rule](Subscriptions.md#composing-subscriptions) for the same path and depth, and a rule deletion only removes the rules that exist when it is processed.
- **Data and deletion messages:** A deletion removes the samples of a data message only if it is processed after it.
- **Samples with the same timestamp:** The sample processed last [replaces the others](Model.md#unique-timestamps).
- **Requests:** A response reflects the data at the time the request is processed, which may not include the changes of messages sent before it.

SOIL messages contain no sequence numbers, so a receiving component can't detect that messages were reordered.
A sender that depends on the order has these options:

- Use a transport layer that preserves the order of messages, with a receiving component that processes them in the order received. Note that processing messages concurrently can reorder them, even if the transport layer preserves their order.
- Wait until a message has been processed before sending the next one, using [acknowledgements](#acknowledgements). This is only possible for data and deletion messages, if the receiving component supports them. Subscription messages are not acknowledged.
