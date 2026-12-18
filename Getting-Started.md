# Getting Started

This guide introduces Anatol-X and explains what to check before trying
a development image.

> **Development notice:** Anatol-X is still in development. Images may
> contain bugs, and features or packages may change. A public stable
> release is not yet available.

## What is Anatol-X?

Anatol-X is a Debian-based Linux distribution developed by Anatolia Labs.
The current development version is **Anatol-X 1.0 Pre-Release**.

The development configuration combines:

- Debian 13 Trixie
- KDE Plasma 6
- The Liquorix kernel
- Calamares graphical installer
- APT and Flatpak
- Wine support

For an overview, visit the [Wiki Home](https://github.com/AnatoliaLabs/Anatol-X/wiki).

## Before you begin

### Check your hardware

The current development image targets **amd64 / x86-64** computers.

Hardware compatibility can vary. When testing a live image, check:

- Graphics and display resolution
- Keyboard and touchpad
- Wi-Fi and Bluetooth
- Audio
- Storage devices
- Suspend and resume, if needed

A successful boot does not guarantee that every feature works on every
computer.

### Back up important data

Before installing any operating system, back up important files to a
separate device or location.

Installing an operating system or changing partitions can result in
data loss if the wrong disk or option is selected.

### Check Secure Boot

Liquorix kernels are not signed for standard Secure Boot. You may need
to disable Secure Boot unless you use a suitable custom signing and
enrollment setup.

The location of this setting varies by computer manufacturer. Consult
your device documentation before changing firmware settings.

## Downloading Anatol-X

A public stable release is not yet available.

When an image is ready for public use, download information will be
shared on the [Anatol-X website](https://anatolialabs.github.io/Anatol-X/).

Only download images from official project sources. If a checksum is
provided with an image, verify it before writing the image to a USB drive.

## Trying the live environment

After obtaining an official image and writing it to a USB drive with a
suitable image-writing tool:

1. Start your computer from the USB drive using its boot menu.
2. Wait for the Anatol-X live environment to load.
3. Test your hardware and explore the desktop.
4. If you decide to install, read the installation guide first.

Starting the live environment does not by itself install the system.
However, avoid making changes to internal disks unless you understand
their effects.

## Packages and applications

Anatol-X uses **APT** for Debian and Anatolia Labs packages. Flatpak and
Flathub are also configured in the current development image.

Browse available Anatolia Labs packages:

- [Anatol-X package repository](https://anatolialabs.github.io/anatol-x-apt/)
- [Package repository on GitHub](https://github.com/AnatoliaLabs/anatol-x-apt)

## Need help?

If you encounter a problem, please
[open an issue](https://github.com/AnatoliaLabs/Anatol-X/issues).

Include your hardware details, the image version, and the steps needed
to reproduce the problem. Remove passwords, private keys, and other
sensitive information before sharing logs or screenshots.