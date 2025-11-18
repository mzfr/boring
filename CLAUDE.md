# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

`boring` is a Rust workspace providing BoringSSL bindings for the Rust programming language. It's a fork of rust-openssl adapted for BoringSSL. The workspace consists of four crates:

- **boring-sys**: Low-level FFI bindings to BoringSSL (builds BoringSSL from source via CMake)
- **boring**: Safe Rust API wrapping boring-sys
- **tokio-boring**: TLS adapters for tokio runtime
- **hyper-boring**: HTTPS connector for hyper HTTP library

## Common Commands

### Building
```bash
# Build entire workspace
cargo build

# Build with specific features
cargo build --features fips                    # FIPS-validated BoringSSL
cargo build --features rpk                     # Raw Public Key support
cargo build --features underscore-wildcards    # Underscore wildcard cert matching
cargo build --features rpk,underscore-wildcards

# Cross-compile (requires platform-specific setup)
cargo build --target <target-triple>
```

### Testing
```bash
# Run all tests
cargo test

# Run tests for a specific crate
cargo test -p boring
cargo test -p boring-sys
cargo test -p tokio-boring
cargo test -p hyper-boring

# Test with features
cargo test --features fips
cargo test --features rpk,underscore-wildcards

# Windows tests exclude tokio-boring and hyper-boring (root cert issues)
cargo test --workspace --exclude tokio-boring --exclude hyper-boring

# Test FIPS is enabled (when built with fips feature)
cargo test --features fips fips::is_enabled
```

### Linting and Formatting
```bash
# Format code
cargo fmt --all

# Check formatting
cargo fmt --all -- --check

# Run clippy
cargo clippy --all --all-targets

# Generate documentation
cargo doc --no-deps -p boring -p boring-sys --features rpk,underscore-wildcards
```

### Building Documentation Locally
```bash
# For docs.rs-like build
DOCS_RS=1 cargo doc --no-deps -p boring -p boring-sys --features rpk,underscore-wildcards
```

## Architecture

### Build System (boring-sys)

The `boring-sys` crate is responsible for compiling BoringSSL from source:

1. **Source Location**: BoringSSL source is in `boring-sys/deps/boringssl` (git submodule)
2. **Build Script**: `boring-sys/build/main.rs` handles compilation using CMake
3. **Patching**: Patches in `boring-sys/patches/` are applied during build:
   - `boring-pq.patch`: Adds additional post-quantum key agreements (X25519MLKEM768, P256Kyber768Draft00, etc.)
   - `rpk.patch`: Enables Raw Public Key (RFC 7250) support when `rpk` feature is enabled
   - `underscore-wildcards.patch`: Enables `X509_CHECK_FLAG_UNDERSCORE_WILDCARDS` when `underscore-wildcards` feature is enabled
4. **Cross-compilation**: Supports Android, iOS, macOS, Windows, Linux (various architectures)

### Environment Variables for Custom Builds

All variables are prefixed with `BORING_BSSL_` for standard builds or `BORING_BSSL_FIPS_` for FIPS builds:

- `BORING_BSSL{,_FIPS}_PATH`: Path to pre-built BoringSSL binaries (skip compilation)
- `BORING_BSSL{,_FIPS}_INCLUDE_PATH`: Path to BoringSSL headers
- `BORING_BSSL{,_FIPS}_SOURCE_PATH`: Path to alternative BoringSSL source
- `BORING_BSSL{,_FIPS}_ASSUME_PATCHED`: Skip applying patches (if using pre-patched source)
- `BORING_BSSL{,_FIPS}_SYSROOT`: CMake sysroot for cross-compilation
- `BORING_BSSL{,_FIPS}_COMPILER_EXTERNAL_TOOLCHAIN`: External toolchain path
- `BORING_BSSL_RUST_CPPLIB`: C++ standard library to link (libc++ or libstdc++)
- `BORING_BSSL_FIPS_PRECOMPILED_BCM_O`: Path to precompiled FIPS-validated bcm.o module
- `ANDROID_NDK_HOME`: Required for Android builds

### FIPS Support

