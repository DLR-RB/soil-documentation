# Security

## Component Authentication

- Provided by the transport layer.
- Could also be implemented over `SOIL` communication (write nonces/signatures to specific paths on connect)

## Message authentication

- Handled on the transport layer
- `SOIL` defines no format for it, the [message encodings](Encodings/Readme.md) contain no signatures or authentication codes
- Storage of keys and other data may be based on `SOIL`

## Access control

Can be handled by `SOIL`, see the [access control documentation](Access%20control.md).
Note that the data tree must be restricted appropriately if authentication information is also stored there.

## Denial of service

There are currently no dedicated provisions to mitigate denial-of-service attacks on SOIL components.
Suitable logic may be implemented for clients, which should not change the general principles of operation.

## Timing attacks

Timing attacks can be used to infer system state via repeated requests measuring differences in response times.
The main mantra of [SOIL access control](Access%20control.md) is "Restricted areas should be invisible to the client".
Depending on how this is implemented, clients that perform timing analysis may infer additional information about restricted information, e.g. the existence of additional paths.
This may be due to tree traversal and lookups that take longer for existing paths.
Susceptability to these attacks is implementation-dependent.

## Security vulnerabilities

As with any software (concept), there may be security flaws present in both the concept, as well as specific implementations.
`SOIL` aims to minimize these issues by:
- being as simple as possible
- never treating data as code
- performing strict validations on inputs
- providing good documentation to minimize implementation errors

## Input validation

Received messages are untrusted input, and decoders should reject invalid data instead of attempting to interpret it.
It is recommended that implementations:
- reject unknown message types and value types
- reject data following the end of an encoded message or value
- limit the nesting depth of trees, lists and maps, to prevent stack overflows
- check element counts and lengths against the remaining data before allocating memory
- reject non-finite timestamps
- limit the size of messages and frames, see [framing](Framing.md)
