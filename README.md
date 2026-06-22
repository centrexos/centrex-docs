# CentrexOS Documentation

All documentation for the CentrexOS project lives here.

---

## Index

| Document | Description |
|---|---|
| [architecture.md](architecture.md) | System architecture, component diagram, design decisions |
| [getting-started.md](getting-started.md) | Set up a dev environment, build components, run the tools |
| [developer-guide.md](developer-guide.md) | Build system, coding standards, module internals, release process |
| [../cxpkg/README.md](../cxpkg/README.md) | cxpkg package manager reference |
| [../installer/README.md](../installer/README.md) | Installer module reference |
| [../kernel/README.md](../kernel/README.md) | Kernel config, patches, and build guide |
| [../desktop-kde/README.md](../desktop-kde/README.md) | KDE Plasma layer reference |
| [../desktop-gnome/README.md](../desktop-gnome/README.md) | GNOME layer reference |
| [../metadata/README.md](../metadata/README.md) | Package metadata system reference |
| [../branding/README.md](../branding/README.md) | Branding assets and installation |
| [../tooling/README.md](../tooling/README.md) | Release and CI tooling reference |
| [../CONTRIBUTING.md](../CONTRIBUTING.md) | How to contribute |
| [../CHANGELOG.md](../CHANGELOG.md) | CentrexOS version changelog |
| [../kernel/CHANGELOG.md](../kernel/CHANGELOG.md) | Kernel series and config changelog |

---

## Quick Reference

```sh
# Clone with all submodules
git clone --recurse-submodules https://github.com/centrexos/centrexos.git

# Bootstrap dev environment
make bootstrap

# Build all components
make build

# Run pre-push check
./tooling/scripts/ci-check.sh

# Build ISO (requires root)
sudo make iso
```
