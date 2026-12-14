#  Subscriptions

The concept of requesting data of interest from components can be described as "hierarchical subscriptions with scoped exclusions".
Components in the network can subscribe to paths in order to receive updates when the data changes.
Additionally, clients can unsubscribe from paths, to exclude specific updates from existing subscriptions.
It's also possible to remove subscription rules.
With this mechanism, components can build complex include/exclude rules to manage the updates they want to receive.

 > For brevity, all paths in this document are abbreviated using `.`, e.g. `a.b` represents the path `["a", "b"]`.

## Creating subscriptions

Subscriptions are created by sending an `inclusion` or `exclusion` request to a component.

### Inclusions

Components can request to include sub-trees of the data, based on the paths.
An inclusion of the path `a.b` will provide the component with updates to this path, as well as all paths contained within `a.b`, like `a.b.c`, or `a.b.e.f`.
A subscriber will not receive updates outside of the inclusion, e.g. for `a`, `a.c`, or `a.c.b`.

Subscriptions are opt-in:
Paths without a matching inclusion are not part of the subscription, and an empty subscription (without any rules) includes nothing.
A component therefore receives no updates until it sends an inclusion.

### Exclusions

Conversely, exclusions specify which paths to ignore for the subscription.
The mechanism works similar to inclusions.
If a component includes `a`, but excludes `a.b`, then it will receive updates for `a`, and `a.c`, but not for `a.b` or `a.b.c`.

## Rule deletion

It's possible to delete subscription rules that are no longer needed, by sending a `clear` request.
A rule deletion request removes all inclusion and exclusion rules of the specified path, and of the paths up to `depth` levels below it.
If no depth is specified, then the rules of the whole sub-tree are removed.
The depth of the individual rules has no effect: Clearing `a` with `depth = 0` removes every rule for `a`, including those with a depth of `2` or without a depth, but keeps all rules for `a.b`.

### Subscription depth

It's possible to specify a `depth` for inclusions and exclusions, which will limit the number of path components below the specified path that are considered.
A component including `a` with `depth = 1` will receive updates to `a`, `a.b`, and `a.c`, but not for `a.b.c`.
A depth of `0` will only target the exact path, but no sub-elements of it.
If no depth is specified, then the whole sub-tree of the path will be considered.
The same rule applies for exclusions.
For [rule deletion](#rule-deletion), the depth selects the paths whose rules are removed.

### Composing subscriptions

Combining subscriptions and exclusions allows the creation of complex requests tailored to the needs of the component, while minimizing data transfer and processing.

Inclusions and exclusions can be combined according to some simple rules:
- The path is traversed from bottom to top (evaluating `a.b.c` before `a.b` before `a`)
- Lower-level rules override higher level rules (an exclusion for `a.b` overrides the inclusion of `a`)
- Shallower depths override higher depths (an inclusion of `a.b` with `depth = 1` overrides an exclusion with `depth = 2`, so `a.b.c` is included, but `a.b.c.d` is excluded)
- A rule replaces an earlier rule for the same path and depth (including `a.b` and then excluding `a.b` will exclude it, while excluding and then including it will include it)

> Multiple inclusions and exclusions can exist for the same path (e.g. including to all of `a`, but excluding `a` with `depth = 1`)

An "earlier" rule is one that the component processed earlier.
If the transport layer doesn't preserve the [message order](Messages.md#message-order), then rules sent in quick succession may be applied in a different order than they were sent.

## Lifetime of subscriptions

A subscription belongs to a [connection](Connections.md#lifecycle), and lasts until the connection is closed.
When exactly a connection is closed depends on the transport layer.
A component that connects again starts with an empty subscription, and needs to send its subscription rules again.

## Subscription updates

Subscription updates are [data messages](Messages.md#data-message) without an `id`, which an observable component sends when it receives data that matches the subscription.

- **Content:** Updates contain the data that the observed component received, i.e. usually samples that were not present on the component before.
  A component may also forward samples that it already had, e.g. if the same data is written to it again.
- **Historic data:** Updates may contain historic data, i.e. samples with timestamps older than the current value, e.g. if a component writes data that it recorded earlier.
  The newest sample of an update is therefore not necessarily the current value of the node.
- **Trimmed:** Updates are trimmed to the subscription, so they only contain the samples of included paths.
  They contain no empty nodes, i.e. nodes without samples are only included as parents of nodes with samples.
- **Structure:** The structure of the data (e.g. nodes without samples) is not communicated by subscriptions.
  It can be discovered with [requests](Messages.md#range-intervals-and-limiting) with a `count` of `0`.
- **Responses:** [Responses](Messages.md#responses) to requests (data messages with an `id`) are not subscription updates, and are not forwarded to the receivers of subscriptions.

### Deletions

Deletions are currently not communicated to subscribers.
A subscriber that needs to know about deleted data must request the data again.
This may change in the future.

## Echoes

An observable component sends all matching data to a subscriber, independent of where the data came from.
This creates "echoes" in some setups, which must be considered when designing a system:

- A component that writes data to an observable component, and is also subscribed to the same paths, receives its own data back as a subscription update.
  This also applies to components that [share a storage](Components.md#sharing-a-storage-between-subscribers).
- Two components that forward each other's data can create infinite loops, e.g. two storages that synchronize with each other via subscriptions:
  Each update that one storage receives is written to the other one, which sends it back as an update.

Components should therefore either:

- avoid overlapping subscriptions and writes, e.g. by subscribing only to the paths written by other components, or
- detect and drop data they already have, e.g. by only forwarding samples that are not yet present (since a node holds only [one sample per timestamp](Model.md#unique-timestamps)).

Note that an echo may also be useful, e.g. as feedback that a command was received (see [no acknowledgements](Messages.md#no-acknowledgements)).

## Responses to subscription requests

Components currently don't respond to subscription messages.
Data messages are only sent when new data arrives.

The current values at the time of the subscription will not be transmitted automatically, but can be requested separately (note that exclusions are not considered when requesting trees).
