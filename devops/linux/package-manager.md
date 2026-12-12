# Package manager

```bash
# 1. Install a Package
sudo apt install <package-name>

# 2. Remove a Package
sudo apt remove <package-name>

# 3. Completely Remove a Package (including configuration files)
sudo apt purge <package-name>

# 4. Update the Package List
sudo apt update

# 5. Upgrade Installed Packages
sudo apt upgrade

# 6. Full Upgrade (Dist-Upgrade)
sudo apt full-upgrade

# 7. Check Package Details
apt show <package-name>

# 8. Search for Packages
apt search <search-term>

# 9. List Installed Packages
apt list --installed

# 10. Clean the Package Cache
sudo apt clean

# 11. Remove Unused Packages
sudo apt autoremove

# 12. Fix Broken Dependencies
sudo apt --fix-broken install

# 13. Show Available Versions of a Package
apt list -a <package-name>

# 14. Update Package Cache Without Installing or Upgrading
sudo apt update --no-install-recommends

# 15. Show Package Dependencies
apt depends <package-name>

# 16. Show Reverse Dependencies (Which Packages Depend on a Package)
apt rdepends <package-name>

```
