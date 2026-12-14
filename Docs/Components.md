# Components

A SOIL system is a collection of components that exchange data.
This document describes the roles that components can take, how local components are connected to remote ones, and some common patterns used by the implementations.

 > For brevity, paths in this document are abbreviated using `.`, e.g. `a.b` represents the path `["a", "b"]`.

## Roles

The roles describe which operations a component supports.
They are abstract interfaces, so a component can take several roles at once, and a component can implement each role in any way:
A storage may be a database, a small buffer, or just a connection to another component.

| Role                                       | Operations                                    | Description                                                                        |
|:-------------------------------------------|:----------------------------------------------|:-----------------------------------------------------------------------------------|
| [Receiver](#receiver)                      | accept                                        | Accepts data that is sent to it                                                    |
| [Provider](#provider)                      | read                                          | Provides data when it is requested                                                 |
| [Storage](#storage)                        | accept, read, delete                          | A receiver and a provider, which also deletes data                                 |
| [Distributor](#distributor)                | set receiver                                  | Sends data to a receiver without being asked                                       |
| [Data connection](#data-connection)        | accept, set receiver                          | A receiver and a distributor                                                       |
| [Observable](#observable)                  | set receiver, include, exclude, clear         | A distributor that sends only the data matching a [subscription](Subscriptions.md) |
| [Observable storage](#observable-storage)  | accept, read, delete, set receiver, include, exclude, clear | A storage that is also observable                                    |

### Operations and messages

Each operation (except setting the receiver) corresponds to one of the six [message types](Messages.md#message-types), so that every role can be used over a connection:

| Operation      | Parameters                                    | Message                                                          | Role         |
|:---------------|:----------------------------------------------|:-----------------------------------------------------------------|:-------------|
| accept         | `path`, `data`                                | [Data message](Messages.md#data-message)                         | Receiver     |
| read           | `path`, `time`, `end`, `depth`, `count`       | [Request message](Messages.md#data-request-message), answered by data messages with an `id` | Provider |
| delete         | `path`, `time`, `end`, `depth`, `count`       | [Deletion message](Messages.md#data-deletion-message)            | Storage      |
| include        | `path`, `depth`                               | [Subscription inclusion](Messages.md#subscription-rules)         | Observable   |
| exclude        | `path`, `depth`                               | [Subscription exclusion](Messages.md#subscription-rules)         | Observable   |
| clear          | `path`, `depth`                               | [Subscription deletion](Messages.md#deleting-subscription-rules) | Observable   |
| set receiver   | The receiver (or none)                        | None, the receiver is the other side of the connection           | Distributor  |

A distributor delivers its data by calling the accept operation of its receiver.
Over a connection, this is a data message without an `id`.

### Receiver

A receiver accepts trees of samples for a path, without having requested them.
What it does with the data is up to the component: It may store it, forward it, process it, or ignore parts of it (e.g. due to [access control](Access%20control.md)).

The name was chosen because data is received without necessarily being requested.
It doesn't imply that the data is consumed (like a "sink" or "consumer"), or that the component chose which data to receive (like a "subscriber").

### Provider

A provider makes data available when it is requested, but doesn't send data on its own.
It has a single read operation with the parameters of a [request message](Messages.md#data-request-message), which serves all data retrieval needs:
Current values, historic data, and the structure of the tree (with `count = 0`).

### Storage

A storage combines a receiver and a provider, and additionally deletes data with the parameters of a [deletion message](Messages.md#data-deletion-message).
A storage can be a full database, or just something small that can store a limited amount of data.

### Distributor

A distributor sends data to a receiver at its own discretion, without being asked.
It has a single receiver, which is set (or removed) with the set receiver operation.
A distributor is not necessarily the source of the data it sends, it may also be a relay.

> Earlier versions of the documentation used the term "transmitter" for this role.

### Data connection

A data connection is both a receiver and a distributor:
It accepts data that is sent to it, and sends data to its receiver at its own discretion.
A typical example is a connection to a remote component that sends data, and can also receive data, e.g. a sensor that also accepts commands.

### Observable

An observable is a distributor that tracks a [subscription](Subscriptions.md), and only sends the data matching the subscription to its receiver.
The subscription is managed with the include, exclude and clear operations.

### Observable storage

An observable storage is a storage and an observable at the same time:
The data that it accepts is stored, and also sent to its receiver if it matches the subscription.
It supports all six message types.

## Hosted and remote components

Components can be used over a [connection](Connections.md), so that local and remote components are used in the same way:

- A **hosted component** exposes a local component over a connection.
  It receives messages from the connection, performs the corresponding operations on the local component, and sends the results (responses and subscription updates) back.
- A **remote component** represents a component on the other side of a connection.
  It provides the same operations as a local component, sends the corresponding messages, and processes the received responses and updates.

A component and its remote counterpart therefore have the same role, and can be used interchangeably by other components.

### Messages handled by each side

Each hosted or remote component only handles the messages of its role.
All other messages are ignored, as required for components that don't support a feature (see [capabilities](Messages.md#capabilities)).

| Component                   | Sends                                                    | Handles                                                    | Ignores                                   |
|:----------------------------|:---------------------------------------------------------|:-----------------------------------------------------------|:------------------------------------------|
| Hosted storage              | Responses (data messages with an `id`)                   | Data, request and deletion messages                        | Subscription messages                     |
| Hosted observable           | Subscription updates (data messages without an `id`)     | Subscription messages                                      | Data, request and deletion messages       |
| Hosted observable storage   | Responses and subscription updates                       | All messages                                               | -                                         |
| Remote storage              | Data, request and deletion messages                      | Data messages with the `id` of an outstanding request      | All other messages                        |
| Remote observable           | Subscription messages                                    | Data messages without an `id` (subscription updates)       | All other messages                        |
| Remote observable storage   | All messages                                             | Data messages (responses and subscription updates)         | Request, deletion and subscription messages |
| Remote distributor          | -                                                        | Data messages without an `id`                              | All other messages                        |
| Remote data connection      | Data messages                                            | Data messages without an `id`                              | All other messages                        |

A data message with an `id` is a [response](Messages.md#responses), and is never treated as a subscription update or as written data.
Remote components that don't send requests (e.g. a remote observable) drop these messages, like any [late response](Messages.md#handling-responses).
A hosted storage, on the other hand, treats a received data message as written data, independent of its `id` (see [no acknowledgements](Messages.md#no-acknowledgements)).

A remote observable keeps a copy of the subscription rules that it sent, and also filters the received updates with them.
This removes data that was sent by the other side before a rule was applied.

## Sharing a storage between subscribers

A single storage can serve multiple connected components, each with its own subscription.
Each connected component (e.g. each connection of a server) gets its own observable storage, which shares the stored data with the others, but has its own receiver and subscription rules.
Data written by any of them is stored once, and then sent to every component whose subscription matches.

This includes the component that wrote the data:
A component that writes to paths it is subscribed to receives its own data back as a subscription update.
See [echoes](Subscriptions.md#echoes) for the consequences.

Since each component has its own receiver, a slow receiver should not delay the delivery of data to the other components.

## Nodes

A node is a view of a component at a sub-path of its tree.
It provides the same operations as the component, but all paths are relative to the path of the node:
A node at `a.b` of a storage maps a read of `c` to a read of `a.b.c`, and the data it returns is located at `c`.

Components can be mounted at a node, so that they only operate on a sub-tree, without knowing where it is located.
This is the recommended way to [prevent path collisions](FAQ.md#how-do-i-prevent-path-collisions-when-multiple-components-produce-the-same-states) between components that produce the same states:
Each component gets its own node, and uses paths relative to it.

Nodes are also used to restrict a component to a part of the data, e.g. a [logger](Use%20cases.md#logging) writes to a node of the data tree.
Implementations may provide typed nodes, which only accept and return values or trees of a single type of the programming language.

## Completion of operations

The operations of components may take some time, e.g. if the data is stored in a database, or sent over a connection.
In the implementations, operations are therefore started and complete asynchronously, and the order in which they are executed is not guaranteed:
A read started after a write may be executed before the data is stored.

If an operation depends on a previous one, then the caller waits for the completion of the previous operation, before starting the next one.
Completion only means that the component performed the operation (e.g. the data is stored, or the message was sent), but not that the remote side of a connection processed it, since SOIL has [no acknowledgements](Messages.md#no-acknowledgements).

The same applies to messages received over a connection:
Hosted components process received messages concurrently, so they may be executed in a different order than they were received, see [message order](Messages.md#message-order).

## Persistent storage

Implementations may provide storages that persist the data, e.g. in files or databases.
The format of the stored data is specific to the implementation, and is not defined by SOIL.
The [value encodings](Encodings/Readme.md#value-encodings) can be used to store single values.
A common format would only need to be specified if the stored data should be shared between different implementations.
