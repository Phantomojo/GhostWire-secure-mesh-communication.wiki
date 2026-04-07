# Protocol Adapters

GhostWire can bridge to other mesh communication protocols through protocol adapters. This enables interoperability with existing mesh networks.

---

## Overview

Protocol adapters translate between GhostWire's native protocol and external protocols, enabling:

- **Cross-protocol messaging** — GhostWire users can message users on other networks
- **Resource sharing** — Leverage existing infrastructure (Meshtastic LoRa, Matrix servers)
- **Gradual migration** — Communities can adopt GhostWire incrementally

---

## Supported Adapters

### Matrix Bridge

**Status:** 📋 Planned

Bridge to [Matrix](https://matrix.org/) federated messaging.

**Planned Features:**
- GhostWire → Matrix room messaging
- Matrix user → GhostWire peer messaging
- Encrypted room support (Megolm)
- Presence and typing indicators

**Implementation:**
- Uses `ruma` crate for Matrix protocol
- Connects to Matrix homeserver as a bot
- Maps GhostWire peer IDs to Matrix user IDs

---

### Meshtastic Bridge

**Status:** 📋 Planned

Bridge to [Meshtastic](https://meshtastic.org/) LoRa mesh networks.

**Planned Features:**
- GhostWire → Meshtastic text messages
- Position sharing with Meshtastic nodes
- Telemetry data ingestion
- Channel-based routing

**Implementation:**
- Reference implementation in `src/core/reticulum.rs`
- MQTT or HTTP connection to Meshtastic gateway
- Maps Meshtastic node IDs to GhostWire peer IDs

---

### Briar Adapter

**Status:** 📋 Planned

Adapter inspired by [Briar](https://briarproject.org/)'s contact-based messaging.

**Planned Features:**
- Briar-compatible contact handshake
- Offline message queuing
- Group messaging compatibility
- Tor transport support

**Implementation:**
- Compatible wire protocol subset
- Tor integration for anonymity
- Contact-based trust model

---

## Adapter Architecture

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│   GhostWire  │     │   Adapter    │     │  External    │
│    Core      │◄───►│   Layer      │◄───►│  Protocol    │
└──────────────┘     └──────────────┘     └──────────────┘
                           │
                    ┌──────┴──────┐
                    │  Protocol   │
                    │  Translator │
                    └─────────────┘
```

### Message Flow

1. **GhostWire Core** sends message to adapter
2. **Adapter** translates to external protocol format
3. **External Protocol** delivers to recipient
4. **Reply** follows reverse path back to GhostWire

---

## Configuration

Adapters are configured in `config.toml`:

```toml
[features]
matrix_bridge = false
meshtastic_bridge = false

[matrix]
homeserver_url = "https://matrix.org"
bot_username = "ghostwire_bridge"
bot_password = "..."

[meshtastic]
gateway_url = "http://192.168.1.100:8080"
channel = "LongFast"
```

---

## Writing a Custom Adapter

GhostWire's adapter system is pluggable. To write a new adapter:

1. Implement the `Transport` trait
2. Register with the `TransportRegistry`
3. Configure in `config.toml`

```rust
pub trait Transport {
    fn name(&self) -> &str;
    fn connect(&mut self, addr: &str) -> Result<()>;
    fn send(&mut self, message: &Message) -> Result<()>;
    fn receive(&mut self) -> Result<Option<Message>>;
    fn disconnect(&mut self) -> Result<()>;
}
```

---

*Last updated: April 2026*
