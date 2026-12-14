# Tutorial: A first SOIL system

This tutorial builds a small system on paper: a room with a temperature sensor, and a client which follows it.
It introduces the concepts in the order in which you need them, independent of a programming language.
To run it as code, see the [implementations](#try-it) at the end.

The messages are shown in the [JSON encoding](Encodings/JSON.md).

## 1. Model the data

All data is arranged in a tree. A node is identified by its [path](Glossary.md#path), a list of names,
and holds [samples](Model.md#sample): values with a timestamp.

    room
     ├── temperature    21.5 (Double)
     └── heater         23.0 (Double)

Start by deciding which states your system has, and at which path each one is.
Here they are `["room", "temperature"]` (measured by a sensor) and `["room", "heater"]` (the target of a heater).

## 2. Choose the components

Each part of the system takes one or more [roles](Components.md#roles):

| Part    | Role                                                  | Why                                  |
|:--------|:------------------------------------------------------|:-------------------------------------|
| Server  | [Observable storage](Components.md#observable-storage) | Keeps the data, and reports changes |
| Sensor  | A client which writes to the server                   | Measures on its own                  |
| Display | A [receiver](Components.md#receiver) of updates       | Shows new values                     |

The server *hosts* the storage over its connections, and the clients use it as a
[remote component](Components.md#hosted-and-remote-components), as if it were local.

## 3. Subscribe

The display asks for all updates below `room`:

```json
{
    "message": "include",
    "path": ["room"]
}
```

The server doesn't answer. SOIL has [no acknowledgements](Messages.md#no-acknowledgements).

## 4. Send a value

The sensor sends a measurement. `time` is in seconds since January 1st, 1970 (UTC):

```json
{
    "path": ["room", "temperature"],
    "value": 21.5,
    "time": 1767268800
}
```

The server stores the sample. Since the path matches the subscription, it also sends the data to the display,
in a data message like the one above.

A node holds [one sample per timestamp](Model.md#unique-timestamps), so sending the same message twice stores it once.

## 5. Request a value

A component which wasn't subscribed can ask for the current value. With a `count` of `1`, only the newest sample is returned:

```json
{
    "message": "read",
    "path": ["room", "temperature"],
    "count": 1,
    "id": 1
}
```

The response is a data message with the same `id`. Its `count` is the number of messages of the response:

```json
{
    "path": ["room", "temperature"],
    "value": 21.5,
    "time": 1767268800,
    "id": 1,
    "count": 1
}
```

Without `count`, the request returns the [history](Messages.md#range-intervals-and-limiting) of the node, newest first.

## 6. Connect the parts

The messages can be sent over any [connection](Connections.md). For example, with TCP:

    TCP (bytes) → framing (frames) → JSON encoding (messages) → component

Both sides use the same layers. Keep in mind that messages may be
[processed in a different order](Messages.md#message-order) than they were sent:
A request which directly follows a write may not include the written value yet.

## Next steps

- Let a heater component subscribe to `["room", "heater"]`, and set its target by writing to this path.
- Restrict who may write the target with [access control](Access%20control.md).
- Add [logging or configuration](Use%20cases.md), which are just more data in the tree.

## Try it

| Language | Start with                                                                                                        |
|:---------|:------------------------------------------------------------------------------------------------------------------|
| Java     | [Guide](https://github.com/DLR-RB/soil-core-java/blob/main/src/documentation/best_practice.md) with a runnable quickstart |
| Python   | [Best practices](https://github.com/DLR-RB/soil-core-python/blob/main/documentation/best_practice.md)             |
| Swift    | [soil-core-swift](https://github.com/DLR-RB/soil-core-swift)                                                      |
