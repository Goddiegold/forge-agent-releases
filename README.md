# Forge Agent Releases

Official binary releases for **Forge Agent**, the lightweight Linux agent that enrolls your server with the Forge control plane and sends heartbeats.

## Requirements

- Linux on **AMD64** (`x86_64`) or **ARM64** (`aarch64`)
- **systemd** (install script uses `systemctl`)
- Root or `sudo` for install
- Outbound network access from the host to your Forge **control plane** gRPC address (`host:port`)

## Supported architectures

| Asset | Architecture |
|--------|----------------|
| `forge-agent-linux-amd64` | x86_64 |
| `forge-agent-linux-arm64` | aarch64 |

Each [release](https://github.com/Goddiegold/forge-agent-releases/releases) publishes:

- **`forge-agent-VERSION-linux-bundle.tar.gz`** — recommended install (binaries, install/uninstall scripts, systemd unit)
- Standalone **`forge-agent-linux-amd64`** / **`forge-agent-linux-arm64`**
- **`SHA256SUMS`** for integrity checks

## Get an enrollment token

In the Forge web app: register a server (or open a pending server → **Agent** tab → **Get enrollment token** / **Regenerate**). Copy the one-time token before it expires. The UI also shows a full install command you can paste on the server.

## Install (recommended — bundle)

Replace `VERSION` with a release tag (e.g. `v0.1.6`):

```bash
curl -fsSL "https://github.com/Goddiegold/forge-agent-releases/releases/download/VERSION/forge-agent-VERSION-linux-bundle.tar.gz" \
  | tar -xzf - -C /tmp && \
sudo /tmp/forge-agent-VERSION-linux-bundle/scripts/install-forge-agent.sh \
  --control-plane-address "CONTROL_PLANE_HOST:PORT" \
  --enrollment-token "TOKEN_FROM_FORGE_UI"
```

The script selects the binary for your CPU, installs `/usr/local/bin/forge-agent`, writes **`/etc/forge-agent.env`**, enables **`forge-agent.service`**, and starts the agent.

### Manual install (extracted bundle)

```bash
tar -xzf forge-agent-VERSION-linux-bundle.tar.gz
cd forge-agent-VERSION-linux-bundle
sudo ./scripts/install-forge-agent.sh \
  --control-plane-address "HOST:PORT" \
  --enrollment-token "TOKEN_FROM_FORGE_UI"
```

### Configuration

After install, settings live in **`/etc/forge-agent.env`** (typically `FORGE_CONTROL_PLANE_ADDRESS` and enrollment credentials for first enroll). Example layout is included in the bundle as `packaging/forge-agent.env.example`.

## Verify downloads

```bash
sha256sum -c SHA256SUMS
```

Run from the directory where you downloaded the release assets (or use the `SHA256SUMS` inside the bundle for the bundled binaries).

## Operations

```bash
sudo systemctl status forge-agent
journalctl -u forge-agent -f
```

## Uninstall

From an extracted bundle:

```bash
sudo ./scripts/uninstall-forge-agent.sh        # remove service and binary
sudo ./scripts/uninstall-forge-agent.sh --purge  # also remove env and identity under /var/lib/forge
```

## Source

Forge Agent source is maintained in a separate private repository. This repo only hosts release artifacts.