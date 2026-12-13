# Package Manager (APT)

Common `apt` commands for managing packages on Debian- and Ubuntu-based systems.

```bash
# 1. Install a package
sudo apt install <package-name>

# 2. Remove a package (keeps configuration files)
sudo apt remove <package-name>

# 3. Completely remove a package (including configuration files)
sudo apt purge <package-name>

# 4. Update the local package index
sudo apt update

# 5. Upgrade installed packages
sudo apt upgrade

# 6. Full upgrade (handles changing dependencies, may remove/install packages)
sudo apt full-upgrade

# 7. Show package details
apt show <package-name>

# 8. Search for packages
apt search <search-term>

# 9. List installed packages
apt list --installed

# 10. Clear the local package cache
sudo apt clean

# 11. Remove unused dependency packages
sudo apt autoremove

# 12. Fix broken dependencies
sudo apt --fix-broken install

# 13. Show available versions of a package
apt list -a <package-name>

# 14. Install a package without recommended packages
sudo apt install --no-install-recommends <package-name>

# 15. Show package dependencies
apt depends <package-name>

# 16. Show reverse dependencies (packages that depend on a package)
apt rdepends <package-name>
```
