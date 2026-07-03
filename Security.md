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

### Forward Secrecy

Session keys are derived via a **symmetric ratchet** — compromise of a long-term key does not expose past messages.

### Post-Quantum Key Encapsulation

GhostWire includes **ML-KEM** (Module-Lattice Key Encapsulation) for post-quantum hybrid key exchange. This provides defense against quantum computing attacks on key exchange.

---

## X25519 Small-Order Point Defense

**CVE-2025-62514 pattern**: X25519 Diffie-Hellman can produce all-zero shared secrets when one party uses a small-order point. GhostWire detects and rejects these:

```rust
// After diffie_hellman() in encryption.rs
if shared_secret.iter().all(|&b| b == 0) {
    return Err(anyhow::anyhow!("X25519: weak point detected"));
}
```

This prevents an attacker from forcing a known (zero) session key.

---

## Dependency Security

### Version Floors

Minimum safe versions are pinned in `Cargo.toml` to prevent CVE regression:

| Dependency | Floor | CVE |
|-----------|-------|-----|
| `curve25519-dalek` | `>=4.1.3` | CVE-2024-58262 |
| `aes-gcm` | `>=0.10.3` | CVE-2023-42811 |
| `reqwest` | `>=0.11.23` | CVE-2025-0805 |

### Automated Auditing

- **CI**: `cargo audit` runs on every push and PR
- **Weekly**: `cargo-deny` checks licenses and dependency policy
- **Dependabot**: Weekly PRs for dependency updates

---

## Threat Detection

### Isolation Forest

Real-time anomaly detection on network traffic patterns. Detects:
- Unusual message volumes
- Abnormal peer behavior
- Potential reconnaissance attempts

### Security Manager

Rate limiting, audit logging, and threat response — see `src/core/security_v2.rs`.

---

## Security Best Practices

1. **Always use `--mesh-port`** with a non-default port in production
2. **Enable JWT auth** for the web API (`auth_enabled = true` in config)
3. **Keep dependencies updated** — run `cargo update` regularly
4. **Monitor peer health** — sudden RTT spikes may indicate attack
5. **Use firewall rules** to restrict mesh port access

---

## Reporting Vulnerabilities

See [SECURITY.md](https://github.com/Phantomojo/GhostWire-secure-mesh-communication/blob/main/SECURITY.md) for responsible disclosure policy.

*Last updated: July 2026*
