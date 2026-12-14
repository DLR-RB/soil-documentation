# Use cases

SOIL only defines a data model and a few messages, but many common tasks can be built on top of them.
This document describes some examples, and the conventions used by the implementations.
None of them is required to use SOIL: Applications choose what they need, and may define their own conventions.

 > For brevity, paths in this document are abbreviated using `.`, e.g. `a.b` represents the path `["a", "b"]`.

## Data distribution

The basic use case is the exchange of data between components:
Components write data to other components, request it, and subscribe to updates.
Since all components use the same [roles](Components.md#roles), they can be combined freely, e.g. to forward, filter, or restructure data.

## Storage

A [storage](Components.md#storage) holds the samples of each path over time, so it provides both the current values and the history of the data.
Storages can be kept in memory, or [persist](Components.md#persistent-storage) the data in files or databases.
Over a connection, the same storage can be shared by many components, which can also [subscribe](Components.md#sharing-a-storage-between-subscribers) to the changes made by others.

## Configuration

Configuration settings can be stored as normal states, e.g. at a [node](Components.md#nodes) of the component that uses them.
A component reads its settings when it starts, and subscribes to them to apply changes while it runs.
This follows the principle "dynamic by default, static if needed" (see the [Readme](../Readme.md#dynamic-by-default-static-if-needed)):
Settings that must not change during operation are protected with [access control](Access%20control.md), instead of only being read at startup.

Since a configuration is also data, it can be inspected, logged, and changed with the same tools as all other data.

## Logging

The core libraries write log entries into the data tree, so that logs can be stored, requested, and subscribed to like any other data.

- A logger writes to a [node](Components.md#nodes) of the data tree.
- Each log entry is a `String` sample, with the time of the entry as its timestamp.
  It is written to a child node named after the log level of the entry, e.g. `warning`.
- The log levels are, in increasing order: `trace`, `debug`, `info`, `warning`, `error`.
- The log level of a logger is stored as a `String` at the child node `level`.
  Entries below this level are discarded.
- Child loggers (e.g. for parts of a component) use child nodes of their parent.
  A child logger without a level inherits the level of its parent.
  Without any level up to the root logger, a default level is used (`warning` in the Swift implementation).

For example, a logger at `log` with a child logger `network` could create these nodes:

| Path                  | Content                                                       |
|:----------------------|:--------------------------------------------------------------|
| `log.level`           | `"info"`                                                      |
| `log.info`            | The `info` entries of the logger, e.g. `"Started"`            |
| `log.network.error`   | The `error` entries of the child logger                        |
| `log.network.level`   | Optional, the level of the child logger (otherwise `"info"` from the parent) |

Since the log level is a normal state, it can be changed by other components while the system runs, e.g. to enable `debug` entries for a single part of a component.

## Data models

Complex applications often need relational data models, e.g. objects with properties and references to other objects.
These models can be flattened into the data tree, with a node for each object, and child nodes for its properties.
Since every property is a timestamped state, changes made by different components can be synchronized with requests and subscriptions,
and the history of all objects is available.

An implementation of data models in Swift is available in [soil-model](https://github.com/christophhagen/soil-model).

## Mapping complex data

SOIL only defines a small set of [value types](Model.md#value).
How other data (e.g. dates, identifiers, enumerations, or structures) is represented with these values is left to the applications.

The implementations provide conversions between types of the programming language and SOIL values, but these are conventions, not part of the specification.
For example, the Swift implementation converts:

- Integers, `Double`, `String` and binary data to the corresponding SOIL types, and booleans to `Integer` (`0` and `1`)
- Dates to `Double` (seconds since January 1st, 1970), and identifiers (`UUID`) and URLs to `String`
- Enumerations to their raw values
- Optionals, lists, sets and dictionaries to `Null`, `List` and `Map` values
- Structures either to a single `Map` value at one node, or spread over a tree, with a child node for each property

Spreading a structure over a tree allows other components to read and subscribe to its parts individually, while a single value keeps all parts together with the same timestamp.

Components that exchange such data must agree on the representation, e.g. by documenting it with the paths.
