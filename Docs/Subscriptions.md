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

## Responses to subscription requests

Components currently don't respond to subscription messages.
Data messages are only sent when new data arrives.

The current values at the time of the subscription will not be transmitted automatically, but can be requested separately (note that exclusions are not considered when requesting trees).
