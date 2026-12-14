# Access control

`SOIL` is capable of simple but powerful access control mechanisms due to the tree structure of the data.

The main philosophy of access restrictions is:

> Restricted areas should be invisible to the client

This means that all functions should behave as if the restricted data is simply not present.
This is true for all read operations, although it can't be fully implemented for write operations.

 > For brevity, paths in this document are abbreviated using `.`, e.g. `a.b` represents the path `["a", "b"]`.

The approach described here is implemented in [soil-security-swift](https://github.com/christophhagen/soil-security-swift).

## Operations

A component decides for each connected component which operations it may perform on which paths.
There are three operations, which are permitted independently of each other:

| Operation | Messages                                                                                                         |
|:----------|:-----------------------------------------------------------------------------------------------------------------|
| `read`    | [Request messages](Messages.md#data-request-message), and all data sent to the component (responses and subscription updates) |
| `write`   | [Data messages](Messages.md#data-message) received from the component                                            |
| `delete`  | [Deletion messages](Messages.md#data-deletion-message) received from the component                               |

Permitting `write` doesn't imply `read` or `delete`, and vice versa.
Data sent to subscribers counts as a `read`.
Subscription messages require no permission, see [subscriptions](#subscriptions).

The connected component is identified by the transport layer, or by an [authentication](Security.md#authentication).
The access control logic can therefore be covered by a single function:

```
isPermitted(component: ComponentId, operation: Operation, path: Path) -> Bool
```

## Policies

The permissions of a component are defined by a policy.
Policies use the same rules as [subscriptions](Subscriptions.md#composing-subscriptions), with an allow rule (like an inclusion) and a deny rule (like an exclusion) for each operation:

- A rule applies to its path, and to all paths up to `depth` levels below it. Without a depth, it covers the full sub-tree.
- The deepest path with an applicable rule decides, so rules on deeper paths override rules on their parents.
- For rules on the same path, the rule with the smaller depth takes precedence.
- A rule replaces the opposite rule with the same path and depth.
- Everything that isn't explicitly allowed is denied.

For example, a policy may contain these rules:

| Rule                                  | Effect                                                         |
|:--------------------------------------|:---------------------------------------------------------------|
| Allow `read` at `sensors`             | All data below `sensors` can be read                           |
| Deny `read` at `sensors.internal`     | ... except for the sub-tree `sensors.internal`                 |
| Allow all operations at `users.alice` | The component has full access to its own sub-tree              |
| Allow `write` at `config` (depth `0`) | Only the node `config` can be written, but not its children    |

Permissions may change while a connection is used, e.g. to revoke access.
A change applies to all operations that are processed afterwards, including the data sent to existing subscriptions.

## Filtering operations

Denied parts of an operation are removed, instead of rejecting the whole operation.
The permitted parts are processed as usual.

The permission of each node is checked individually.
Checking only the `path` of a message is not sufficient:
The permission for a path doesn't imply the permission for the paths below it, and a message can reach any of them through the child nodes of its tree.
The path of a node consists of the `path` of the message, followed by the names of the child nodes leading to it.

### Writes

When a component receives a [data message](Messages.md#data-message), it only stores (or forwards) the samples of the nodes that the sender may `write`.
The samples of all other nodes are discarded.

Since SOIL has no [acknowledgements](Messages.md#no-acknowledgements), the sender is not informed about discarded samples.
Any feedback defined by the application (e.g. an echo of the data) should behave as if all data was saved (in accordance with the main philosophy above).
Note that it's not possible to fully hide the missing write permissions from other components:
They can request the data to check if it was actually stored.
This could only be prevented by saving all illegitimate writes separately, and provide them to the restricted component if needed.
This would be a major effort with an increased attack surface for denial-of-service attacks, so it is not recommended in practice.

### Reads

For a [request](Messages.md#data-request-message), the component only returns the parts of the tree that the requester may `read`:

- Samples are only included for permitted nodes.
- Nodes without permission are kept without samples, if they lead to permitted nodes.
  Otherwise they are removed.
- This also applies to requests without samples (`count = 0`), so that the names of denied nodes aren't revealed.

If no part of the requested tree is permitted, then the response is the same as for a path without data (see [responses](Messages.md#responses)).

The data is filtered before the response is created.
The response therefore only consists of permitted data, and is complete, with a correct `count`.
Filtering the messages after they were created would remove some of them, and the requester would wait for messages that never arrive.

### Deletions

For a [deletion message](Messages.md#data-deletion-message), the component only deletes the data of the nodes that the requester may `delete`.
Unauthorized parts of the deletion are silently skipped, and no failures are reported back to the requesting component.

As with writes, the restriction can't be fully hidden:
If the requesting component has read access to the data that should be deleted, then it can request the data afterwards to check if the deletion was successful.

### Subscriptions

Subscriptions can be made for any path, independent of the access rights of the component.
This allows subscriptions to be established before access is granted, and access can be granted (or revoked) later.
It also simplifies the reasoning about the data to deliver, since components can simply subscribe to the full tree,
and then receive only the data of paths where they have access.

Before sending data to a subscriber, the component removes all parts of the data that the subscriber may not `read`, in the same way as for [reads](#reads).
If nothing remains, then no update is sent.

## Custom access control

The policies above only depend on the path and the operation.
Applications can implement other access models, e.g. rules that depend on:

- the time, e.g. to limit access to certain hours,
- attributes of the authenticated identity, e.g. the expiry of a token,
- the history, e.g. to only allow reading the samples of the last 24 hours.

Such rules are not part of the standard policies.
Custom access controls must still filter all operations as described [above](#filtering-operations), so that the restricted data remains invisible.

## Access data storage

A SOIL database may be used to store the data related to access control.
It's possible to store access rights (roles, permissions) in a custom structure,
either as part of the main database (properly restricted), or in a separate storage.
