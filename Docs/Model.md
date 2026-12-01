# SOIL Data Model

This document describes the SOIL data model.

Data in SOIL is structured around [Values](#value), [Samples](#sample), and [SampleTrees](#sample-tree).

## Value

A SOIL `Value` is a piece of data that has one of the following types:

| Type       | Description                                                                                             |
|:-----------|:--------------------------------------------------------------------------------------------------------|
| `Null`     | The absence of a value                                                                                  |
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

## Sample

A sample is the combination of a [Value](#value) with a timestamp.

| Field     | Type             | Description                                                                       |
|:----------|:-----------------|:----------------------------------------------------------------------------------|
| `value`   | `Value`          | The value associated with the sample.                                             |
| `time`    | `Optional<Date>` | The timestamp associated with the `value`. An empty time implies the current time |

The exact implementation and reference date of a timestamp is not defined by SOIL, and is chosen by the implementation or application.
All standard [encodings](Encodings/Readme.md) represent timestamps as the seconds since January 1st, 1970 (UTC).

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

## Sample Tree

A sample tree is a recursive structure that contains samples, and is organized as a data tree.

| Field      | Type                      | Description                                                                           |
|:-----------|:--------------------------|:--------------------------------------------------------------------------------------|
| `samples`  | `Array<Sample>`           | The samples at this node (may be empty)                                               |
| `children` | `Map<String, SampleTree>` | The child nodes below this node, indexed by their name (path component), may be empty |

Each child is again defined as a `SampleTree`, so structures with an arbitrary number of levels are possible.
Each child name exists only once in a node. If an encoded tree contains the same child name multiple times, then the last occurrence is used.
