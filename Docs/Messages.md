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
| `count` | `Optional<UInt>`          | Data, request and deletion messages          |
| `depth` | `Optional<UInt>`          | Request, deletion and subscription messages  |
| `id`    | `Optional<Int>`           | Data and request messages                    |

Fields that are not used by a message type should not be sent, and are ignored by the receiver.
The details of each field are described with the message types below.

Some general rules apply to all messages:
- **Negative numbers:** `count` and `depth` can't be negative, while `id` may be negative. If an encoding allows negative numbers for these fields, then they are treated as `0`.
- **Value ranges:** The allowed value range for `id`, `count` and `depth` can differ depending on the platform, implementation and [encoding](Encodings/Readme.md).
  Applications are encouraged to use small, positive values for requests, and to check the compatibility of connected components (see [capabilities](#capabilities)).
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
| `count`   | `Optional<UInt>`           | The total number of messages of the [response](#responses) to the request identified by `id` |
| `id`      | `Optional<Int>`            | The id of the request to which this message is a [response](#responses)                    |

The `data` field consists of a sample tree, as defined in the [Data Model](Model.md).

The `time` field is the timestamp of the message, e.g. to indicate when a response was created.
It is not associated with any sample in `data`, and has currently no defined effect.
Receivers may ignore it.

Data messages that are not responses (e.g. written data or subscription updates) don't contain an `id` or a `count`.
SOIL doesn't define a confirmation for received data messages, see [no acknowledgements](#no-acknowledgements).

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
| `count`   | `Optional<UInt>` | The maximum number of samples to include for each node in the tree. All matching samples are returned if omitted. With `0`, only the nodes are returned, see [below](#range-intervals-and-limiting). |
| `depth`   | `Optional<UInt>` | The number of levels below the path to include. All values of the sub-tree are requested if omitted.              |
| `id`      | `Optional<Int>`  | The request id to identify the response(s), see [responses](#responses)                                           |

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
| omitted        | omitted        | All samples                      | Descending (newest first) |
| set            | omitted        | `time < t`                       | Ascending (oldest first)  |
| omitted        | set            | `t <= end`                       | Descending (newest first) |
| `time < end`   | `time < end`   | `time < t <= end`                | Ascending (oldest first)  |
| `time > end`   | `time > end`   | `end <= t < time`                | Descending (newest first) |
| `time == end`  | `time == end`  | No samples                       | -                         |

If `count` is set, then the first `count` samples are returned in the order given above.
For example:
- The **current value** (the newest sample) of a node is requested with `count = 1`, and neither `time` nor `end`.
- The newest sample at or before a date `T` is requested with `end = T`, `count = 1`, and no `time`.

Samples without a timestamp are treated as having the timestamp "end of time" (see [Data Model](Model.md#sample)).

If `count` is `0`, then no samples are returned, but the response contains the [nodes](Model.md#sample-tree) of the requested tree that exist (up to `depth`), without samples.
This can be used to discover the structure of the data.
For other values of `count` (and if it is omitted), the response contains the matching samples, and nodes without matching samples may be included or omitted.

### Continuing a query

A requester can retrieve a large number of samples in several steps, by limiting each request with `count`.
The next request starts at the last sample received for a node:

| Order of the query | `time` of the next request                | `end` of the next request                                                                   |
|:-------------------|:------------------------------------------|:--------------------------------------------------------------------------------------------|
| Ascending          | The timestamp of the newest received sample | Unchanged                                                                                  |
| Descending         | The timestamp of the oldest received sample | The `end` of the previous request. If the first request had no `time`, a date before all samples (which date is used depends on the implementation, as timestamps have [no defined bounds](Model.md#sample)) |

For a query that provided no `time`, the first request therefore selects the samples with `t <= end` (or all samples), and the following requests use the received timestamp as `time`, and an early date as `end`, to continue in descending order.

Unless the data is changed between the requests, no samples are skipped or repeated, since a node holds only [one sample per timestamp](Model.md#unique-timestamps), and the responding component recognizes its own timestamps [after the round trip](Model.md#timestamp-precision).
Requesters should send the timestamp exactly as received.
A requester that represents timestamps less precisely than the responding component may receive a sample again, or miss samples next to it.

Since `count` applies to each node individually, each node is continued separately, e.g. with a `depth` of `0`.
A sample without a timestamp is the last one in ascending order, so an ascending query is complete once it is received.
In descending order it is the first one. To continue after it, the requester uses a date after all other samples as `time`.

### Responses

Requests are the only messages that have responses.
Components respond to requests with [data messages](#data-message).
They are free to split the response into an arbitrary number of messages, e.g. one message for each node of the requested tree, or a fixed number of samples per message.
It is recommended to sort the samples within the messages in the order given [above](#range-intervals-and-limiting).

- **Id:** If the request contains an `id`, then the component includes the same `id` in all messages of the response.
  Requests without an `id` produce responses without an `id`, which can't be assigned to a request by the receiver.
- **Count:** Responders are encouraged to set `count` in every message of the response to the total number of messages, so that the requester knows when the response is [complete](#handling-responses).
  A responder may be unable to determine the number of messages reliably before it starts responding, e.g. if it gathers the data while responding.
  It may then increase `count` in later messages, or omit it.
- **No data:** If no data is available for the request (including when access is restricted), then a single message with the requested path, no data, and a `count` of `1` is sent.
  This is also the case if the request has no `id`.
- **Time:** The response may include a `time` to indicate when it was created.

#### Handling responses

The requesting component handles the responses of a request as follows:

- **Collecting:** All messages of a response are collected into a single tree. The `path` of the messages may differ, e.g. if each message contains a different node of the requested tree.
- **Completion:** The response is complete once `count` messages have been received.
  Since the messages may arrive in any order, and the `count` may increase, the largest `count` received so far is used.
- **Missing counts:** If the received messages contain no `count`, then the requester can't know if more messages follow.
  Requesters may handle this differently.
  It's recommended to wait for more messages, and to complete the request once no additional messages arrive for some time.
  How exactly this is done (e.g. the duration to wait) may vary depending on the use case.
- **Filtering:** The requester only accepts the data that matches its request, i.e. samples at paths and with timestamps that were not requested are dropped.
- **Sample count:** Requesters are encouraged to also enforce the `count` of the request (the maximum number of samples per node) on the received data, but are not required to.
  The behaviour should be documented by the application.
- **Not subscription updates:** Responses only complete their request.
  They are not [subscription updates](#subscriptions), and are not forwarded to the receivers of subscriptions.
- **Best effort:** If the response is incomplete (e.g. because of a timeout), then the data received so far is delivered. Missing data is not an error.
- **Timeouts:** How long a requester waits for the remaining messages depends on the transport and the application. Applications define the timeouts, and implementations should make them configurable.
- **Excess data:** Messages that exceed the `count` of the response are an implementation error of the responder, and are dropped.
- **Late responses:** Data messages with an `id` that doesn't belong to an outstanding request (e.g. after a timeout) are dropped.
- **Ids:** Ids are unique per connection. If and when an `id` is reused, and the range of the ids, is decided by the application or implementation.

## Data deletion message

The deletion of data is requested in almost the same way as a data request.
The same rules for the [depth](#depth), the [interval](#range-intervals-and-limiting) and the order of the samples apply.

| Field     | Type             | Description                                                                                          |
|:----------|:-----------------|:-----------------------------------------------------------------------------------------------------|
| `path`    | `Array<String>`  | The path to be deleted                                                                               |
| `time`    | `Optional<Date>` | The start date of the interval (exclusive). Beginning of time is assumed if omitted.                 |
| `end`     | `Optional<Date>` | The end date of the interval (inclusive). End of time is assumed if omitted                          |
| `count`   | `Optional<UInt>` | The maximum number of samples to delete for each node in the tree. All matching samples are deleted if omitted. |
| `depth`   | `Optional<UInt>` | The number of levels below the path to delete. All values of the sub-tree are deleted if omitted.    |

If `count` is set, then the first `count` samples of each node are deleted, in the order given for [requests](#range-intervals-and-limiting).
For example, `count = 1` without `time` and `end` deletes the newest sample of each node, and `count = 1` with `time` set (and no `end`) deletes the oldest sample after `time`.
A `count` of `0` deletes no samples.

Deleting samples doesn't require a node to be removed: A node may continue to exist without samples.
Components may choose whether they drop leaf nodes that have no samples (and no children) after a deletion, see [sample trees](Model.md#sample-tree).
Deletion messages have no response.

## No acknowledgements

SOIL doesn't define acknowledgements or other generic confirmations for messages.
Only [requests](#data-request-message) have [responses](#responses).
All other messages (data, deletions and subscription messages) are not answered.

If a component needs feedback for these messages, then it is handled by the logic of the components, for example:
- A component may send back the data that was set (an echo), e.g. after a command was executed
- A component may publish the result of an operation at a special path, which the sender can request or subscribe to
- The sender may request the data afterwards to verify that it was stored or deleted

An `id` in a data message therefore only identifies a [response](#responses), and is not used for any other purpose.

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
A subscription is opt-in: Only paths with a matching inclusion are part of it, so an empty subscription includes nothing.
It lasts until the connection is closed (see [lifetime of subscriptions](Subscriptions.md#lifetime-of-subscriptions)).

Components currently don't respond to subscription messages.
Subscription updates are data messages without an `id`, while [responses](#responses) to requests are never treated as subscription updates.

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
The layers of a connection, and its lifecycle, are described in [Connections.md](Connections.md).

#### Arbitrary message size

Due to its generic nature, a single SOIL message may grow arbitrarily large.
The transport layer should allow the transmission of messages up to a reasonable upper limit that depends on the concrete mission requirements.
Alternatively, it may split the binary data of messages, and recombine it on the receiver side.
Components may also split large data into several data messages, e.g. the [response](#responses) to a request, which is [collected](#handling-responses) by the requester.
Otherwise, each data message is processed independently of the others.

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

Even if the transport layer preserves the order, a component may process the received messages in a different order:
Components that process messages concurrently (as the core implementations do, see [completion of operations](Components.md#completion-of-operations)) can complete a later message before an earlier one,
e.g. a request received after a data message may be answered before the data is stored.

Responses are matched to their request using the `id`, and can be tracked with the `count`, so their order doesn't matter.
The effect of other messages can however depend on the order in which they are processed:

- **Subscription rules:** A rule [replaces an earlier rule](Subscriptions.md#composing-subscriptions) for the same path and depth, and a rule deletion only removes the rules that exist when it is processed.
- **Data and deletion messages:** A deletion removes the samples of a data message only if it is processed after it.
- **Samples with the same timestamp:** The sample processed last [replaces the others](Model.md#unique-timestamps).
- **Requests:** A response reflects the data at the time the request is processed, which may not include the changes of messages sent before it.

SOIL messages contain no sequence numbers, so a receiving component can't detect that messages were reordered.
A sender that depends on the order has these options:

- Use a transport layer that preserves the order of messages, with a receiving component that processes them in the order received. Note that processing messages concurrently can reorder them, even if the transport layer preserves their order.
- Wait until the effect of a message is confirmed by the logic of the components before sending the next one (see [no acknowledgements](#no-acknowledgements)), e.g. by an echo of the data, or by requesting the data.

### Capabilities

SOIL defines no mechanism to discover which features a component supports (e.g. requests, subscriptions, value ranges, or maximum message sizes).
The capabilities of the connected components should be known during the setup of a system, e.g. from configuration or documentation.
Each component acts on a best-effort basis: Messages and fields it doesn't support are ignored, and data that exceeds its limits may be clamped or dropped.

### Limited implementations

SOIL is considered a concept first, and an implementation second.
Components with limited capabilities (e.g. microcontrollers, or simple encodings over narrow links) can apply the concept without implementing all features.
They can use a subset of the primitives and messages, for example:

- Only data messages, e.g. a sensor that sends its measurements and doesn't support requests or subscriptions.
- Only a single sample per message, without child nodes, e.g. with a simple encoding that contains just a path, a value and a timestamp.
  Responses can still be sent by [splitting them](Connections.md#splitting-responses) into messages with a single sample.
- Only some value types, e.g. integers and doubles.
- Only current values, without history, or only requests with a `depth` of `0`.
- A fixed set of paths, e.g. defined at compile time.

Such components can still be connected to a full SOIL system, e.g. through an adapter that converts between their messages and the standard ones.
Which subset is used, and how it maps to the full concept, is not specified, and should be documented by the implementation (see [capabilities](#capabilities)).
