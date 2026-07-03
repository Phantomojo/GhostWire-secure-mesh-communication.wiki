# Architecture

GhostWire is a decentralized P2P anonymous mesh network built in Rust. This page covers the system design, core components, and the four-layer AI routing system.

---

## System Overview

```
┌─────────────┐     encrypted      ┌─────────────┐
│   Node A    │ ◄────────────────► │   Node B    │
│ 100.88.x.x  │   XChaCha20-Poly   │ 100.105.x.x │
│  Ed25519    │                    │  Ed25519    │
└─────────────┘                    └─────────────┘
      ▲                                  ▲
      │          libp2p mesh             │
      └──────── GossipSub + Kademlia ────┘
```

### Design Principles

1. **Zero Trust** — No central authority, no servers, no cloud dependencies
2. **Security First** — Encryption by default, forward secrecy, anomaly detection
3. **Modularity** — Pluggable transports, adapters, and AI components
4. **Offline-First** — Works entirely without internet connectivity

---

## Core Components

### `Core` Struct (`src/core/mod.rs`)

The central nervous system of GhostWire:

| Component | Module | Purpose |
|-----------|--------|---------|
| **Identity** | `core/identity/` | Ed25519/X25519 keypair management |
| **Encryption** | `core/encryption.rs` | XChaCha20-Poly1305 engine |
| **Security Manager** | `core/security_v2.rs` | Threat detection, rate limiting, audit logging |
| **Transport Registry** | `core/transport.rs` | Pluggable transport (TCP, libp2p mesh, etc.) |
| **Peer Health** | `core/peer_health.rs` | Ping/pong, RTT tracking, liveness detection |
| **AI Routing** | `core/ai/` | ML-based routing classifier |
| **DTN** | `core/dtn/` | Delay-tolerant networking (PRoPHET epidemic routing) |
| **Wire Protocol** | `core/wire_protocol.rs` | Binary frame encoding/decoding |
| **Channels** | `core/channels/` | Persistent + ephemeral messaging channels |
| **Reputation** | `core/reputation.rs` | Trust scoring for peers |

---

## Thirteen-Layer Architecture

| # | Layer | Purpose |
|---|-------|---------|
| 1 | **Wire Protocol** | Binary frame encoding, frame kinds (Data, ACK, Ping, Pong, etc.) |
| 2 | **Encryption** | XChaCha20-Poly1305, key exchange, forward secrecy |
| 3 | **Identity** | Ed25519 signing, X25519 key exchange, ML-KEM post-quantum |
| 4 | **Transport** | Stealth TCP, libp2p mesh (GossipSub + Kademlia) |
| 5 | **Mesh Networking** | Peer discovery (mDNS + DHT), topology, routing |
| 6 | **Message Delivery** | ACKs/NACKs, reliability, deduplication |
| 7 | **Health Monitoring** | Ping/pong, RTT tracking, liveness detection |
| 8 | **DTN** | Delay-tolerant networking, epidemic routing |
| 9 | **AI Routing** | LightGBM classifier + PRoPHET fallback |
| 10 | **Anomaly Detection** | Isolation Forest on network traffic |
| 11 | **Security** | Rate limiting, audit logging, threat response |
| 12 | **API** | Axum web server, JWT auth, REST endpoints |
| 13 | **UI** | TUI (Ratatui) + Web UI |

---

## Four-Layer AI Routing System

```
Layer 1  Fast Path        LightGBM/ONNX      <1ms       every routing decision
Layer 2  Analytical       Gemma 4 (Ollama)   ~15s       every 30 seconds
Layer 3  Graph Opt.       GNN (PyTorch)      offline    every 5 minutes
Layer 4  Fallback         PRoPHET formula    <1ms       always available
```

**Layer 4 (PRoPHET)** is implemented in `src/core/dtn/epidemic.rs`. Do NOT reimplement it.

---

## Health Monitoring

Peer health is tracked via **ping/pong** messages:

- **Ping interval**: 2 seconds
- **Peer timeout**: 30 seconds
- **RTT samples**: Rolling window of 60 samples
- **Liveness**: `is_alive = pings_sent > 0 AND (now - last_seen) < timeout`

The `PeerHealthTracker` provides:
- `record_ping()` / `record_pong()` — update metrics
- `get_peer_health()` — per-peer RTT, uptime, alive status
- `check_all_liveness()` — bulk liveness check

---

## Message Flow

```
1. User sends message via TUI/API
2. Message encoded as Frame (wire_protocol.rs)
3. Encrypted with XChaCha20-Poly1305 (encryption.rs)
4. Published to gossipsub topic
5. Receiving node decrypts + validates
6. ACK sent back to sender
7. Delivery confirmed
```

---

## Key File Paths

```
src/core/mod.rs              — Core struct, module declarations
src/core/encryption.rs       — XChaCha20-Poly1305 + X25519 DH
src/core/wire_protocol.rs    — Binary frame encoding
src/core/peer_health.rs      — Health monitoring
src/core/ai/mod.rs           — AI module
src/core/dtn/epidemic.rs     — PRoPHET formula
src/core/reputation.rs       — Trust scoring
src/mesh.rs                  — MeshTransport + MeshDriver
```

---

## Technology Stack

| Component | Technology |
|-----------|------------|
| Language | Rust (edition 2021) |
| Async runtime | Tokio |
| Mesh networking | libp2p (GossipSub + Kademlia) |
| Encryption | XChaCha20-Poly1305 (chacha20poly1305) |
| Key exchange | Ed25519 + X25519 (ed25519-dalek + x25519-dalek) |
| Post-quantum | ML-KEM (pqcrypto-mlkem) |
| Web API | Axum |
| TUI | Ratatui |
| Storage | sled (embedded DB) |
| Logging | tracing |

*Last updated: July 2026*
