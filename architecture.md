# CentrexOS Architecture

This document describes the system architecture: how the components relate to each other, what data flows between them, and the design decisions that shaped the structure.

---

## High-Level Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                          User Space                             │
│                                                                 │
│   ┌──────────────┐   ┌──────────────┐   ┌──────────────────┐  │
│   │  KDE Plasma  │   │    GNOME     │   │  Other / Minimal │  │
│   └──────┬───────┘   └──────┬───────┘   └────────┬─────────┘  │
│          └──────────────────┼──────────────────── ┘            │
│                             │                                   │
│                    ┌────────▼────────┐                          │
│                    │     cxpkg       │  ← user-facing CLI       │
│                    │  (pkg manager)  │                          │
│                    └────────┬────────┘                          │
│                             │                                   │
│                    ┌────────▼────────┐                          │
│                    │    Resolver     │  ← dep sort + conflict   │
│                    │    Engine       │    detection             │
│                    └──┬──────┬───┬───┘                          │
│                       │      │   │                              │
│              ┌────────┘  ┌───┘   └───────┐                     │
│              ▼           ▼               ▼                      │
│         ┌────────┐  ┌────────┐   ┌──────────┐                  │
│         │  APT   │  │  DNF   │   │ Flatpak  │                  │
│         │Backend │  │Backend │   │ Backend  │                  │
│         └────────┘  └────────┘   └──────────┘                  │
│                                                                 │
│   ┌──────────────────────────────────────────────┐             │
│   │               Centrex Core                   │             │
│   │  (bootstrapper + packaging engine + ELF patcher) │        │
│   └──────────────────────────────────────────────┘             │
└─────────────────────────────────────────────────────────────────┘
          │
          ▼
┌──────────────────┐    ┌──────────────────┐
│   Linux Kernel   │    │   centrex-       │
│ (BORE + BBRv3 +  │    │   installer      │
│  desktop config) │    │  (TUI wizard)    │
└──────────────────┘    └──────────────────┘
```

---

## Component Descriptions

### Centrex Core (`core/`)

The lowest Rust layer. It is responsible for:

- **Rootfs extraction** — unpacking a `.tar.xz` base filesystem to a target directory
- **Layout finalization** — writing `/etc/os-release`, creating centrex store directories, removing upstream package manager binaries so cxpkg is the only package interface
- **Packaging engine** — parsing gzip-compressed DNF XML repository metadata and patching ELF binary `RUNPATH` entries so binaries can find libraries inside the centrex store

The core is kept intentionally narrow. It does not implement package resolution or installation — that is cxpkg's job.

### cxpkg (`cxpkg/`)

The user-facing package manager. It provides:

- **Unified CLI** — `install`, `remove`, `search`, `info`, `update`, `upgrade`, `list`, `config`
- **Backend registry** — discovers and registers available backends in priority order (configurable via `/etc/cxpkg/config.toml`)
- **Resolver engine** — builds an install/remove/upgrade plan from user requests, resolves transitive dependencies, performs topological sort (Kahn's algorithm), and detects conflicts
- **Per-backend dispatch** — once a plan is finalised, cxpkg dispatches each operation to the correct backend

**Data flow for `cxpkg install firefox`:**

```
User input
    │
    ▼
CLI parser (clap)
    │
    ▼
Resolver::resolve_install(["firefox"])
    │   queries registry for package metadata
    │   recursively resolves dependencies
    │   topological sort
    │
    ▼
ResolutionPlan { to_install: [...] }
    │
    ▼
Confirmation prompt (unless --yes)
    │
    ▼
Group packages by backend
    │
    ├── AptBackend::install(&["firefox"])  → apt-get install -y firefox
    └── FlatpakBackend::install(...)      → flatpak install ...
