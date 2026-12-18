# Packages and Updates

Anatol-X uses APT for Debian and Anatolia Labs packages. Flatpak and
Flathub are also configured in the current development image.

> **Development notice:** Package availability and system configuration
> may change between development images.

## APT packages

APT manages packages from configured Debian repositories and the
Anatol-X repository.

To refresh the package information:

```bash
sudo apt update
```

To review available upgrades:

```bash
apt list --upgradable
```

To upgrade installed APT packages:

```bash
sudo apt upgrade
```

Review the proposed changes before confirming. APT may request your
account password; the password will not be displayed as you type.

### Installing a package

To install an available package:

```bash
sudo apt install PACKAGE_NAME
```

Replace `PACKAGE_NAME` with the package you want to install.

### Searching for packages

```bash
apt search SEARCH_TERM
```

You can also browse the
[Anatol-X package repository](https://anatolialabs.github.io/anatol-x-apt/).

## Flatpak and Flathub

Flatpak can install applications independently of APT packages.
The current development image configures Flathub as a system remote.

To list configured system remotes:

```bash
flatpak remotes --system
```

To list installed Flatpak applications:

```bash
flatpak list --app
```

To search Flathub:

```bash
flatpak search APPLICATION_NAME
```

To install an application from Flathub for all users:

```bash
sudo flatpak install --system flathub APPLICATION_ID
```

Replace `APPLICATION_ID` with the correct application ID. Review the
requested permissions and changes before confirming.

To update system-wide Flatpak applications and runtimes:

```bash
sudo flatpak update --system
```

## ONLYOFFICE Desktop Editors

The current development image is configured to install **ONLYOFFICE
Desktop Editors** as a system Flatpak.

To check whether it is installed:

```bash
flatpak info --system org.onlyoffice.desktopeditors
```

## Application stores and updater

The current development image does not include **KDE Discover** or the
experimental **Anatol-X Updater** by default. APT and Flatpak remain
available.

A package being available in the Anatol-X repository does not
necessarily mean it is included in every image.

## Repository security

The Anatol-X APT repository is signed. APT verifies repository metadata
using the configured signing key.

Do not bypass signature checks to install packages. If you see a
signature or repository error, note the message and ask for help.

## Need help?

If a package operation fails, save the error message and
[open an issue](https://github.com/AnatoliaLabs/Anatol-X/issues).

Remove passwords, private keys, and personal information from any
logs or screenshots before sharing them.