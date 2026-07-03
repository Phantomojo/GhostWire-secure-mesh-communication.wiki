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
```

---

## Development Workflow

### Before Making Changes

1. Check [Issues](https://github.com/Phantomojo/GhostWire-secure-mesh-communication/issues) for open tasks
2. Create an issue if none exist for your change
3. Discuss large changes in [Discussions](https://github.com/Phantomojo/GhostWire-secure-mesh-communication/discussions)

### Making Changes

```bash
# Create a feature branch
git checkout -b feature/my-feature

# Make your changes
# ...

# Verify before committing
cargo check
cargo clippy -- -D warnings
cargo fmt --check
cargo test
```

### Commit Messages

Use conventional commits:
```
feat: add peer health API endpoint
fix: resolve topology population race condition
docs: update architecture diagram
chore(deps): bump libp2p to 0.56
```

### Submitting a PR

1. Push your branch to your fork
2. Open a Pull Request against `main`
3. Fill out the PR template (summary, changes, checklist)
4. Link related issues

---

## Code Standards

- **Errors**: Use `anyhow::Result` or domain-specific error enums — never `unwrap()` in production paths
- **Async**: Tokio only — do not introduce other runtimes
- **Logging**: `tracing` macros — never `println!`
- **Shared state**: `Arc<RwLock<T>>` for multi-reader, `Arc<Mutex<T>>` for exclusive
- **Unsafe**: Requires explicit comment explaining why it is safe
- **Feature flags**: Optional AI components — never hard-require Ollama at startup

---

## Pull Request Checklist

Your PR must pass all of these:

- [ ] `cargo check` passes (0 errors)
- [ ] `cargo clippy -- -D warnings` passes
- [ ] `cargo fmt --check` passes
- [ ] Tests added/updated (if applicable)
- [ ] Docs updated (if applicable)
- [ ] No new `unwrap()` in production paths
- [ ] No `unsafe` without justification comment

---

## What to Work On

### Good First Issues

- Documentation improvements
- Test coverage for edge cases
- CLI flag improvements
- Error message clarity

### High-Impact Areas

- **Two-machine integration testing** — Test on real hardware
- **DTN epidemic routing** — Wire existing PRoPHET implementation
- **Sphinx mixnet** — Anonymous routing
- **Mobile clients** — Android/iOS via Tauri

---

## Running Tests

```bash
# All tests
cargo test

# Specific module
cargo test ai::gemma_client::tests

# Skip hanging tests
cargo test -- --skip test_network_transport_startup

# With output
cargo test -- --nocapture
```

---

## Reporting Bugs

Use the [Bug Report](https://github.com/Phantomojo/GhostWire-secure-mesh-communication/issues/new?template=bug_report.yml) template. Include:

- GhostWire version (`ghostwire --version`)
- OS and Rust version
- Steps to reproduce
- Relevant logs

---

## Code of Conduct

Be respectful, constructive, and inclusive. We're building something important — let's do it together.

*Last updated: July 2026*
