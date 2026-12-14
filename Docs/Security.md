# Security

SOIL messages contain no security information, so security is added by the transport layer, or by additional [layers](Connections.md#layers) of a connection.
Authentication, encryption and access control are implemented in [soil-security-swift](https://github.com/christophhagen/soil-security-swift),
which also contains implementation guides with test vectors, so that other implementations can interoperate.
All of them are optional, and work with any transport and encoding.

## Authentication

Components can be authenticated by the transport layer (e.g. with TLS client certificates), or with a handshake of SOIL messages right after a connection is opened.
The handshake is a layer between the encoding and the components:

```
Transport → [Framing] → Encoding → Authentication → Components
```

- Each handshake message is a [data message](Messages.md#data-message) with an empty path, and a set of named fields as child nodes.
- Different methods are available: Tokens, shared keys (both sides prove the knowledge of a key without sending it), and signatures.
- After the method, both sides confirm the result to each other, or reject the connection and close it.
- The result is the identity of the remote component, which can be used for [access control](Access%20control.md).
- Methods and versions are not negotiated: Both sides must be configured with matching methods, which avoids downgrade attacks.

The handshake only authenticates the start of a connection.
The connection should therefore be encrypted, so that it can't be taken over afterwards.
The handshake and the methods are specified in the [authentication guide](https://github.com/christophhagen/soil-security-swift/blob/main/docs/Authentication.md).

## Encryption

Connections can be encrypted by the transport layer (e.g. TLS), or by encrypting the frames of a connection:

```
Transport → [Framing] → Encryption → Encoding → [Authentication] → Components
```

- A short handshake establishes the keys, with an ephemeral key exchange for each connection (forward secrecy).
- The methods authenticate no side (protection against passive eavesdroppers), both sides (shared key), or one or both sides (signatures).
- Each frame is encrypted and authenticated, so that modified, dropped, replayed or reordered frames are detected, and the connection is closed.
- Unlike TLS, the encryption protects the frames end-to-end between the two SOIL components, also through intermediaries that forward the frames.
- Keys are not renewed. A component establishes a new connection to use new keys.

The encryption is specified in the [encryption guide](https://github.com/christophhagen/soil-security-swift/blob/main/docs/Encryption.md), which also compares it to transport encryption.
It's recommended to use TLS where the transport supports it, and to add SOIL encryption if the frames pass through intermediaries that must not read them, or if the transport has no encryption.

## Message authentication

- The [message encodings](Encodings/Readme.md) contain no signatures or authentication codes.
- The integrity of messages is protected by the transport layer, or by the [encryption](#encryption) of the frames.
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
