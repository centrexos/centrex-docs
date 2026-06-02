# Getting Started with CentrexOS Development

This guide walks you through setting up a local development environment, building all components, and making your first change.

---

## Prerequisites

You need the following tools installed on your machine. All development is supported on Linux (any distro).

| Tool | Install command (Debian/Ubuntu) | Install command (Fedora) |
|---|---|---|
| git | `sudo apt install git` | `sudo dnf install git` |
| Rust | See below | See below |
| curl | `sudo apt install curl` | `sudo dnf install curl` |
| make | `sudo apt install make` | `sudo dnf install make` |
| shellcheck | `sudo apt install shellcheck` | `sudo dnf install ShellCheck` |
| jq | `sudo apt install jq` | `sudo dnf install jq` |
| parted | `sudo apt install parted` | `sudo dnf install parted` |

### Install Rust

```sh
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source "$HOME/.cargo/env"
rustup component add rustfmt clippy
```

Verify:

```sh
rustc --version   # >= 1.75
cargo --version
```

---

## Clone the Repository

```sh
git clone --recurse-submodules https://github.com/centrexos/centrexos.git
cd centrexos
```

The `--recurse-submodules` flag initialises all submodules in one step. If you forgot it:

```sh
git submodule update --init --recursive
# or equivalently:
make sync
```

---

## Bootstrap

Run the bootstrap script once after cloning. It builds all Rust crates and creates the required system directories.

```sh
make bootstrap
# or
./scripts/bootstrap.sh
```

If you're not root, binaries are not installed system-wide. Run `sudo make install` to install them after bootstrapping.

---

## Project Layout

```
centrexos/
├── core/                ← Rust: base runtime + ELF patcher
├── cxpkg/               ← Rust: unified package manager
├── installer/           ← Rust: TUI installer
├── kernel/              ← Kernel configs, patches, build scripts
├── desktop-kde/         ← KDE Plasma theme + defaults
├── desktop-gnome/       ← GNOME gsettings + extension list
├── metadata/            ← JSON package name maps + aliases
├── branding/            ← Logo (SVG), Plymouth, GRUB theme
├── tooling/             ← Release + CI scripts
├── docs/                ← All documentation (you are here)
├── build/               ← ISO build pipeline
├── scripts/             ← Bootstrap and setup scripts
├── Makefile             ← Top-level build orchestration
└── CONTRIBUTING.md      ← Contribution guidelines
```

---

## Building Components

### Build everything

```sh
make build
```

### Build individual components

```sh
make build-core       # centrex-core binary
make build-cxpkg      # cxpkg binary
```

Binaries land in:

```
core/target/release/centrex-core
cxpkg/target/release/cxpkg
installer/target/release/centrex-installer
```

### Development builds (faster, unoptimised)

```sh
cargo build --manifest-path cxpkg/Cargo.toml
```

---

## Running the Tools

### cxpkg

```sh
# Search for a package (requires apt/dnf/flatpak to be installed on your system)
./cxpkg/target/release/cxpkg search firefox

# Show info
./cxpkg/target/release/cxpkg info curl

# Dry-run install (no changes made)
./cxpkg/target/release/cxpkg install neovim --dry-run

# List installed packages
./cxpkg/target/release/cxpkg list
```

### centrex-core

```sh
# Check status
./core/target/release/centrex-core --status

# Bootstrap a rootfs (needs a .tar.xz archive)
./core/target/release/centrex-core /path/to/rootfs.tar.xz
```

### centrex-installer (TUI)

```sh
# Launch the interactive installer
# Note: disk operations require root; run in a VM for safe testing
./installer/target/release/centrex-installer
```

**Running the installer in a VM:**

1. Build a test ISO: `sudo make iso` (requires root and build tools — see below)
2. Boot the ISO in VirtualBox, QEMU, or VMware
3. The installer launches automatically from the live session

Or for UI/UX testing without installing:

