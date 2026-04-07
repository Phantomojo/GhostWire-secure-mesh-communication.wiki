# Contributing

We welcome contributions from everyone! Whether you're fixing bugs, adding features, or improving documentation, you're part of the GhostWire community.

---

## Getting Started

### 1. Fork the Repository

Click the **Fork** button on [GitHub](https://github.com/Phantomojo/GhostWire-secure-mesh-communication) to create your own copy.

### 2. Clone Your Fork

```bash
git clone https://github.com/YOUR_USERNAME/GhostWire-secure-mesh-communication.git
cd GhostWire-secure-mesh-communication/ghostwire
```

### 3. Set Up Development Environment

```bash
# Install Rust (if not already installed)
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

# Build the project
cargo build

# Run tests
cargo test

# Lint
cargo clippy -- -D warnings
```

### 4. Create a Feature Branch

```bash
git checkout -b feature/your-feature-name
```

### 5. Make Your Changes

Follow the project's coding conventions:
- Use `anyhow::Result` for errors — never `unwrap()` in production paths
- Use `tracing` macros for logging — never `println!`
- No `unsafe` without explicit justification comment
- Feature flags for optional components

### 6. Test Your Changes

```bash
# Run all tests
cargo test

# Lint
cargo clippy -- -D warnings

# Build release (optional, for performance testing)
cargo build --release
```

### 7. Submit a Pull Request

Push your branch and open a PR against `main`.

---

## Ways to Contribute

### 🐛 Bug Reports

Found a bug? [Create an issue](https://github.com/Phantomojo/GhostWire-secure-mesh-communication/issues) with:
- Steps to reproduce
- Expected behavior
- Actual behavior
- System information (OS, Rust version)

### 💻 Code

- **Fix bugs** — Check the issues list for bugs to fix
- **Add features** — See the Roadmap on the README for planned features
- **Improve performance** — Profile and optimize hot paths
- **Write tests** — Increase test coverage

### 📖 Documentation

- **Improve guides** — Make them clearer and more comprehensive
- **Fix typos** — Every correction helps
- **Add examples** — Code examples help users understand features
- **Translate** — Help make GhostWire accessible globally

### 🎨 Design

- **UI/UX improvements** — TUI and web interface polish
- **Branding** — Logo, icons, visual identity
- **Diagrams** — Architecture and flow diagrams

### 🧪 Testing

- **Network testing** — Test mesh networking in various environments
- **Security testing** — Penetration testing, vulnerability research
- **Cross-platform testing** — Test on different OS/hardware combinations

### 💬 Community

- **Answer questions** — Help others in Discussions
- **Share your use case** — How are you using GhostWire?
- **Spread the word** — Star the repo, share with friends

---

## Coding Conventions

### Errors

```rust
// Good
use anyhow::Result;

fn do_something() -> Result<()> {
    // ...
    Ok(())
}

// Bad — never use unwrap() in production paths
fn do_something() {
    let result = something().unwrap(); // DON'T
}
```

### Logging

```rust
// Good
tracing::info!(event = "peer_connected", peer_id = %id);
tracing::warn!(event = "rate_limit_exceeded", ip = %addr);
tracing::error!(event = "encryption_failed", error = %e);

// Bad — never use println! for logging
println!("peer connected: {}", id); // DON'T
```

### Shared State

```rust
// Multi-reader, single-writer
Arc<RwLock<T>>

// Exclusive access
Arc<Mutex<T>>
```

### Unsafe

```rust
// Only with justification
// SAFETY: This is safe because we verify the pointer is valid
// before dereferencing, and the lifetime is bounded by 'a.
unsafe { *ptr }
```

---

## Commit Messages

Follow conventional commit format:

```
type(scope): description

feat(ai): add GNN routing model training
fix(mesh): resolve gossipsub message loss on rapid send
docs(readme): update screenshots and architecture diagram
chore(deps): bump libp2p from 0.55 to 0.56
```

Types: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`

---

## Pull Request Checklist

- [ ] Code compiles (`cargo build`)
- [ ] Tests pass (`cargo test`)
- [ ] Lint passes (`cargo clippy -- -D warnings`)
- [ ] Commit messages follow convention
- [ ] Documentation updated (if applicable)
- [ ] No `unwrap()` in production paths
- [ ] No `println!` — use `tracing` macros
- [ ] No `unsafe` without justification

---

## Code of Conduct

- Be respectful and inclusive
- Welcome newcomers and help them learn
- Focus on constructive feedback
- Assume good faith

---

## License

By contributing, you agree that your contributions will be licensed under the same license as the project (AGPL-3.0-or-later, or Commercial License if applicable).

---

## Questions?

- **Discussions:** [GitHub Discussions](https://github.com/Phantomojo/GhostWire-secure-mesh-communication/discussions)
- **Issues:** [GitHub Issues](https://github.com/Phantomojo/GhostWire-secure-mesh-communication/issues)
- **Email:** mirungu015@proton.me

---

*Last updated: April 2026*
