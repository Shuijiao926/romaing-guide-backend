# Agent Protocol

## Message Envelope

All helper-to-helper communication should use a shared envelope whether it travels over HTTP, WebSocket, or the message bus.

Fields:

- `messageId`: unique request identifier
- `from`: source helper name
- `to`: destination helper name
- `action`: business operation name
- `payload`: business data
- `timestamp`: unix epoch seconds
- `traceId`: distributed tracing identifier
- `replyTo`: optional callback channel or endpoint
- `metadata`: optional tags such as tenant, locale, or client platform

## Delivery Modes

- Request-response
- Event broadcast
- Streaming chunks

## Versioning Rule

Every protocol-compatible change should preserve backward compatibility. Breaking changes must increment a schema version and coexist during migration.
