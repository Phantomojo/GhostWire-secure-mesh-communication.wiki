# Welcome to the GhostWire Wiki

GhostWire is a **peer-to-peer encrypted mesh network** built in Rust. Two nodes discover each other, exchange keys, and send encrypted messages — no central server, no API keys, no accounts.

> **Decentralized encrypted mesh networking. Run it on any machine — no servers, no cloud, no middlemen.**

---

## Quick Start

```bash
git clone https://github.com/Phantomojo/GhostWire-secure-mesh-communication.git
cd GhostWire-secure-mesh-communication/ghostwire
cargo run --release
```

The node starts on `http://127.0.0.1:8080`. Mesh networking activates with `--mesh-port`.

---

## Wiki Sections

| Page | Description |
|------|-------------|
| **[Getting-Started](Getting-Started)** | Installation, first run, and basic usage |
| **[Architecture](Architecture)** | System design, core components, and AI routing |
| **[Transport](Transport)** | Networking transports (TCP, stealth, libp2p) |
| **[Adapters](Adapters)** | Protocol bridges (Matrix, Meshtastic, Briar) |
| **[Security](Security)** | Encryption, identity, threat detection |
| **[FAQ](FAQ)** | Frequently asked questions |
| **[Contributing](Contributing)** | How to contribute to GhostWire |

---

## What Works

| Feature | Status |
|---------|--------|
| P2P mesh networking (libp2p GossipSub + Kademlia) | ✅ Working |
| End-to-end encryption (XChaCha20-Poly1305) | ✅ Working |
| Key exchange (Ed25519 + X25519) | ✅ Working |
| Forward secrecy (symmetric ratchet) | ✅ Working |
| Message delivery ACKs/NACKs | ✅ Working |
| HLC timestamps + message ordering | ✅ Working |
| Peer health monitoring (ping/pong + RTT) | ✅ Working |
| Peer discovery (mDNS + DHT + peer exchange) | ✅ Working |
| Anomaly detection (Isolation Forest) | ✅ Working |
| AI routing (LightGBM + PRoPHET fallback) | ✅ Working |
| Terminal UI (Ratatui) | ✅ Working |
| Web API (Axum + JWT auth) | ✅ Working |
| Stealth TCP transport | ✅ Working |
| Shamir secret recovery | ✅ Working |
| Post-quantum key encapsulation (ML-KEM) | ✅ Working |

---

## Four-Layer AI Routing

```
Layer 1  Fast Path        LightGBM/ONNX      <1ms       every routing decision
Layer 2  Analytical       Gemma 4 (Ollama)   ~15s       every 30 seconds
Layer 3  Graph Opt.       GNN (PyTorch)      offline    every 5 minutes
Layer 4  Fallback         PRoPHET formula    <1ms       always available
```

---

## Security Highlights

- **X25519 small-order point defense** — Rejects weak shared secrets (CVE-2025-62514 pattern)
- **Dependency version floors** — Prevents CVE regression on `cargo update`
- **Post-quantum ML-KEM** — Future-proof key encapsulation
- **Isolation Forest** — Real-time anomaly detection on network traffic

*Last updated: July 2026*
