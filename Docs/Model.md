# SOIL Data Model

This document describes the SOIL data model.

Data in SOIL is structured around [Values](#value), [Samples](#sample), and [SampleTrees](#sample-tree).

## Value

A SOIL `Value` is a piece of data that has one of the following types:

| Type       | Description                                                                                             |
|:-----------|:--------------------------------------------------------------------------------------------------------|
| `Null`     | A value without content. Its meaning is application-specific, see below                                 |
| `Integer`  | An integer value, can be negative. The supported range is implementation-specific                       |
| `Double`   | A floating-point value. The supported range and precision is implementation-specific                    |
| `String`   | A UTF-8 string value. The supported length is implementation-specific                                   |
| `Data`     | Binary data. The supported length is implementation-specific                                            |
| `Path`     | A list of strings representing a SOIL path                                                              |
| `List`     | An ordered list of `Value`s. Each element of the list can be an arbitrary value, including nested lists and maps |
| `Map`      | An unordered collection of `Value`s keyed by strings. Each key exists only once, and the associated element can be an arbitrary value |

The recursive structure with lists and maps allows values to represent arbitrarily complex data structures.

While the value ranges are implementation-specific, it is recommended to support at least 64-bit signed integers and 64-bit IEEE 754 doubles (including NaN and infinity), so that values can be exchanged between different implementations without loss.

SOIL has no boolean type. Booleans are represented as the `Integer` values `0` (`false`) and `1` (`true`), see the [FAQ](FAQ.md#why-are-booleans-not-a-primitive-type).

If an encoded map contains the same key multiple times, then the last occurrence is used.
Map keys that are [equivalent](#strings-and-names) are treated as the same key.

The meaning of `Null` is defined by the application.
It may signal the absence of a value, a deleted object, or something else.
SOIL itself doesn't treat a `Null` sample differently from other samples, and it is not a deletion.

### Strings and names

Strings are compared by their meaning, not by their bytes:
Strings that are equivalent according to Unicode canonical equivalence (e.g. a precomposed `é` and `e` followed by a combining accent) are treated as equal.
This applies to path components, child names of trees, and map keys.
Child names and map keys that are equivalent are treated as the same name, i.e. as [duplicates](#sample-tree).
Components may store and forward the original representation, as long as they treat equivalent names as the same node.

Applications should avoid names that are very similar to each other, but are not equivalent (e.g. look-alike characters from different scripts, or differences in case).
SOIL doesn't treat them as equal.

Empty path components are allowed, but discouraged.
SOIL defines no limits for the length of strings, path components and paths, or for the depth of trees.
Implementations and applications should state the limits they support.

Applications may restrict which strings they use as path components, e.g. to be compatible with other systems (like file systems or databases), or with [path strings](#path-strings).
SOIL itself places no restrictions on them.

### Path strings

A path is a list of strings, not a single string (see the [FAQ](FAQ.md#why-are-paths-defined-as-lists-and-not-as-a-single-string-like-in-file-systems)).
Paths can still be converted to strings, e.g. for display, by joining the components with a separator like `.` or `/`.

Since path components are full UTF-8 strings, they can contain the separator themselves.
A path string is therefore ambiguous without proper escaping:
`a.b.c` may represent `["a", "b", "c"]`, `["a.b", "c"]`, or `["a", "b.c"]`.

- Path strings without escaping should only be used for display, and should not be converted back to paths.
- If path strings must be converted back to paths (e.g. to edit them as text), then the separator and the escape character in the components must be escaped.
  For example, the JavaScript implementation escapes `/` and `\` in components with `\`, and writes empty components as `\e`.
- SOIL defines no standard format for path strings. Components should exchange paths as lists, e.g. as [`Path` values](#value) or in the `path` field of messages.

## Sample

A sample is the combination of a [Value](#value) with a timestamp.

| Field     | Type             | Description                                                                       |
|:----------|:-----------------|:----------------------------------------------------------------------------------|
| `value`   | `Value`          | The value associated with the sample.                                             |
| `time`    | `Optional<Date>` | The timestamp associated with the `value`. An empty time implies the current time |

The exact implementation and reference date of a timestamp is not defined by SOIL, and is chosen by the implementation or application.
All standard [encodings](Encodings/Readme.md) represent timestamps as the seconds since January 1st, 1970 (UTC).

SOIL allows components without a clock.
Which time is used for the timestamps (e.g. wall-clock time, a mission time, or a counter) is specific to the application and implementation.
There are no defined bounds for timestamps (earliest and latest date), which are also specific to the application and implementation.

A missing timestamp remains unset when samples are encoded and decoded, i.e. encodings don't replace it with the current time.
Components receiving a sample without a timestamp may choose to set it to the current time, e.g. when storing the sample.
When samples are sorted by time, samples without a timestamp are treated as having the timestamp "end of time", i.e. they are sorted after all samples with a timestamp.

### Unique timestamps

A node holds at most one sample for each timestamp.
Since all samples without a timestamp share the timestamp "end of time", a node also holds at most one sample without a timestamp.

- A component that stores a sample with the same timestamp as an existing sample of the node replaces the existing sample.
- If a data message contains several samples with the same timestamp for a node, then the last one in the message wins. This also applies to samples without a timestamp.
- Timestamps are compared with the [precision](#timestamp-precision) of the component.

### Timestamp precision

The precision of timestamps is implementation-specific, so a component may round the timestamps that it receives from other components.

The timestamps of a component must however survive an encoding round trip:
If a component encodes one of its timestamps, and decodes the result again, then it obtains exactly the original timestamp.
This applies to every encoding supported by the component.
Without this guarantee, a request can't reliably [continue from the last received sample](Messages.md#continuing-a-query).

> For example, a component using the standard encodings can store timestamps with a resolution of one microsecond, and round to the nearest microsecond when decoding.
> This recovers every such timestamp exactly for dates before the year 2106.

### Timestamp range

The range of timestamps that a component supports is implementation-specific.
Decoders don't reject a timestamp because it is outside of this range, but clamp it to their earliest or latest supported timestamp.
This applies to every encoding. Note that clamped samples of a node can have the same timestamp, see [unique timestamps](#unique-timestamps).

Non-finite timestamps (NaN and infinity) are not clamped, but rejected.
A number of a text encoding which is too large to be represented is not an infinite timestamp, but one outside of the range.

## Sample Tree

A sample tree is a recursive structure that contains samples, and is organized as a data tree.

| Field      | Type                      | Description                                                                           |
|:-----------|:--------------------------|:--------------------------------------------------------------------------------------|
| `samples`  | `Array<Sample>`           | The samples at this node (may be empty)                                               |
| `children` | `Map<String, SampleTree>` | The child nodes below this node, indexed by their name (path component), may be empty |

Each child is again defined as a `SampleTree`, so structures with an arbitrary number of levels are possible.
Each child name exists only once in a node. If an encoded tree contains the same child name multiple times (or [equivalent](#strings-and-names) names), then the last occurrence is used.

Nodes may exist without samples, e.g. as the parents of nodes with samples, or after all their samples were deleted.
Components may choose whether they drop leaf nodes that have no samples and no children.
[Requests](Messages.md#range-intervals-and-limiting) with a `count` of `0` return the existing nodes without their samples.

## Mapping complex data

The value types are intentionally simple.
How other data (e.g. dates, identifiers, enumerations, or structures) is represented with these types is left to the applications.
Some conventions used by the implementations are described in the [use cases](Use%20cases.md#mapping-complex-data).
