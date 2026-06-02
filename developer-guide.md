# CentrexOS Developer Guide

A reference for active contributors. Covers the build system, coding standards, module internals, the release process, and debugging tips.

---

## Table of Contents

1. [Build System](#build-system)
2. [Rust Codebase Standards](#rust-codebase-standards)
3. [cxpkg Internals](#cxpkg-internals)
4. [Installer Internals](#installer-internals)
5. [Kernel Development](#kernel-development)
6. [Desktop Layers](#desktop-layers)
7. [Metadata System](#metadata-system)
8. [CI Pipeline](#ci-pipeline)
9. [Release Process](#release-process)
10. [Debugging](#debugging)

---

## Build System

All top-level operations go through `make`. The root `Makefile` delegates to individual component build systems.

### Make targets

| Target | What it does |
|---|---|
| `make build` | Builds `centrex-core` and `cxpkg` in release mode |
| `make build-core` | Builds `centrex-core` only |
| `make build-cxpkg` | Builds `cxpkg` only |
| `make test` | Runs `cargo test` for core and cxpkg |
| `make fmt` | Runs `cargo fmt` on all crates |
| `make check` | Runs `cargo clippy -- -D warnings` on all crates |
| `make install` | Installs binaries to `/usr/local/bin` (requires root) |
| `make iso` | Builds a bootable ISO (requires root + debootstrap) |
| `make clean` | Removes `target/` directories and `/tmp/centrexos-build` |
| `make sync` | Updates all git submodules |
| `make bootstrap` | One-shot environment setup |
| `make help` | Prints all targets with descriptions |

### Environment variables

```sh
VERSION=0.2.0  make iso   # Override release version
ARCH=amd64     make iso   # Override target architecture
JOBS=8         # Used by kernel/scripts/build-kernel.sh
```

---

## Rust Codebase Standards

### Error handling

Use `thiserror` for library/module error types and `anyhow` in binary entry points.

```rust
// In a library module (e.g. cxpkg/src/error.rs)
#[derive(thiserror::Error, Debug)]
pub enum CxpkgError {
    #[error("package not found: {0}")]
    PackageNotFound(String),
    // ...
}

// In main.rs or a command handler
fn run() -> anyhow::Result<()> {
    let pkg = registry.find_package(&query)?;  // ? propagates via anyhow
    Ok(())
}
```

Do not use `unwrap()` or `expect()` outside of tests. If a value genuinely cannot be `None`/`Err`, add a comment explaining the invariant.

### Module visibility

Default to private. Only `pub` what external code actually needs. Prefer `pub(crate)` over `pub` for items that need to be shared within the crate but should not be part of the public API.

### Naming

Follow Rust convention: `snake_case` for functions and variables, `UpperCamelCase` for types, `SCREAMING_SNAKE_CASE` for constants.

Module names reflect the concept, not the file structure:

```
cxpkg/src/
  backend/        ← not "backends" or "pkg_backends"
    mod.rs
    apt.rs
    dnf.rs
  resolver/       ← not "dep_resolver" or "resolution"
    mod.rs
```

### Testing

Write tests in the same file as the code they test using `#[cfg(test)]`:

```rust
#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn version_req_ge_satisfied() {
        let req = VersionReq::new(VersionOp::Ge, "1.2.0");
        assert!(req.satisfies("1.3.0"));
        assert!(req.satisfies("1.2.0"));
        assert!(!req.satisfies("1.1.9"));
    }
}
```

Tests that require a live package manager are marked `#[ignore]` and documented:

```rust
#[test]
#[ignore = "requires apt-get on the system"]
fn apt_search_returns_results() { ... }
```

---

## cxpkg Internals

### Module map

```
cxpkg/src/
├── main.rs          entry point: build registry, dispatch CLI command
├── cli.rs           clap Cli struct and Commands enum
├── config.rs        TOML config at /etc/cxpkg/config.toml
├── error.rs         CxpkgError enum (thiserror)
├── package/
│   ├── mod.rs       re-exports
│   └── metadata.rs  Package, Dependency, VersionReq, BackendKind, PackageState
├── backend/
│   ├── mod.rs       Backend trait + BackendRegistry
│   ├── apt.rs       AptBackend — wraps apt-get, apt-cache, dpkg-query
│   ├── dnf.rs       DnfBackend — wraps dnf, rpm
│   └── flatpak.rs   FlatpakBackend — wraps flatpak CLI
└── resolver/
    └── mod.rs       Resolver, ResolutionPlan, topological sort
```

### Adding a new backend

1. Create `cxpkg/src/backend/<name>.rs`
2. Implement the `Backend` trait (all methods are required)
3. Register it in `main.rs::build_registry()` by matching on the priority config key
4. Add the backend name to `Config::default()` priority list if it should be on by default
5. Add a test with `#[ignore]` that exercises `search()` and `info()`

### Adding a new CLI command

1. Add a variant to `Commands` in `cli.rs`
2. Add a match arm in `run()` in `main.rs` that calls a new `cmd_<name>` function
3. Implement `cmd_<name>` following the existing pattern (spinner, plan, confirm, dispatch)

### Config file

`/etc/cxpkg/config.toml` controls which backends are enabled and in what priority order:

```toml
[backends]
apt_enabled     = true
dnf_enabled     = false
flatpak_enabled = true
priority        = ["apt", "flatpak", "dnf"]

[resolver]
allow_downgrades    = false
auto_remove_orphans = false

[cache]
dir          = "/var/cache/cxpkg"
max_age_days = 7
```

In development, you can override by creating the file at a custom path and setting the `CXPKG_CONFIG` env variable (to be implemented — currently hardcoded to `/etc/cxpkg/config.toml`).

---

## Installer Internals

### Module map

```
installer/src/
├── main.rs
├── config/
│   ├── mod.rs       InstallConfig, DesktopChoice
│   ├── locale.rs    LocaleConfig, available_timezones(), available_locales()
│   ├── user.rs      UserConfig, hash_password(), default_user_groups()
│   └── network.rs   NetworkConfig, NetworkMethod
├── disk/
│   ├── mod.rs
│   ├── probe.rs     DiskProber — reads /sys/block
│   ├── partition.rs PartitionPlan — GPT/MBR layout, Kahn-sorted apply()
│   └── format.rs    format_partition() — calls mkfs.*
├── install/
│   ├── mod.rs
│   ├── deploy.rs    Deployer — unsquashfs, tar extract, post-deploy
│   ├── bootloader.rs install_bootloader() — GRUB EFI/BIOS, systemd-boot
│   ├── fstab.rs     generate_fstab() — UUID-based fstab generation
│   └── chroot.rs    Chroot — run commands, set locale/tz/hostname/user
└── ui/
    ├── mod.rs
    ├── app.rs       App state machine + event loop
    ├── welcome.rs   Screen 1: welcome + key hints
    ├── disk.rs      Screen 2: disk selection list
    ├── locale.rs    Screen 3: locale + timezone
    ├── user.rs      Screen 4: user account form
    ├── summary.rs   Screen 5: review before install
    └── progress.rs  Screen 6: installation progress gauge
```

### Adding a new installer screen

1. Create `ui/<screen>.rs` with a `pub fn render(frame: &mut Frame, app: &App)` function
2. Add the screen to `Screen` enum in `ui/app.rs`
3. Add a `handle_<screen>` method to `App` in `app.rs`
4. Add match arms in `render()` and `handle_key()` in `app.rs`
5. Wire the navigation: set `self.screen = Screen::<New>` in the preceding screen's handler

### Testing the TUI without hardware

The installer can be run in any terminal and navigated through all screens with keyboard input. Disk operations (`parted`, `mkfs.*`, `unsquashfs`) are only called when the user confirms on the Summary screen. Navigate to the Summary screen and press `Esc` to go back without triggering any writes.

For automated testing, the `App::new()` method accepts a mock disk list in future (tracked in the roadmap).

---

## Kernel Development

### Building the kernel

```sh
cd kernel
KERNEL_VERSION=6.12 JOBS=8 ./scripts/build-kernel.sh
```

Output:

```
kernel/output/boot/vmlinuz-6.12.0-centrex
kernel/output/boot/System.map-6.12.0-centrex
kernel/output/modules/lib/modules/6.12.0-centrex/
```

### Adding a kernel patch

1. Generate the patch against the upstream kernel source:
   ```sh
   git diff v6.12..your-branch > kernel/patches/NNNN-short-description.patch
   ```
2. Name it with a zero-padded sequence number: `0003-my-patch.patch`
3. Test that `./scripts/apply-patches.sh` applies it cleanly
4. Document the patch in the patch header (author, subject, description of changes)

### Modifying the kernel config

Always start from the existing config:

```sh
cp kernel/configs/x86_64_centrex.config /path/to/kernel/source/.config
cd /path/to/kernel/source
make olddefconfig    # incorporates new Kconfig options with defaults
make menuconfig      # interactive editor
```

After making changes, copy `.config` back:

```sh
cp .config /path/to/centrexos/kernel/configs/x86_64_centrex.config
```

Document any non-obvious config choices with a comment (`# Reason: ...`) above the setting in the config file.

---

## Desktop Layers

### Applying KDE defaults to a live system

```sh
# Copy kdeglobals
cp desktop-kde/defaults/kdeglobals ~/.config/kdeglobals

# Copy colour scheme
mkdir -p ~/.local/share/color-schemes
cp desktop-kde/themes/colors/CentrexDark.colors ~/.local/share/color-schemes/

# Reload Plasma
kquitapp5 plasmashell && kstart5 plasmashell
```

### Applying GNOME defaults

```sh
# Copy schema override
sudo cp desktop-gnome/gsettings/centrex.gschema.override \
    /usr/share/glib-2.0/schemas/30_centrexos.gschema.override
sudo glib-compile-schemas /usr/share/glib-2.0/schemas/

# Verify
gsettings get org.gnome.desktop.interface color-scheme
# Should print: 'prefer-dark'
```

### Testing the SDDM theme

```sh
# Preview in a window (requires sddm-greeter and a running X/Wayland session)
sudo sddm-greeter --test-mode --theme desktop-kde/sddm/centrex-sddm
```

---

## Metadata System

### JSON schema

All package files must validate against `metadata/schema.json`. Use `jq` for quick validation:

```sh
jq --arg schema "$(cat metadata/schema.json)" . metadata/packages/dev.json
```

A full `ajv` validation run:

```sh
npm install -g ajv-cli
ajv validate -s metadata/schema.json -d metadata/packages/dev.json
```

### Alias resolution

When a user types `cxpkg install ff`, the alias resolver checks `metadata/aliases.json` first:

```
"ff" → "firefox"
```

Then the resolver looks up `"firefox"` in the package metadata files to get the backend-specific name (`org.mozilla.firefox` for Flatpak, `firefox` for APT/DNF).

The alias lookup happens before the resolver runs, so aliases are transparent to the backend.

---

## CI Pipeline

CI runs on GitHub Actions. The workflow file is at `tooling/ci/build.yml`.

### Jobs

| Job | Runner | What it checks |
|---|---|---|
| `build-core` | ubuntu-latest | fmt, clippy, build, test |
| `build-cxpkg` | ubuntu-latest | fmt, clippy, build, test |
| `build-installer` | ubuntu-latest | build only (UI tests not automated) |
| `validate-metadata` | ubuntu-latest | `jq .` on all JSON files |
| `shellcheck` | ubuntu-latest | All `.sh` files |

### Running CI locally

```sh
./tooling/scripts/ci-check.sh
```

The local check mirrors the CI jobs. If it passes locally, CI will pass.

### Cache strategy

Cargo registries and built dependencies are cached per `Cargo.lock` hash. Changing a dependency version invalidates the cache for that crate.

---

## Release Process

### Who releases

Only project maintainers create official releases. Contributors do not need to run the release script.

### Steps

```sh
# 1. Ensure main is clean and tests pass
git checkout main
git pull
./tooling/scripts/ci-check.sh

# 2. Run the release script
./tooling/scripts/release.sh 0.2.0

# 3. Push tag
git push --tags

# 4. Build the ISO
sudo VERSION=0.2.0 make iso

# 5. Create GitHub Release
gh release create v0.2.0 \
    releases/centrexos-0.2.0-x86_64.tar.gz \
    releases/centrexos-0.2.0-amd64.iso \
    --title "CentrexOS v0.2.0" \
    --notes "$(cat CHANGELOG.md | head -50)"
```

### Version numbering

CentrexOS uses [Semantic Versioning](https://semver.org):

- `MAJOR` — breaking change to the cxpkg CLI or installer behaviour
- `MINOR` — new feature, new backend, new command
- `PATCH` — bug fix, documentation update, dependency update

Pre-release versions use the `-alpha`, `-beta`, `-rc.N` suffix: `0.2.0-rc.1`.

---

## Debugging

### cxpkg verbose logging

```sh
RUST_LOG=debug cxpkg search firefox
```

Logging levels: `error`, `warn`, `info`, `debug`, `trace`.

### centrex-core verbose logging

```sh
RUST_LOG=debug centrex-core --status
```

### Installer — run without root

The TUI renders and navigates correctly without root. Only the actual install step (partition, format, deploy) requires root. You can test all screens safely as a regular user.

### Trace backend CLI calls

The backends use `std::process::Command`. To see what commands are being run, add temporary `log::debug!` calls or use `strace`:

```sh
strace -e execve cxpkg install curl 2>&1 | grep apt-get
```

### Kernel boot issues

- Check `dmesg | grep -i "centrex\|bore\|bbr"` after boot
- For GRUB issues: `sudo update-grub` or `sudo grub-mkconfig -o /boot/grub/grub.cfg`
- For Plymouth issues: `sudo update-initramfs -u`

### Metadata validation errors

```sh
# Find the first invalid JSON file
find metadata -name "*.json" | while read f; do
    jq . "$f" > /dev/null 2>&1 || echo "Invalid: $f"
done
```
