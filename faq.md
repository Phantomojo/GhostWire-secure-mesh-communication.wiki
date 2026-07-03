# FAQ

Frequently asked questions about GhostWire.

---

## General

### What is GhostWire?

GhostWire is a **peer-to-peer encrypted mesh network** built in Rust. It enables direct, serverless communication between nodes — no central servers, no cloud, no accounts required.

### Is this production-ready?

GhostWire is in **active development**. Core networking, encryption, health monitoring, and the TUI are working and tested with cross-machine communication. AI routing and some protocol adapters are still being developed.

### Who is this for?

- **Disaster responders** — Communication when infrastructure fails
- **Rural communities** — Networking without internet access
- **Privacy advocates** — Serverless, encrypted communication
- **Researchers** — Mesh networking and P2P systems study
- **Developers** — Building on decentralized infrastructure

---

## Technical

### What language is GhostWire written in?

**Rust** (edition 2021). The core is a Rust library + binary crate. Python is used for ML training scripts.

### What dependencies does it need?

**Runtime:**
- Rust 1.80+ (for building from source)
- No external services required at runtime

**Optional (for AI features):**
- Ollama running at `localhost:11434` with `gemma4:e2b`

### How does encryption work?

All messages are encrypted with **XChaCha20-Poly1305** — an AEAD cipher with a 192-bit nonce. Key exchange uses **X25519** (Curve25519 Diffie-Hellman). Forward secrecy is achieved via a symmetric ratchet.

See [Security](Security) for details.

### What is the mesh protocol?

GhostWire uses **libp2p** with two protocols:
- **GossipSub** — Message propagation (pub/sub)
- **Kademlia DHT** — Peer discovery and routing

Discovery uses **mDNS** (local network) and **DHT** (WAN).

### How does peer health monitoring work?

Nodes exchange **ping/pong** messages every 2 seconds. RTT is tracked with a rolling window of 60 samples. Peers are marked "unseen" after 30 seconds of no response.

### What is the AI routing system?

A four-layer system:
1. **LightGBM** — Fast ML classifier (<1ms)
2. **Gemma 4** — Analytical reasoning via Ollama
3. **GNN** — Graph neural network (offline)
4. **PRoPHET** — Probabilistic routing (fallback)

Layer 4 (PRoPHET) is always available as a fallback.

---

## Usage

### How do I connect two nodes?

```bash
# Node A
cargo run --release -- --mesh-port 4001

# Node B (bootstrap to Node A)
cargo run --release -- --mesh-port 4002 --bootstrap /ip4/NODE_A_IP/tcp/4001/p2p/NODE_A_PEER_ID
```

### How do I check peer health?

```bash
curl http://127.0.0.1:8080/api/v2/health
```

Returns RTT, uptime, and alive status for each connected peer.

### How do I send a message?

```bash
# Via CLI
cargo run --release -- cli send --recipient <peer-id> --message "Hello!"

# Via API
curl -X POST http://127.0.0.1:8080/api/v2/messages \
  -H "Content-Type: application/json" \
  -d '{"recipient": "<peer-id>", "content": "Hello!"}'
```

### What ports does GhostWire use?

| Port | Purpose |
|------|---------|
| 8080 | Web API (default) |
| 9097 | Daemon |
| 4001+ | Mesh networking (`--mesh-port`) |

---

## Troubleshooting

### Build fails with "Rust version too old"

Install Rust 1.80+:
```bash
rustup update stable
```

### No peers found

- Both nodes must be on the same network (or have routable IPs)
- Check firewall rules for the mesh port
- Verify the bootstrap peer ID is correct

### Ollama connection refused

- Install: `curl -fsSL https://ollama.com/install.sh | sh`
- Start: `ollama serve`
- Pull model: `ollama pull gemma4:e2b`

### Tests hang

Two tests (`test_network_transport_startup_*`) are known to hang due to network transport initialization. These are skipped in CI. Run specific tests with:
```bash
cargo test -- --skip test_network_transport_startup
```

*Last updated: July 2026*
