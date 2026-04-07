# Transport

GhostWire supports multiple networking transports for connectivity in diverse environments. This page covers the transport architecture and implementation details.

---

## Transport Architecture

GhostWire uses a **pluggable transport** system. Each transport implements a common interface, allowing the core to switch between them seamlessly.

```
┌─────────────────────────────────────────┐
│              Core / Mesh                │
├─────────────────────────────────────────┤
│          Transport Registry             │
├──────────┬──────────┬─────────┬─────────┤
│  Stealth │  libp2p  │  BLE    │  LoRa   │
│   TCP    │  Mesh    │ (plan)  │ (plan)  │
├──────────┴──────────┴─────────┴─────────┤
│            OS Network Stack             │
└─────────────────────────────────────────┘
```

---

## Stealth TCP Transport

**Status:** ✅ Working

The default transport for internet-connected nodes. Implements a custom handshake protocol with traffic obfuscation.

### Features

- **Stealth Handshake** — Custom protocol that evades deep packet inspection
- **Connection Obfuscation** — Traffic pattern randomization and timing jitter
- **Rate Limiting** — Per-IP connection limits with exponential backoff
- **Threat Scoring** — Real-time threat assessment for incoming connections

### Implementation

```rust
// src/core/stealth_tcp.rs
pub struct StealthTransport {
    listener: TcpListener,
    obfuscation: TrafficObfuscator,
    rate_limiter: RateLimiter,
    threat_scorer: ThreatScorer,
}
```

### Wire Protocol

1. **SYN** — Client sends obfuscated handshake
2. **SYN-ACK** — Server responds with challenge
3. **ACK** — Client proves identity via Ed25519 signature
4. **Key Exchange** — X25519 ECDH establishes session key
5. **Encrypted Channel** — All subsequent traffic uses XChaCha20-Poly1305

---

## libp2p Mesh Transport

**Status:** ✅ Working

The primary mesh networking transport. Uses libp2p's GossipSub for pub/sub messaging and Kademlia for peer discovery.

### Components

| Component | Protocol | Purpose |
|-----------|----------|---------|
| **GossipSub** | libp2p gossipsub | Pub/sub message propagation |
| **Kademlia** | libp2p kad DHT | Peer discovery and content routing |
| **mDNS** | libp2p mdns | Local network peer discovery |
| **Identify** | libp2p identify | Peer capability negotiation |

### Configuration

```toml
[network]
mesh_enabled = true
mesh_port = 4001
max_peers = 50
connection_timeout_secs = 30
```

### Starting with Mesh

```bash
cargo run --release -- --mesh-port 4001
```

### Bootstrap

Nodes can bootstrap into the network via:

1. **Seed Nodes** — Pre-configured bootstrap peer addresses
2. **mDNS** — Automatic local network discovery
3. **DHT** — Kademlia peer lookup
4. **Peer Exchange** — Connected peers share their peer lists

```bash
# Manual bootstrap
cargo run --release -- --bootstrap /ip4/10.0.0.1/tcp/4001/p2p/PEER_ID

# Tailscale bootstrap
TAILSCALE=1 cargo run -- --tailscale-bootstrap 100.64.1.5/PEER_ID
```

---

## Bluetooth Transport

**Status:** 📋 Planned

BLE transport for proximity-based networking. Will enable:

- **Proximity Discovery** — Discover nearby nodes via BLE advertisements
- **Low Power** — Minimal energy consumption for always-on discovery
- **Offline Messaging** — Message exchange when in BLE range

### Planned Implementation

- Use `btleplug` crate for BLE communication
- GATT service for GhostWire protocol
- Automatic fallback to other transports when BLE unavailable

---

## LoRa / Reticulum Transport

**Status:** 📋 Planned

Long-range radio transport for extreme environments. Based on the [Reticulum Network Stack](https://reticulum.network/).

### Use Cases

- **Disaster Response** — Communication when all infrastructure is down
- **Rural Communities** — Long-range connectivity without internet
- **IoT Integration** — Bridge to Meshtastic devices

### Planned Implementation

- Reference implementation in `src/core/reticulum.rs`
- Store-and-forward for message delivery
- Resource-aware bandwidth management

---

## Transport Selection

GhostWire automatically selects the best available transport:

1. **libp2p Mesh** — Preferred when mesh port is enabled
2. **Stealth TCP** — Fallback for internet connectivity
3. **Bluetooth** — When in proximity (planned)
4. **LoRa** — For long-range radio (planned)

### Manual Override

```bash
# Force specific transport
cargo run --release -- --transport tcp
cargo run --release -- --transport mesh
```

---

## Traffic Armor

Traffic obfuscation layer that makes GhostWire traffic indistinguishable from random noise:

- **Packet Padding** — All packets padded to random lengths
- **Timing Randomization** — Jitter added to message timing
- **Cover Traffic** — Optional dummy traffic generation
- **Protocol Mimicry** — Traffic shaped to resemble common protocols

---

*Last updated: April 2026*
