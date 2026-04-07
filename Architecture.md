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

The central nervous system of GhostWire, containing:

| Component | Module | Purpose |
|-----------|--------|---------|
| **Identity** | `core/identity/` | Ed25519/X25519 keypair management |
| **Encryption** | `core/encryption.rs` | XChaCha20-Poly1305 engine |
| **Security Manager** | `core/security_v2.rs` | Threat detection, rate limiting, audit logging |
| **Transport Registry** | `core/transport.rs` | Pluggable transport (TCP, libp2p mesh, etc.) |
| **Mesh Manager** | `core/mesh.rs` | libp2p GossipSub networking |
| **Message Store** | `core/store.rs` | Encrypted message persistence (sled DB) |
| **Trust Store** | `core/reputation.rs` | Trust-on-first-use reputation system |
| **Persistence Manager** | `core/persistence_manager.rs` | State management |
| **Recovery Shamir** | `core/recovery_shamir.rs` | Secret sharing for key recovery |
| **DTN Store** | `core/dtn/` | Delay-tolerant networking (PRoPHET) |

---

## Four-Layer AI Routing System

```
Layer 1  Fast Path        LightGBM/ONNX      <1ms       every routing decision
Layer 2  Analytical       Gemma 4 (Ollama)   ~15s       every 30 seconds
Layer 3  Graph Opt.       GNN (PyTorch)      offline    every 5 minutes
Layer 4  Fallback         PRoPHET formula    <1ms       always available

Security  Isolation Forest → anomaly score → Gemma 4 threat analysis (if anomaly)
```

### Layer Details

| Layer | Model | Latency | Status | Purpose |
|-------|-------|---------|--------|---------|
| **L1** | LightGBM ONNX | ~91μs | ✅ Production | Fast routing decisions |
| **L1b** | Isolation Forest | ~13ms | ✅ Production | Anomaly detection |
| **L2** | Gemma 4 (Ollama) | ~15s | ✅ Operational | Mesh analysis |
| **L3** | GAT (PyTorch) | ~5min | ⚠️ Training | Graph optimization |
| **L4** | PRoPHET (Rust) | <1ms | ✅ Production | Fallback routing |

### Model Files

| File | Size | Status |
|------|------|--------|
| `models/ghostwire_routing.onnx` | 977 B | ✅ L1 production (2,387 features) |
| `models/mesh_anomaly_detector.json` | 4.4 MB | ✅ L1b mesh-domain (200 trees) |
| `models/guifisants_scaler.json` | 73.7 KB | ✅ StandardScaler params |
| `models/gnn_routing/gnn_routing_best.pt` | 615 KB | ⚠️ Training (54% accuracy) |

---

## Networking Stack

### libp2p Integration

- **GossipSub** — Pub/sub message propagation across the mesh
- **Kademlia DHT** — Distributed hash table for peer discovery and content routing
- **mDNS** — Local network peer discovery
- **Identify** — Peer information exchange and capability negotiation

### Transport Layers

| Transport | Status | Description |
|-----------|--------|-------------|
| **Stealth TCP** | ✅ Working | Custom handshake with traffic obfuscation |
| **libp2p Mesh** | ✅ Working | GossipSub + Kademlia over TCP |
| **Bluetooth** | 📋 Planned | BLE transport for proximity networking |
| **LoRa/Reticulum** | 📋 Planned | Long-range radio communication |
| **WebRTC** | 📋 Planned | Browser-based P2P connectivity |

---

## Security Architecture

### Encryption

- **Algorithm:** XChaCha20-Poly1305 (AEAD)
- **Key Exchange:** X25519 ECDH
- **Signing:** Ed25519
- **Forward Secrecy:** Symmetric ratchet with chain key aliasing

### Identity

- **Keypair:** Ed25519 (signing) + X25519 (encryption)
- **Ephemeral:** Temporary identities for enhanced privacy
- **Recovery:** Shamir Secret Sharing with encrypted shares

### Threat Detection

- **Isolation Forest** — Unsupervised anomaly detection (ROC-AUC 0.918)
- **Rate Limiting** — Per-IP connection limits with exponential backoff
- **Audit Logging** — Comprehensive security event logging via `tracing`

---

## Source Structure

```
src/
├── main.rs                    — CLI entry point, arg parsing, Core init
├── lib.rs                     — Library crate root, module exports
├── config.rs                  — TOML configuration parsing
├── core_wiring.rs             — Core component wiring
├── web.rs                     — Axum web server + routes
├── v2_routes.rs               — API v2 route definitions
├── api_v2_endpoints.rs        — API v2 endpoint handlers
├── api_v2_types.rs            — API v2 request/response types
├── error_catalogue.rs         — GhostWireError enum + ErrorCode
├── timeout_utils.rs           — Timeout utilities
├── genesis_constants.rs       — Cryptographic constants
├── startup.rs                 — Startup sequence
├── cli/                       — CLI command handlers
│   ├── mod.rs
│   └── commands.rs
├── tui.rs                     — Terminal user interface (Ratatui)
├── controllers/               — HTTP request controllers
└── core/                      — Core subsystems (59 modules)
    ├── mod.rs                 — Core struct definition
    ├── ai/                    — AI/ML module (8 files)
    ├── identity/              — Key generation, panic mode, recovery
    ├── identity_pairing/      — Device pairing protocol
    ├── network/               — libp2p networking
    ├── routing/               — Routing algorithms
    ├── dtn/                   — Delay-tolerant networking (PRoPHET)
    ├── db/                    — Database abstractions
    ├── encryption.rs          — XChaCha20-Poly1305 engine
    ├── stealth_tcp.rs         — Stealth TCP transport
    ├── security_v2.rs         — Security manager
    ├── reputation.rs          — Trust scoring (TrustStore)
    ├── mesh.rs                — libp2p mesh manager
    ├── store.rs               — Secure message store
    ├── persistence_manager.rs — State persistence (sled)
    ├── recovery_shamir.rs     — Shamir secret sharing recovery
    └── ...                    — Additional modules
```

---

## Data Flow

```
User Input (TUI/CLI/API)
    ↓
Core::handle_message()
    ↓
Encryption::encrypt()          — XChaCha20-Poly1305
    ↓
AI::route_decision()           — LightGBM → PRoPHET
    ↓
Mesh::send_to_peer()           — GossipSub publish
    ↓
Peer receives → decrypt → store → notify
```

---

## Performance

| Metric | Value |
|--------|-------|
| L1 routing latency | ~91μs |
| L1b anomaly detection | ~13ms |
| Message delivery (local) | ~18ms |
| Feature extraction | 2,387 dimensions |
| Build time (incremental) | ~30s |

---

*Last updated: April 2026*