```

### Resolver Engine (inside `cxpkg/src/resolver/`)

The resolver is a pure function: given a set of package names and the backend registry, it returns a `ResolutionPlan` — no I/O, no side effects.

Steps:
1. BFS from each requested package name through the dependency graph
2. Kahn's algorithm for topological sort (detects cycles)
3. Conflict check: no package in the install set may list another in its `conflicts` field

### Backend Adapters (`cxpkg/src/backend/`)

Each backend implements the `Backend` trait:

```rust
pub trait Backend: Send + Sync {
    fn name(&self) -> &str;
    fn is_available(&self) -> bool;
    fn search(&self, query: &str) -> Result<Vec<Package>>;
    fn info(&self, query: &PackageQuery) -> Result<Option<Package>>;
    fn list_installed(&self) -> Result<Vec<Package>>;
    fn list_upgradable(&self) -> Result<Vec<Package>>;
    fn install(&self, packages: &[&str]) -> Result<()>;
    fn remove(&self, packages: &[&str]) -> Result<()>;
    fn update_index(&self) -> Result<()>;
    fn upgrade_all(&self) -> Result<()>;
}
```

Backends are stateless. They wrap system CLI tools (`apt-get`, `dnf`, `flatpak`) via `std::process::Command`. This design means cxpkg does not need to link against libapt or librpm — it uses the same tooling already present on the system.

### Package Metadata (`metadata/`)

A JSON database that maps a **logical package name** (what users type) to backend-specific names:

```json
{
  "vscode": {
    "apt": "code",
    "dnf": "code",
    "flatpak": "com.visualstudio.code",
    "aliases": ["visual-studio-code", "code"],
    "description": "Visual Studio Code editor",
    "category": "editor"
  }
}
```

`aliases.json` maps short names to canonical names before the resolver runs. This lets users type `cxpkg install ff` and get Firefox.

At runtime, cxpkg loads metadata from the JSON files and uses them during the `info` lookup phase to translate logical names into backend-specific names.

### Installer (`installer/`)

A fully self-contained Rust TUI application. It does not call cxpkg — it deploys the base system directly and sets up the post-install environment.

**Installation pipeline:**

```
Screen: Welcome
    │
    ▼
Screen: Disk Selection  →  DiskProber::list_disks() reads /sys/block
    │
    ▼
Screen: Locale/Timezone  →  reads /usr/share/zoneinfo
    │
    ▼
Screen: User Account  →  validates username, hashes password with openssl
    │
    ▼
Screen: Summary (review)
    │
    ▼
Installation:
    1. PartitionPlan::apply()      parted creates GPT/MBR layout
    2. format_partition()          mkfs.ext4/fat32/swap for each partition
    3. Deployer::deploy()          unsquashfs → target root
    4. Chroot::set_locale()        locale-gen, /etc/locale.conf
    5. Chroot::set_timezone()      symlink /etc/localtime
    6. Chroot::set_hostname()      /etc/hostname, /etc/hosts
    7. Chroot::create_user()       useradd + chpasswd
    8. generate_fstab()            /etc/fstab from UUID lookups
    9. install_bootloader()        grub-install or bootctl
   10. Chroot::enable_service()    NetworkManager, sddm/gdm
