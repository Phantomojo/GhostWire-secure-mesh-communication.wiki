# FAQ

Frequently asked questions about GhostWire.

---

## General

### What is GhostWire?

GhostWire is a **peer-to-peer encrypted mesh network** built in Rust. It enables direct, serverless communication between nodes — no central servers, no cloud, no accounts required.

### Is this production-ready?

GhostWire is in **active development**. Core networking, encryption, and the TUI are working and tested with cross-machine communication. AI routing and some protocol adapters are still being developed.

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
- Rust 1.70+ (for building from source)
- No external services required at runtime

**Optional (for AI features):**
- Ollama running at `localhost:11434` with `gemma4:e2b`
- Python 3.14 with PyTorch, LightGBM (for training models)

### Does it work offline?

**Yes.** GhostWire is designed to work entirely without internet. Nodes communicate directly over local network (WiFi, Ethernet) or via mesh protocols (LoRa, Bluetooth — planned).

### What encryption does it use?

- **XChaCha20-Poly1305** for message encryption (AEAD)
- **X25519** for key exchange (ECDH)
- **Ed25519** for identity signing
- **Symmetric ratchet** for forward secrecy

### How does peer discovery work?

Three mechanisms:
1. **mDNS** — Automatic local network discovery
2. **Kademlia DHT** — Distributed hash table lookup
3. **Peer Exchange** — Connected peers share their peer lists
4. **Manual Bootstrap** — Specify a peer address to connect to

---

## Usage

### How do I start GhostWire?

```bash
cd ghostwire
cargo run --release
```

The node starts on `http://127.0.0.1:8080`.

### How do I use the TUI?

```bash
cargo run --release -- tui
```

Press `Tab` to switch tabs, `i` to compose messages, `q` to quit.

### How do I connect to another node?

```bash
cargo run --release -- --mesh-port 4001 --bootstrap /ip4/NODE_IP/tcp/4001/p2p/NODE_PEER_ID
```

### How do I send a message?

Via the TUI (press `i` to compose) or via the API:

```bash
curl -X POST http://127.0.0.1:8080/api/v2/messages \
  -H "Content-Type: application/json" \
  -d '{"to": "peer_id", "message": "Hello mesh!"}'
```

---

## AI & ML

### What AI features does GhostWire have?

A **four-layer AI routing system**:

| Layer | Model | Purpose |
|-------|-------|---------|
| L1 | LightGBM ONNX | Fast routing decisions (<1ms) |
| L1b | Isolation Forest | Anomaly detection (~13ms) |
| L2 | Gemma 4 (Ollama) | Mesh analysis (~15s) |
| L3 | GNN (PyTorch) | Graph optimization (training) |
| L4 | PRoPHET | Fallback routing (<1ms) |

### Do I need Ollama to run GhostWire?

**No.** Ollama is optional for the L2 Gemma 4 analysis layer. GhostWire works fully without it — L1, L1b, and L4 routing are always available.

### How do I retrain the ML models?

```bash
# Retrain L1 LightGBM
python3 scripts/train_l1_guifisants.py

# Retrain L1b Isolation Forest
python3 scripts/train_mesh_anomaly_detector.py

# Retrain L3 GNN
python3 scripts/train_l3_guifisants.py
```

---

## Development

### How do I contribute?

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Run `cargo clippy -- -D warnings`
5. Run `cargo test`
6. Submit a pull request

See [Contributing](Contributing) for details.

### What's the build time?

- **First build:** ~2-3 minutes (full compilation)
- **Incremental build:** ~30 seconds (changed files only)
- **Release build:** Slower (disables incremental for optimization)

### How do I run tests?

```bash
cargo test 2>&1 | tail -30
```

### How do I lint?

```bash
cargo clippy -- -D warnings
```

---

## Licensing

### What license is GhostWire under?

**Dual-licensed:**
- **AGPL-3.0-or-later** — Free for personal, research, education, open source
- **Commercial License** — For proprietary products, SaaS, closed-source

### Which license do I need?

| Use Case | License |
|----------|---------|
| Personal projects | AGPL-3.0 (free) |
| University research | AGPL-3.0 (free) |
| Open source projects | AGPL-3.0 (free) |
| Proprietary products | Commercial |
| SaaS without source disclosure | Commercial |

### Commercial inquiries

Email: mirungu015@proton.me

---

## Security

### Is GhostWire secure?

GhostWire is built with security as a core principle:
- XChaCha20-Poly1305 encryption (AEAD)
- Forward secrecy via symmetric ratchet
- Anomaly detection via Isolation Forest
- Rate limiting and audit logging

However, **no system is perfectly secure**. Always use the latest version and report vulnerabilities to mirungu015@proton.me.

### How do I report a vulnerability?

Email **mirungu015@proton.me** (encrypted email preferred) or use [GitHub Security Advisories](https://github.com/Phantomojo/GhostWire-secure-mesh-communication/security/advisories).

### Has GhostWire been audited?

Internal audits have been performed. See [docs/SECURITY_AUDIT_REPORT_2026.md](https://github.com/Phantomojo/GhostWire-secure-mesh-communication/blob/main/docs/SECURITY_AUDIT_REPORT_2026.md) for details. Independent third-party audit is planned.

---

## Misc

### Why "GhostWire"?

The name reflects the project's goal: communication that works like a ghost — invisible, resilient, and able to pass through barriers that block normal communication.

### Where is the team based?

**Nairobi, Kenya** — Open University of Kenya

### What's the "First Ping"?

On **April 5, 2026 at 22:50:37 UTC**, GhostWire achieved its first cross-machine mesh communication. A message traveled from one computer to another through the mesh network — no central server, no internet, just pure P2P. This is GhostWire's equivalent of ARPANET's "LO" (October 29, 1969).

---

*Last updated: April 2026*
