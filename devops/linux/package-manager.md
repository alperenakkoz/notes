# Package Managers

Comparison of major Linux package managers and a quick reference for `apt`, `dnf`, and `apk`.

## Cross-Distro Comparison

| Action | Debian / Ubuntu (`apt`) | Fedora / RHEL (`dnf`) | Alpine (`apk`) | Arch (`pacman`) | openSUSE (`zypper`) |
| --- | --- | --- | --- | --- | --- |
| Update index | `apt update` | `dnf check-update` | `apk update` | `pacman -Sy` | `zypper refresh` |
| Upgrade packages | `apt upgrade` | `dnf upgrade` | `apk upgrade` | `pacman -Syu` | `zypper update` |
| Install package | `apt install <pkg>` | `dnf install <pkg>` | `apk add <pkg>` | `pacman -S <pkg>` | `zypper install <pkg>` |
| Remove package | `apt remove <pkg>` | `dnf remove <pkg>` | `apk del <pkg>` | `pacman -Rns <pkg>` | `zypper remove <pkg>` |
| Search packages | `apt search <term>` | `dnf search <term>` | `apk search <term>` | `pacman -Ss <term>` | `zypper search <term>` |
| Package details | `apt show <pkg>` | `dnf info <pkg>` | `apk info <pkg>` | `pacman -Si <pkg>` | `zypper info <pkg>` |
| List installed | `apt list --installed` | `dnf list --installed` | `apk list --installed` | `pacman -Q` | `zypper se --installed-only` |
| Clean cache | `apt clean` | `dnf clean all` | `apk cache clean` | `pacman -Sc` | `zypper clean` |

> **Note:** On Fedora 41+ and modern RHEL-family distributions (RHEL 9/10, Rocky, AlmaLinux), **`dnf`** (with **DNF5** as the modern C++ rewrite) replaces legacy `yum` (which is now a symlink to `dnf`).

## APT (Debian / Ubuntu)

> **Tip:** Use `apt` for interactive terminal use (progress bars, cleaner output), and prefer **`apt-get`** in shell scripts and `Dockerfile`s because its CLI interface and output are guaranteed to remain stable.

### Installing, Upgrading & Removing

```bash
# Update the local package index
sudo apt update

# Upgrade installed packages
sudo apt upgrade

# Full upgrade (handles changing dependencies; may install or remove packages)
sudo apt full-upgrade

# Install a package
sudo apt install <package-name>

# Install without recommended packages (useful for minimal images)
sudo apt install --no-install-recommends <package-name>

# Remove a package (keeps configuration files)
sudo apt remove <package-name>

# Completely remove a package (including configuration files)
sudo apt purge <package-name>

# Remove unused dependency packages
sudo apt autoremove
```

### Querying & Troubleshooting

```bash
# Search for packages
apt search <search-term>

# Show package details
apt show <package-name>

# List installed packages
apt list --installed

# Show available versions of a package
apt list -a <package-name>

# Show package dependencies / reverse dependencies
apt depends <package-name>
apt rdepends <package-name>

# Clear the local package cache
sudo apt clean

# Fix broken dependencies
sudo apt --fix-broken install
```

## DNF (Fedora / RHEL / Rocky / Alma)

```bash
# Upgrade all installed packages
sudo dnf upgrade -y

# Install or remove a package
sudo dnf install <package-name>
sudo dnf remove <package-name>

# Find which package provides a specific file or command
dnf provides '*/dig'

# Remove unused dependencies and clean metadata cache
sudo dnf autoremove
sudo dnf clean all
```

## APK (Alpine Linux)

Commonly used in lightweight container images:

```bash
# Install a package without storing the local index cache (ideal for Dockerfiles)
apk add --no-cache curl git

# Remove a package
apk del curl
```
