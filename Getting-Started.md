# Getting Started

## Prerequisites

- **Rust 1.80+** — Install via [rustup](https://rustup.rs/)
- **Git** — For cloning the repository
- **Linux/macOS/Windows** — All supported

### Optional (for AI features)

- **Ollama** — Running at `localhost:11434` with `gemma4:e2b` model
- **Python 3.11+** — With PyTorch, LightGBM, torch-geometric (for ML training)

---

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/Phantomojo/GhostWire-secure-mesh-communication.git
cd GhostWire-secure-mesh-communication/ghostwire
```

### 2. Build

```bash
# Debug build (faster, for development)
cargo build

# Release build (optimized, for production)
cargo build --release
```

### 3. Run

```bash
# Start the node (web API on port 8080)
cargo run --release

# Start with mesh networking
cargo run --release -- --mesh-port 4001

# Start the interactive TUI
cargo run --release -- tui
```

---

## First Run

When you start GhostWire for the first time:

1. **Identity Generation** — A new Ed25519/X25519 keypair is created automatically
2. **Web API** — Available at `http://127.0.0.1:8080`
3. **Peer ID** — Your unique peer identifier is displayed in the startup log

### Connecting to Another Node

```bash
# On Node A
cargo run --release -- --mesh-port 4001

# On Node B (replace with Node A's peer ID)
cargo run --release -- --mesh-port 4001 --bootstrap /ip4/NODE_A_IP/tcp/4001/p2p/NODE_A_PEER_ID
```

The nodes will discover each other, exchange keys, and establish an encrypted connection.

---

## Using the TUI

The Terminal UI provides a complete interface:

```bash
cargo run --release -- tui
```

| Tab | Description |
|-----|-------------|
| Dashboard | Network overview, peer count, system health |
| Peers | List of connected peers with health metrics (RTT, uptime) |
| Messages | Message history and compose |
| Settings | Configuration options |

### Keyboard Shortcuts

| Key | Action |
|-----|--------|
| `Tab` | Switch between tabs |
| `i` | Compose new message |
| `Enter` | Send message |
| `q` | Quit |

---

## Configuration

Create `~/.config/ghostwire/config.toml`:

```toml
[server]
host = "127.0.0.1"
port = 8080
web_enabled = true
cli_enabled = true

[network]
mesh_enabled = true
max_peers = 50
connection_timeout_secs = 30

[ai]
routing_enabled = true
ollama_url = "http://localhost:11434"
```

Or use command-line flags:

```bash
cargo run --release -- --api-host 0.0.0.0 --port 9000
```

---

## Verifying Your Setup

### Check Peer Status

```bash
# Via API
curl http://127.0.0.1:8080/api/v2/peers

# Via CLI
cargo run --release -- peers
```

### Check Peer Health

Peer health (RTT, uptime) is tracked automatically via ping/pong:

```bash
curl http://127.0.0.1:8080/api/v2/health
```

### Send a Test Message

```bash
cargo run --release -- cli send --recipient <peer-id> --message "Hello mesh!"
```

---

## Feature Flags

Build with optional features:

```bash
# Minimal build (no AI, no Bluetooth)
cargo build --no-default-features

# Default features (web, cli, mesh, security, stealth, qr)
cargo build

# All features
cargo build --all-features

# Specific features
cargo build --features "matrix,bluetooth"
```

---

## Troubleshooting

### Build Fails

```bash
# Check Rust version
rustc --version  # Should be 1.80+

# Update Rust
rustup update

# Clean and rebuild
cargo clean && cargo build
```

### No Peers Found

- Ensure both nodes are on the same network (or have reachable IPs)
- Check firewall rules for the mesh port (default: 4001)
- Verify the bootstrap peer ID is correct

### Ollama Not Found

- Install Ollama: `curl -fsSL https://ollama.com/install.sh | sh`
- Pull the model: `ollama pull gemma4:e2b`
- Verify: `curl http://localhost:11434/api/tags`

---

## Next Steps

- Read the [Architecture](Architecture) page to understand system design
- Explore the [Security](Security) page for encryption details
- Check the [FAQ](FAQ) for common questions
- Join [Discussions](https://github.com/Phantomojo/GhostWire-secure-mesh-communication/discussions) to connect with the community

*Last updated: July 2026*