```sh
# Launch the TUI in your current terminal — navigate all screens safely
./installer/target/release/centrex-installer
# Use Q to quit without making changes
```

---

## Running Tests

```sh
# All tests
make test

# Single crate
cargo test --manifest-path cxpkg/Cargo.toml

# Verbose output
cargo test --manifest-path cxpkg/Cargo.toml -- --nocapture

# Integration tests (require live package manager)
cargo test --manifest-path cxpkg/Cargo.toml -- --ignored
```

---

## Pre-Push Check

Always run this before pushing or opening a PR:

```sh
./tooling/scripts/ci-check.sh
```

It runs `cargo fmt --check`, `cargo clippy`, unit tests, JSON validation, and shellcheck. The script exits 1 on any failure and prints a clear summary.

---

## Making a Change

### 1. Work inside the submodule

All code changes happen inside the relevant submodule directory, not at the monorepo root.

```sh
cd cxpkg
git checkout -b feat/search-extended-output
```

### 2. Code, format, lint

```sh
# Format
cargo fmt --manifest-path Cargo.toml

# Lint
cargo clippy --manifest-path Cargo.toml -- -D warnings

# Test
cargo test --manifest-path Cargo.toml
```

### 3. Check from the monorepo root

```sh
cd ..   # back to centrexos/
./tooling/scripts/ci-check.sh
```

### 4. Commit and push

Follow the commit style in [CONTRIBUTING.md](../CONTRIBUTING.md#commit-style).

```sh
cd cxpkg
git add src/ui/
git commit -m "feat(cxpkg): show section and homepage in search --extended"
git push origin feat/search-extended-output
```

### 5. Open a PR

Open the PR against the submodule repository (`centrexos/cxpkg`), not the monorepo.

---

## Building the ISO

Building a bootable ISO requires root and the following additional tools:

```sh
sudo apt install debootstrap xorriso squashfs-tools grub-pc-bin grub-efi-amd64-bin mtools
```

Then:

```sh
sudo make iso
# ISO is written to releases/centrexos-0.1.0-amd64.iso
```

To customise the version or architecture:

```sh
sudo VERSION=0.2.0 ARCH=amd64 make iso
```

---

## Adding a New Package to Metadata

Use the interactive generator:

```sh
./tooling/scripts/gen-package.sh dev
```

Or manually add an entry to the relevant JSON file in `metadata/packages/`:

```json
{
  "helix": {
    "apt": "helix",
    "dnf": "helix",
    "flatpak": null,
    "aliases": ["hx"],
    "description": "Post-modern modal text editor",
    "category": "editor",
    "tags": ["editor", "modal", "rust"]
  }
}
```

Then validate:

```sh
jq . metadata/packages/dev.json > /dev/null && echo "OK"
```

---

## Useful Make Targets

```sh
make help       # Show all available targets
make build      # Build all Rust components
make test       # Run all tests
make fmt        # Format all Rust code
make check      # Run clippy on all Rust code
make install    # Install binaries to /usr/local/bin (requires root)
make clean      # Remove build artifacts
make sync       # Update all git submodules
make iso        # Build bootable ISO (requires root + tools)
```

---

## Common Issues

### `cargo: command not found`

Rust is not in your PATH. Run:

```sh
source "$HOME/.cargo/env"
```

Add this line to your `~/.bashrc` or `~/.zshrc` for persistence.

### Submodule directory is empty

```sh
git submodule update --init --recursive
```

### `parted` not found during installer test

```sh
sudo apt install parted   # Debian/Ubuntu
sudo dnf install parted   # Fedora
```

### `cargo check` fails with `openssl-sys` errors

```sh
sudo apt install libssl-dev pkg-config   # Debian/Ubuntu
sudo dnf install openssl-devel           # Fedora
```

### ISO build fails: `debootstrap not found`

```sh
sudo apt install debootstrap   # Debian/Ubuntu only
```

The ISO build currently uses `debootstrap` for the base system. On non-Debian hosts, use a Debian/Ubuntu container or VM.