- The `fips` feature enables FIPS 140-2 validated BoringCrypto module
- Only version `853ca1ea1168dff08011e5d42d94609cc0ca2e27` is supported ([Certificate 4407](https://csrc.nist.gov/projects/cryptographic-module-validation-program/certificate/4407))
- FIPS builds require Go 1.22+ and platform-specific compilers (see CI config)
- Cross-compiling FIPS builds has additional requirements (e.g., Clang 12 for some platforms)

### Post-Quantum Cryptography

The `boring-pq.patch` enables additional PQ key agreements beyond upstream's `X25519Kyber768Draft00`:

- **X25519MLKEM768** (0x11ec): Long-term PQ key agreement, enabled by default
- **P256Kyber768Draft00** (0xfe32): Non-standard, enabled by default for compliance
- **X25519Kyber768Draft00Old** (0xfe31): Old codepoint variant
- **X25519Kyber512Draft00** (0xfe30): Testing-only, shorter ClientHello

These are deployed by Cloudflare but not guaranteed for long-term support.

### Crate Dependencies

```
boring-sys (FFI bindings)
    ↓
boring (Safe Rust API)
    ↓ ↙
tokio-boring    hyper-boring
```

- All crates use synchronized versioning (currently 4.19.0)
- `tokio-boring` provides async TLS streams for tokio
- `hyper-boring` provides HTTPS connector using `tokio-boring` + `tower`

### Module Organization (boring crate)

The `boring` crate mirrors OpenSSL's module structure:
- `ssl/`: TLS/SSL protocol implementation (most actively developed)
  - `ssl/connector.rs`: Client/server TLS builders
  - `ssl/ech.rs`: Encrypted Client Hello support
  - `ssl/callbacks.rs`: SSL callback handling
  - `ssl/test/`: Integration tests for TLS features
- Cryptographic primitives: `aes`, `rsa`, `ec`, `ecdsa`, `dsa`, `dh`
- PKI: `x509`, `pkey`, `pkcs5`, `pkcs12`, `asn1`
- Utilities: `hash`, `hmac`, `bn`, `rand`, `base64`, `fips`

## Cross-Platform Build Requirements

### All Platforms
- Rust 1.80+ (boring/hyper-boring) or 1.77+ (boring-sys)
- CMake 0.1.54+
- Go 1.22+ (required by BoringSSL build)

### Windows
- NASM (for assembly optimizations)
- LLVM/Clang (for bindgen)
- MSVC or MinGW toolchain

### Android
- Android NDK (API level 21+)
- Set `ANDROID_NDK_HOME` environment variable

### iOS/macOS Cross-compilation
- Xcode with appropriate SDK
- CMake will auto-configure for target architecture

### Linux Cross-compilation
- Platform-specific GCC/G++ (e.g., `crossbuild-essential-arm64`)
- Set `CC_<target>`, `CXX_<target>`, `CARGO_TARGET_<TARGET>_LINKER` appropriately

## Release Process

- Versions are synchronized across all workspace crates
- Uses `cargo-release` with workspace settings in root `Cargo.toml`
- Pre-release hook runs `git-cliff` to update `RELEASE_NOTES`
- Publishing is disabled in workspace config (manual crates.io publishing)
- CI validates `cargo publish --dry-run` to ensure package size limits

## Testing Strategy

- Unit tests in each crate's `src/` directory
- Integration tests in `tests/` directories (tokio-boring, hyper-boring)
- `boring/test/` contains data files for SSL tests
- CI tests multiple platforms: Linux (x86_64, i686, ARM), macOS (x86_64, ARM), Windows (MSVC, MinGW), Android, iOS
- Some tests are check-only on certain platforms (cross-compile verification without execution)

## Important Implementation Notes

- BoringSSL doesn't guarantee API stability; major version bumps occur on BoringSSL updates
- When adding FFI bindings, use `bindgen` output but manually review for safety
- The crate uses `foreign-types` for wrapping C types safely
- Error handling uses `ErrorStack` which wraps BoringSSL's error queue
- SSL contexts and connections are thread-safe (BoringSSL provides this guarantee)
- FIPS mode affects available algorithms; test both FIPS and non-FIPS builds when modifying crypto code
