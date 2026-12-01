# Access control

`SOIL` is capable of simple but powerful access control mechanisms due to the tree structure of the data.

The main philosophy of access restrictions is:

> Restricted areas should be invisible to the client

This means that all functions should behave as if the restricted data is simply not present.
This is true for all read operations, although it can't be fully implemented for write operations.

## Approach

Essentially, a component can determine how to interact with other components by checking if they are allowed to read or write specific paths.
The access control logic can therefore be covered by only two functions:

```
canRead(component: ComponentId, path: Path) -> Bool
canWrite(component: ComponentId, path: Path) -> Bool
```

These functions can be used for all interactions to determine appropriate behaviour.
A suggestion for more complex scenarios can be found [below](#complex-access-api).

## Incoming values

A component that receives a [data message](Messages.md#data-message) calls `canWrite()` with the component id (determined by the transport layer) for the path of every node of the received tree that contains samples.
The path of a node consists of the `path` within the message, followed by the names of the child nodes leading to it.
Samples of a node can be saved (or forwarded) if the result for its path is `true`.
Otherwise the component discards them, while the allowed parts of the tree are processed as usual.

> Checking only the `path` of the message is not sufficient.
> The permission to write a path doesn't imply the permission to write the paths below it,
> and a sender can reach any of them through the child nodes of the tree.

If an acknowledgement is requested and the component supports [acknowledgements](Messages.md#acknowledgements), then it is sent as if all data was saved (in accordance with the main philosophy above).
Note that it's not possible to fully hide the missing write permissions from other components:
They can request historic values to check if their data was actually stored.
This could only be prevented by saving all illegitimate writes separately, and provide them to the restricted component if needed.
This would be a major effort with an increased attack surface for denial-of-service attacks, so it is not recommended in practice.

It's also possible to implement clients that only save received values if they are in response to a request.

> The `canWrite` function may be extended with a `wasRequested` argument.

## Value requests

For received requests for values, the component should call `canRead()` for all paths that are part of the response,
and limit the transmitted values to those that are allowed.
If the restrictions cause the responses to be empty, and an `id` was set, then the component should respond with an empty message of the requested root path.

## Data deletion

A component that receives a [deletion message](Messages.md#data-deletion-message) calls `canWrite()` for all paths affected by the deletion,
and only deletes the data that the component is allowed to modify.
Unauthorized parts of the deletion are silently skipped, and no failures are reported back to the requesting component.
If the message contains an `id` and the component supports [acknowledgements](Messages.md#acknowledgements), then the acknowledgement is sent as if the full deletion was performed.

As with incoming values, the restriction can't be fully hidden:
If the requesting component has read access to the data that should be deleted, then it can request the data afterwards to check if the deletion was successful.

## Subscriptions

Subscriptions for components should be accepted independent of the access rights of the component.
This allows subscriptions to be established, and access to resources can be granted later.
It also simplifies the reasoning about the data to deliver, since components can simply subscribe to the full tree,
and then receive only the data of paths where they have access.

Due to this mechanism, a component needs to check the access manager before sending data to subscribers.
As for [requests](#value-requests), `canRead()` is checked for all paths contained in the data, and only the allowed parts are sent.

## Exclusions

There are also no access rights involved when requesting exclusions.

## History requests

Read access to the requested path is checked before the data is gathered.
Components may introduce more fine-grained checks to limit the history, e.g. only provide the last 24 hours.
The restricted interval should then be read from the database, and provided it as usual.

## Complex access API

To cover more complex access rules a full API may look like this:

```
canWrite(component: ComponentId, path: Path, time: Timestamp, wasRequested: Bool) -> Bool
canRead(component: ComponentId, path: Path, time: Timestamp) -> Bool
canReadHistory(component: ComponentId, path: Path, start: Timestamp, end: Timestamp) -> Range<Timestamp>?
```

## Access data storage

A SOIL database may be used to store the data related to access control.
It's possible to store access rights (roles, permissions) in a custom structure,
either as part of the main database (properly restricted), or in a separate storage.
