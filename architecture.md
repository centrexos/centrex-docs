# CentrexOS Architecture

This document describes the system architecture: how the components relate to each other, what data flows between them, and the design decisions that shaped the structure.

---

## High-Level Overview

```text
┌─────────────────────────────────────────────────────────────────────┐
│                            User Space                               │
│                                                                     │
│   ┌──────────────┐   ┌──────────────┐   ┌──────────────────┐      │
│   │  KDE Plasma  │   │    GNOME     │   │  Other / Minimal │      │
│   └──────┬───────┘   └──────┬───────┘   └────────┬─────────┘      │
│          └──────────────────┼─────────────────────┘                │
│                             │                                       │
│                    ┌────────▼────────┐                              │
│                    │     cxpkg       │  ← user-facing CLI           │
│                    │  (pkg manager)  │                              │
│                    └────────┬────────┘                              │
│                             │                                       │
│              ┌──────────────┼──────────────┐                       │
│              ▼              ▼              ▼                        │
│         ┌────────┐   ┌──────────┐  ┌──────────────────────────┐   │
│         │  APT   │   │  Flatpak │  │   Centrex Core API       │   │
│         │Backend │   │ Backend  │  │  /run/centrex/core.sock  │   │
│         └────────┘   └──────────┘  └──────────┬───────────────┘   │
│                                               (privileged)         │
└───────────────────────────────────────────────┼─────────────────────┘
                                                │  (root)
                                    ┌───────────▼──────────────┐
                                    │   centrex-core --daemon  │
                                    │   Bootstrapper · Store   │
                                    │   ELF patcher            │
                                    └──────────────────────────┘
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

The root-privilege layer of CentrexOS. It is responsible for:

- **Privileged API daemon** — a Unix-socket server (`/run/centrex/core.sock`) that runs as root and accepts JSON commands from non-root callers. This is the only path through which package installation, removal, and index updates happen in container deployments. The socket is owned `root:centrex 0660` so only the `centrex` group (gid 1000) can connect.
- **Rootfs extraction** — unpacking a `.tar.xz` base filesystem to a target directory
- **Layout finalization** — writing `/etc/os-release`, creating centrex store directories, removing upstream package-manager binaries so `cxpkg` is the only package interface
- **Packaging engine** — parsing gzip-compressed DNF XML repository metadata and patching ELF binary `RUNPATH` entries so binaries can find libraries inside the centrex store

The core daemon is intentionally narrow. Resolution and user interaction are cxpkg's responsibility; the core just executes the privileged primitive.

### cxpkg (`cxpkg/`)

The user-facing package manager. It provides:

- **Unified CLI** — `install`, `remove`, `search`, `info`, `update`, `upgrade`, `list`, `config`
- **Backend registry** — discovers and registers available backends in priority order (configurable via `/etc/cxpkg/config.toml`)
- **Resolver engine** — builds an install/remove/upgrade plan from user requests, resolves transitive dependencies, performs topological sort (Kahn's algorithm), and detects conflicts
- **Per-backend dispatch** — once a plan is finalised, cxpkg dispatches each operation to the correct backend

**Data flow for `cxpkg install firefox`:**

```text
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

