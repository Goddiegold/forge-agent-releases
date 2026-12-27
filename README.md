# Forge Agent Releases

Official binary releases for **Forge Agent**, the lightweight Linux agent used to connect servers to the Forge deployment platform.

## Supported Architectures

- Linux ARM64 (`aarch64`)
- Linux AMD64 (`x86_64`)

## Downloads

Download the latest binaries and verify their integrity using the accompanying `SHA256SUMS` file.

**Releases:** https://github.com/Goddiegold/forge-agent-releases/releases

## Configuration

Set only:

- `FORGE_CONTROL_PLANE_ADDRESS` — control plane `host:port` (Outray **TCP** endpoint for remote installs; `127.0.0.1:50051` for local dev)
- `FORGE_ENROLLMENT_TOKEN` — one-time token from the Forge UI

TLS is built into the agent; operators provision server certificates on the control plane. See `docs/grpc-remote-mvp.md` in the Forge repository.

## Source

Forge Agent source code is maintained in a separate private repository.