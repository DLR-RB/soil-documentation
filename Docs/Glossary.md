
## Glossary

This document provides an overview of common terms used to describe `SOIL`.

#### Component

A single unit that acts according to the `SOIL` principles.
It may have `inputs` and/or `outputs`, and interacts with other components through messages.

#### State

A `state` is considered to be a single point of data over time, such as a temperature, a configuration setting, or any other piece of information that can change.
If a `state` is transmitted between components, then it is an [output](#output) for the sending component and an `input` for the receiver.
Each `state` is identified by a [path](#path), which denotes its location in the data tree structure.

#### Path

A path is a list of [path component](#path-component)s that serves as the identifier for a state.
This may be familiar from other systems, e.g. file system paths, except that `SOIL` purposefully treats a path as a list of components, rather than implicitly treating some separators (e.g. `/` or `.`) as special.
There are therefore no restrictions on the content of paths, although empty components are discouraged (see [data model](Model.md#strings-and-names)).

#### Path component

The building block of a `path`. All current `SOIL` implementations and encodings use strings as path components, so that a path could be `["some", "unique", "path"]`.
A path component can contain any characters, including common delimiters like `/` or `.`, which have no special meaning in `SOIL`.
Theoretically, `SOIL` systems could also use other types for path components (e.g. integers), but this is not supported by any current implementation.
Since path components are full UTF-8 strings, a path can only be written as a single string with proper escaping (see [path strings](Model.md#path-strings)).

#### Output

An output is used by a [logic](#logic) to provide the results of its computations.
Each output is defined by a [path](#path) at which the data is published.

#### Input

An input is a [path](#path) that a [logic](#logic) observes to perform its computations.

#### Logic

A logic (block) is a SOIL component that transforms data from [inputs](#input) to [outputs](#output) according to some rules. There are many different types of logic, such as limit checkers, unit converters, path transformers, and many more.

#### Value

A value is a single piece of information located at a [path](#path). It has one of the types `Null`, `Integer`, `Double`, `String`, `Data`, `Path`, `List`, or `Map`, see the [data model](Model.md#value).

#### Timestamp

A timestamp is associated with a [value](#value), denoting the time of its creation. All standard [encodings](#encoding) represent it as the seconds since January 1st, 1970 (UTC). A timestamp may be absent, which implies the current time (see [data model](Model.md#sample)).

#### Sample

A sample consists of a [value](#value) and a [timestamp](#timestamp). Samples are associated with [paths](#path) and can form a sample [tree](#tree).
Some components, like [storage](#storage) can hold many samples for a single path, to provide the history of a data point over time.

#### Tree

A tree consists of a number of nodes that can contain [samples](#sample), where each node can have child nodes identified by a [path component](#path-component). The list of components from the root node to the target node is called the [path](#path). Trees are the standard way of representing and transmitting data in `SOIL`.

#### Receiver

A receiver is a component that is capable of accepting `SOIL` data in the form of [trees](#tree), without having requested it.
See [component roles](Components.md#roles).

#### Distributor

A distributor sends data (in the form of trees) to a [receiver](#receiver) at its own discretion, without being asked.
It is not necessarily the source of the data, and may also relay data of other components.
Earlier versions of the documentation called this role "transmitter".

#### Data connection

A data connection is both a [receiver](#receiver) and a [distributor](#distributor): It accepts data, and sends data to its receiver at its own discretion.

#### Provider

A provider is a `SOIL` component from which data can be requested. It doesn't send data on its own.

#### Storage

A storage is a combination of a [receiver](#receiver) and a [provider](#provider), that also provides a `delete` operation. A storage can be a full database, or just something small that can store a limited amount of data.

#### Observable

An observable is a [distributor](#distributor) that provides subscription services, by only sending the data that matches the [subscription](#subscription) of its [receiver](#receiver).

#### Node

A node is an element of a [tree](#tree), identified by its [path](#path). It may contain [samples](#sample) and child nodes.
Components can also be used at a node, so that they only operate on the sub-tree below it, with paths relative to the node (see [nodes](Components.md#nodes)).

#### Hosted component

A local component that is exposed over a [connection](#connection), so that remote components can use it. See [hosted and remote components](Components.md#hosted-and-remote-components).

#### Remote component

A component on the other side of a [connection](#connection), which is used as if it were local. It sends messages for the operations performed on it, and processes the received responses and updates.

#### Subscription

A subscription is the set of [inclusion](#inclusion) and [exclusion](#exclusion) rules that a component has sent to an [observable](#observable).
It determines which future updates the observable sends to the component. See [Subscriptions.md](Subscriptions.md).

#### Inclusion

A subscription rule that adds a [path](#path) (and optionally the sub-tree below it, up to a [depth](#depth)) to a [subscription](#subscription).

#### Exclusion

A subscription rule that removes a [path](#path) (and optionally the sub-tree below it, up to a [depth](#depth)) from a [subscription](#subscription).

#### Depth

The number of levels below a [path](#path) that are targeted by a request, deletion, or subscription rule.
A depth of `0` targets only the path itself, while a missing depth targets the full sub-tree.

#### Request id

An optional number (`id`) included in a request, and in all messages of its response, used to associate the [responses](Messages.md#responses) with the request. Ids are unique per connection.

#### Response

The data messages sent in reply to a request, which contain the `id` of the request (if it has one), and the total number of messages (`count`).
Responses are the only replies defined by SOIL, and are not [subscription](#subscription) updates. See [responses](Messages.md#responses).

#### Connection

A connection provides data transmission between two `SOIL` components, like a [receiver](#receiver) and a [distributor](#distributor). Connections can be realized over many different transport layers. There are message connections that transport `SOIL` messages, while others transport the [encoded](#encoding) messages, or even a binary stream containing [frames](#framing), see [connections](Connections.md).

#### Message

Messages are used to transport `SOIL` data between components.
There are different types of messages, as documented in [Messages.md](Messages.md).

#### Encoding

An encoding is used to represent [messages](#message) as binary data.
There are a few standard encodings provided by SOIL, such as [JSON](Encodings/JSON.md) or [Protobuf](Encodings/protobuf/Protobuf.md), but custom encodings are also possible.

#### Value encoding

A value encoding represents a single [value](#value) as binary data, independent of messages, e.g. to store it in files or databases.
See [Encodings](Encodings/Readme.md#value-encodings).

#### Framing

Framing is needed for [connections](#connection) where the underlying transport layer only provides a binary stream (without message boundaries), like a TCP socket. The framing is applied around [encoded](#encoding) messages to ensure that they can be detected in the stream, see [Framing.md](Framing.md).