```text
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
| --- | --- | --- |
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
| --- | --- |
| `defaults/kdeglobals` | Global KDE settings (fonts, colours, widget style) |
| `defaults/plasma-workspace.conf` | Plasma shell, compositor, wallpaper |
| `themes/colors/CentrexDark.colors` | Full KDE colour scheme |
| `sddm/centrex-sddm/Main.qml` | SDDM login screen (QML) |
| `kwin/scripts/` | KWin scripting rules |

**GNOME (`desktop-gnome/`)**

| Path | Purpose |
| --- | --- |
| `gsettings/centrex.gschema.override` | All gsettings defaults in one file |
| `extensions/extensions.list` | Curated extension set |
| `packages/packages.list` | apt/dnf/flatpak package list for the GNOME desktop |
| `defaults/default-apps` | XDG MIME default application associations |

### Branding (`branding/`)

| Asset | Format | Purpose |
| --- | --- | --- |
| `logo/centrexos.svg` | SVG | Primary colour logo |
| `logo/centrexos-white.svg` | SVG | White/monochrome variant |
| `colors.json` | JSON | Canonical brand palette |
| `plymouth/` | Plymouth script | Animated boot splash |
| `grub/` | GRUB theme | Boot menu appearance |

---

## Container Deployment

CentrexOS ships a container image (`make container`) in addition to the bootable ISO. The container enforces a strict non-root model.

### Security model

```text
┌─────────────────────────────────────────────────────────┐
│  Container (docker run centrexos:0.3.0)                 │
│                                                         │
│  ENTRYPOINT (root)                                      │
│    └─► centrex-core --daemon ──► /run/centrex/core.sock │
│              │ (root:centrex 0660)                      │
│              ▼                                          │
│    exec gosu centrex <cmd>                              │
│                                                         │
│  All interactive use (uid=1000, gid=1000)               │
│    └─► centrex-core --api-call '{"cmd":"pkg-install"…}' │
│              │                                          │
│              └─► socket ──► daemon ──► apt-get install  │
└─────────────────────────────────────────────────────────┘
```

- **Root access is prohibited** for the default container user. All interactive shells and commands run as `centrex` (uid/gid 1000).
- **Privileged operations** (package install/remove, system config) must go through the core API socket. The socket is not writable by the `centrex` user directly — only through the `centrex-core --api-call` client which serialises the request over the socket.
- The entrypoint starts as root solely to launch the daemon, then immediately drops to `centrex` via `gosu`.
- Running `docker run --user centrex` bypasses the daemon start; package operations will fail until the daemon is running separately.

### Container build

```sh
make container              # builds image + exports releases/centrexos-<VERSION>-container.tar.gz
make container-release      # full release: ISO + container in one pass
```

The build pipeline (`build/build-container.sh`) does not require root — it uses `docker build`.

---

## Design Decisions

### Why Rust for the core tools?

Safety guarantees (no buffer overflows in the installer), good performance, single-binary deployment (no runtime dependency), and strong tooling (cargo, clippy, rustfmt). The Rust toolchain also aligns with the project's long-term goal of an immutable upgrade system.

### Why a Unix socket for the core API rather than setuid binaries?

Setuid binaries are a per-binary privilege escalation mechanism with no audit trail and no request validation layer. A Unix socket daemon can:

- Validate and log every request before executing it
- Be killed and restarted independently of the callers
- Be disabled entirely (`CENTREX_DAEMON=0`) for rootless or CI environments
- Be extended with authentication (peer credential check) without changing callers

### Why wrap CLI tools in backends rather than linking libraries?

`libapt` and `librpm` are C libraries with complex ABIs that change between distribution releases. Wrapping the CLI tools (apt-get, dnf, flatpak) makes the backends portable across any distro that has them installed, and keeps the Rust code free of C FFI. The tradeoff is that parsing CLI output is fragile — if upstream changes output format, the backend must be updated.

### Why a monorepo with submodules?

Each component has its own release cadence (the kernel patches on a different schedule to cxpkg), its own CI, and potentially its own team. Submodules give component-level isolation while keeping all code browsable from one place. The monorepo root holds the integration — the `Makefile` builds everything, `build-iso.sh` assembles the final product.

### Why not use Calamares for the installer?

Calamares is a capable installer, but it requires Python/QML and a significant runtime footprint. A Rust TUI installer fits on the live ISO with minimal overhead, runs in any terminal without a display server, and can be fully tested headlessly in CI.

---

## Data Stores

| Store | Location | Managed by |
| --- | --- | --- |
| Installed package state | delegated to apt/dnf/flatpak | respective backends |
| cxpkg config | `/etc/cxpkg/config.toml` | cxpkg |
| cxpkg cache | `/var/cache/cxpkg/` | cxpkg |
| Centrex store | `/opt/centrex_store/` | centrex-core |
| Package metadata | `/usr/share/centrexos/metadata/` | package |
| Core API socket | `/run/centrex/core.sock` | centrex-core daemon |

---

## Security Model

- **AppArmor** is enabled in the kernel config and active by default; profiles ship in the system package
- **Container deployments** prohibit root shell access; all privileged operations go through `centrex-core --daemon` via `/run/centrex/core.sock` (group-restricted, mode 0660)
- **cxpkg install** on a desktop system requires root for APT and DNF backends; Flatpak operations run as the calling user
- The installer hashes passwords with SHA-512 crypt (via `openssl passwd -6`) — plain-text passwords are never stored
- EFI Secure Boot is on the roadmap; the current kernel is unsigned

---

## Future Architecture

| Area | Planned change |
| --- | --- |
| Immutable upgrades | A-B root partition scheme with atomic switchover |
| Package repo server | Self-hosted OCI-compatible repository for centrex-specific packages |
| Software Centre | GTK4/QML GUI frontend to cxpkg |
| Remote metadata | cxpkg fetches centrex-native metadata from the package repo server |
| Sandboxed packages | Per-application namespaces with Landlock integration |
| Core API authentication | Peer-credential check on socket connections (uid/gid verification) |