```

### Kernel (`kernel/`)

The kernel module contains:

- **`configs/x86_64_centrex.config`** — a full `Kconfig` file for the CentrexOS-optimised kernel
- **Patches** — applied in order on top of a mainline kernel tarball
- **`scripts/build-kernel.sh`** — downloads the kernel, applies patches, runs `make olddefconfig`, builds, and packages the output

Key tuning decisions:

| Setting | Value | Reason |
|---|---|---|
| `CONFIG_PREEMPT` | `y` (full preemption) | Lower UI latency on desktops |
| `CONFIG_HZ` | 1000 | Finer-grained scheduling ticks |
| `CONFIG_SCHED_BORE` | `y` | BORE scheduler — rewards bursty tasks |
| `CONFIG_TCP_CONG_BBR` | `y` | BBRv3 — lower latency, better throughput |
| `CONFIG_SECURITY_APPARMOR` | `y` | Mandatory access control |
| `CONFIG_ZSWAP` | `y` | Compressed swap cache (zstd) |

### Desktop Layers

Both desktop layers follow the same pattern: they contain only **configuration and defaults**, not packages themselves. The installer or a post-install script applies these configs to the live system.

**KDE (`desktop-kde/`)**

| Path | Purpose |
|---|---|
| `defaults/kdeglobals` | Global KDE settings (fonts, colours, widget style) |
| `defaults/plasma-workspace.conf` | Plasma shell, compositor, wallpaper |
| `themes/colors/CentrexDark.colors` | Full KDE colour scheme |
| `sddm/centrex-sddm/Main.qml` | SDDM login screen (QML) |
| `kwin/scripts/` | KWin scripting rules |
| `plasma/look-and-feel/` | Plasma look-and-feel package metadata |

**GNOME (`desktop-gnome/`)**

| Path | Purpose |
|---|---|
| `gsettings/centrex.gschema.override` | All gsettings defaults in one file |
| `extensions/extensions.list` | Curated extension set |
| `packages/packages.list` | apt/dnf/flatpak package list for the GNOME desktop |
| `defaults/default-apps` | XDG MIME default application associations |

### Branding (`branding/`)

| Asset | Format | Purpose |
|---|---|---|
| `logo/centrexos.svg` | SVG | Primary colour logo |
| `logo/centrexos-white.svg` | SVG | White/monochrome variant |
| `colors.json` | JSON | Canonical brand palette |
| `plymouth/` | Plymouth script | Animated boot splash |
| `grub/` | GRUB theme | Boot menu appearance |

---

## Design Decisions

### Why Rust for the core tools?

Safety guarantees (no buffer overflows in the installer), good performance, single-binary deployment (no runtime dependency), and strong tooling (cargo, clippy, rustfmt). The Rust toolchain also aligns with the project's long-term goal of an immutable upgrade system.

### Why wrap CLI tools in backends rather than linking libraries?

`libapt` and `librpm` are C libraries with complex ABIs that change between distribution releases. Wrapping the CLI tools (apt-get, dnf, flatpak) makes the backends portable across any distro that has them installed, and keeps the Rust code free of C FFI. The tradeoff is that parsing CLI output is fragile — if upstream changes output format, the backend must be updated.

### Why a monorepo with submodules?

Each component has its own release cadence (the kernel patches on a different schedule to cxpkg), its own CI, and potentially its own team. Submodules give component-level isolation while keeping all code browsable from one place. The monorepo root holds the integration — the `Makefile` builds everything, `build-iso.sh` assembles the final product.

### Why not use Calamares for the installer?

Calamares is a capable installer, but it requires Python/QML and a significant runtime footprint. A Rust TUI installer fits on the live ISO with minimal overhead, runs in any terminal without a display server, and can be fully tested headlessly in CI.

---

## Data Stores

| Store | Location | Managed by |
|---|---|---|
| Installed package state | delegated to apt/dnf/flatpak | respective backends |
| cxpkg config | `/etc/cxpkg/config.toml` | cxpkg |
| cxpkg cache | `/var/cache/cxpkg/` | cxpkg |
| Centrex store | `/opt/centrex_store/` | centrex-core |
| Package metadata | `/usr/share/centrexos/metadata/` | package |

---

## Security Model

- **AppArmor** is enabled in the kernel config and active by default; profiles ship in the system package
- **cxpkg install** requires root for APT and DNF backends; Flatpak operations run as the calling user
- The installer hashes passwords with SHA-512 crypt (via `openssl passwd -6`) — plain-text passwords are never stored
- EFI Secure Boot is on the roadmap; the current kernel is unsigned

---

## Future Architecture

| Area | Planned change |
|---|---|
| Immutable upgrades | A-B root partition scheme with atomic switchover |
| Package repo server | Self-hosted OCI-compatible repository for centrex-specific packages |
| Software Centre | GTK4/QML GUI frontend to cxpkg |
| Remote metadata | cxpkg fetches centrex-native metadata from the package repo server |
| Sandboxed packages | Per-application namespaces with Landlock integration |
