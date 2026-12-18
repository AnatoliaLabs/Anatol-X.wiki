<div align="center">

<img src="https://raw.githubusercontent.com/AnatoliaLabs/Anatol-X/main/assets/logo.png" alt="Anatol-X logo" width="150">

# Welcome to the Anatol-X Wiki

**A desktop Linux experience built on Debian.**

[Website](https://anatolialabs.github.io/Anatol-X/) ·
[GitHub repository](https://github.com/AnatoliaLabs/Anatol-X) ·
[Report an issue](https://github.com/AnatoliaLabs/Anatol-X/issues)

</div>

---

## What is Anatol-X?

**Anatol-X** is a Linux distribution in development by Anatolia Labs.
It combines a Debian foundation with the KDE Plasma desktop and
applications for everyday computing.

The current development version is **Anatol-X 1.0 Pre-Release**.

> **Development notice:** Anatol-X is still under development.
> Features and packages may change, and development images may contain
> bugs. A public stable release is not yet available.

## At a glance

The current development image configuration is designed around:

- **Debian 13 Trixie** and **KDE Plasma 6**.
- The **Liquorix kernel**.
- **Calamares** for graphical installation.
- **APT** and **Flatpak**, with Flathub configured.
- **ONLYOFFICE Desktop Editors**, installed as a system Flatpak.
- **Wine**, including 32-bit and 64-bit support.
- Anatolia Labs applications and system packages.

These describe the current build configuration, not a guarantee that
every feature has been verified on all hardware.

## Getting started

Before testing a development image:

1. Back up important files.
2. Check that your computer uses the **amd64 / x86-64** architecture.
3. Test the live environment and hardware compatibility before installing.
4. Review the installation steps carefully, especially disk and partition
   selection.

> **Secure Boot:** Liquorix kernels are not signed for standard Secure
> Boot. You may need to disable Secure Boot unless you use a suitable
> custom signing and enrollment setup.

## Packages and updates

Anatol-X uses **APT** for Debian and Anatolia Labs packages. The Anatol-X
APT repository is signed so that APT can verify repository metadata.

Flatpak applications can be installed from **Flathub**. The current
development image does not include KDE Discover or the experimental
Anatol-X Updater by default.

- [Browse the Anatol-X package repository](https://anatolialabs.github.io/anatol-x-apt/)
- [View the package repository on GitHub](https://github.com/AnatoliaLabs/anatol-x-apt)

## Documentation

This wiki is being built. Planned guides include:

- Getting started and installation
- Packages and updates
- Applications
- Hardware compatibility
- Troubleshooting

## Feedback and support

Found a bug or have a suggestion? Please open an issue and include
relevant details, such as your hardware, the image version, and the
steps needed to reproduce the problem.

[Open an issue →](https://github.com/AnatoliaLabs/Anatol-X/issues)

Please remove passwords, private keys, and other sensitive information
before sharing logs or screenshots.

---

**Anatol-X** · Made by Anatolia Labs