# Security & Privacy

GhostWire is built with security and privacy as core design principles. This page details the security architecture, cryptographic implementations, and best practices.

---

## Encryption

### XChaCha20-Poly1305

All messages are encrypted using **XChaCha20-Poly1305**, an authenticated encryption with associated data (AEAD) cipher.

| Property | Detail |
|----------|--------|
| **Algorithm** | XChaCha20-Poly1305 |
| **Key Size** | 256 bits |
| **Nonce Size** | 192 bits (24 bytes) — extended nonce space vs ChaCha20 |
| **Authentication** | Poly1305 MAC (128-bit tag) |
| **Security Level** | 128-bit (conservative estimate) |

### Why XChaCha20 over AES-GCM?

- **No hardware dependency** — Works on any CPU (no AES-NI required)
- **Extended nonce** — 192-bit vs 96-bit, eliminating nonce reuse risk
- **Constant-time** — Resistant to timing side-channel attacks
- **Simpler implementation** — Fewer failure modes than AES-GCM

---

## Key Management

### Identity Keypairs

Each GhostWire node generates two keypairs on first run:

| Keypair | Algorithm | Purpose |
|---------|-----------|---------|
| **Signing** | Ed25519 | Message authentication, peer identity |
| **Encryption** | X25519 | Key exchange, session encryption |

### Key Exchange

1. **Discovery** — Nodes discover each other via mDNS, DHT, or manual bootstrap
2. **Handshake** — X25519 ECDH establishes a shared secret
3. **Verification** — Ed25519 signatures verify peer identity
4. **Session** — Derived session key used for XChaCha20-Poly1305 encryption

### Forward Secrecy

GhostWire implements a **symmetric ratchet** for forward secrecy:

- Each message advances the chain key
- Previous message keys cannot be derived from current state
- Chain key aliasing prevents replay attacks

### Key Rotation

- Automatic rotation configurable via `key_rotation_interval_days` in config
- Manual rotation via CLI command
- Old keys are securely wiped from memory

---

## Recovery

### Shamir Secret Sharing

Node identity keys can be recovered using **Shamir Secret Sharing**:

1. **Split** — The full identity keypair is split into N shares
2. **Distribute** — Shares are encrypted and stored with guardians (or DHT)
3. **Recover** — Any threshold (T of N) shares can reconstruct the keypair

```rust
// Example: 5 shares, threshold 3
SetupRecoveryRequest {
    recovery_password: "your-strong-password".to_string(),
    total_shares: 5,
    threshold: 3,
    guardians: vec![guardian1, guardian2, guardian3, guardian4, guardian5],
}
```

### Security Properties

- Secret is derived from the **private** key (not public)
- Each share is encrypted with the user's recovery password (XChaCha20-Poly1305)
- Shares cannot be used to derive the private key without the threshold
- One-way: reconstruction requires T shares, fewer reveals nothing

---

## Threat Detection

### Isolation Forest Anomaly Detection

GhostWire includes a trained **Isolation Forest** model for unsupervised anomaly detection:

| Property | Value |
|----------|-------|
| **Model** | Isolation Forest (200 trees) |
| **Domain** | Mesh networking behavior |
| **ROC-AUC** | 0.918 |
| **Latency** | ~13ms per inference |
| **Model File** | `models/mesh_anomaly_detector.json` (4.4 MB) |

### What It Detects

- Unusual connection patterns (rapid connect/disconnect)
- Abnormal message volumes
- Suspicious peer behavior
- Network topology anomalies

### Response

When an anomaly is detected:

1. **Score** — Anomaly score calculated (0.0–1.0)
2. **Log** — Event logged via `tracing` with audit trail
3. **Alert** — Optional notification to user
4. **Action** — Configurable: log only, rate limit, or block

---

## Rate Limiting

### Connection Rate Limiting

- Per-IP connection limits with exponential backoff
- Configurable via `max_connections_per_ip` in config
- Protects against DDoS and brute force attacks

### Message Rate Limiting

- Per-peer message rate limits
- Prevents spam and resource exhaustion
- Integrated with the Security Manager

---

## Audit Logging

All security events are logged using the `tracing` crate:

```rust
tracing::info!(event = "peer_connected", peer_id = %id);
tracing::warn!(event = "anomaly_detected", score = %score);
tracing::error!(event = "authentication_failed", peer_id = %id);
```

### Log Levels

| Level | Events |
|-------|--------|
| `INFO` | Normal operations (connections, messages) |
| `WARN` | Suspicious activity (rate limits, anomalies) |
| `ERROR` | Security failures (auth failures, crypto errors) |

---

## Threat Model

### Adversaries

| Adversary | Capability | Mitigation |
|-----------|-----------|------------|
| **Eavesdropper** | Passive network monitoring | XChaCha20-Poly1305 encryption |
| **Active Attacker** | Message injection/modification | Poly1305 authentication tags |
| **Sybil Attacker** | Multiple fake identities | Trust-on-first-use reputation |
| **Censor** | Traffic blocking | Stealth TCP obfuscation |
| **Malicious Insider** | Compromised peer | Anomaly detection, rate limiting |

### Goals

1. **Confidentiality** — Messages readable only by intended recipient
2. **Integrity** — Messages cannot be modified in transit
3. **Availability** — Network remains operational under attack
4. **Anonymity** — Peer identities protected from observers

---

## Best Practices

### For Users

1. **Use strong recovery passwords** — Your Shamir recovery password protects your identity
2. **Keep software updated** — Always use the latest release
3. **Rotate keys regularly** — Configure automatic rotation or rotate manually
4. **Monitor peer list** — Unexpected peers may indicate compromise
5. **Report vulnerabilities** — Email mirungu015@proton.me (encrypted email preferred)

### For Developers

1. **Never use `unwrap()` in production paths** — Use `anyhow::Result` or domain-specific errors
2. **Never log secrets** — Use `tracing` macros, never `println!` for sensitive data
3. **No `unsafe` without justification** — Every `unsafe` block needs a comment
4. **Feature flags for optional components** — Never hard-require Ollama at startup
5. **Run `cargo clippy` before shipping** — `cargo clippy -- -D warnings`

---

## Security Contacts

| Channel | Contact |
|---------|---------|
| **Email** | mirungu015@proton.me (encrypted preferred) |
| **GitHub** | [Security Advisories](https://github.com/Phantomojo/GhostWire-secure-mesh-communication/security/advisories) |
| **Dependabot** | [Security Alerts](https://github.com/Phantomojo/GhostWire-secure-mesh-communication/security/dependabot) |

---

*Last updated: April 2026*
