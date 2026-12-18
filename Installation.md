# Installation

This page provides a general guide to installing Anatol-X using the
Calamares installer.

> **Development notice:** Anatol-X is still in development. Installer
> behavior and available options may change. The current image and
> installation process should be tested before being relied on for
> important work.

## Before installing

### 1. Back up your data

Back up important files to a separate device or location before
continuing.

> **Warning:** Selecting the wrong disk or partition can erase data.
> Read every installer screen carefully. If you are unsure, stop and
> review your options before applying changes.

### 2. Check compatibility

The current development image targets **amd64 / x86-64** computers.

Test the live environment first, especially your graphics, keyboard,
network connection, and storage devices.

Liquorix kernels are not signed for standard Secure Boot. You may need
to disable Secure Boot unless you use a suitable custom signing and
enrollment setup.

### 3. Prepare installation media

When an official image is available:

1. Download it from an official Anatol-X source.
2. Verify its checksum if one is provided.
3. Use a suitable image-writing tool to write the ISO to a USB drive.
4. Start the computer from that USB drive.

Writing an image to a USB drive normally erases the drive's existing
contents. Back up anything you want to keep first.

## Start the installer

1. Boot into the Anatol-X live environment.
2. Confirm that your essential hardware works.
3. Open the **Calamares installer** from the live desktop or application
   menu.
4. Follow the instructions shown on screen.

The exact labels and steps may differ between development images.

## During installation

Depending on the image and installer configuration, you may be asked to
review or select:

- Your language
- Your location and time zone
- Your keyboard layout
- The installation disk and partitioning options
- Your user account and password
- A summary of the selected changes

### Disk selection

Check the disk name, capacity, and any existing partitions carefully.

If you want to keep another operating system or existing files, make
sure you understand the selected partitioning option. Do not continue
if the installer proposes changes you do not intend to make.

> **Important:** Do not assume that an automatic partitioning option
> preserves existing data. Read the installer's description and summary.

## Review and install

Before confirming:

1. Recheck the selected disk and partitions.
2. Review the proposed changes in the installer summary.
3. Confirm only when you are certain the changes are correct.
4. Wait for the installation to finish.

Do not turn off the computer during installation.

## After installation

When the installer reports that it has finished:

1. Restart the computer if prompted.
2. Remove the installation USB when appropriate.
3. Start the installed system.
4. Check your network, graphics, audio, and other essential hardware.
5. Review available system updates.

For package information, visit the
[Anatol-X package repository](https://anatolialabs.github.io/anatol-x-apt/).

## If something goes wrong

Note any error message and, if possible, the step at which it appeared.
Then [open an issue](https://github.com/AnatoliaLabs/Anatol-X/issues)
with:

- The Anatol-X image version
- Your computer model or relevant hardware
- The steps you followed
- The error message or a screenshot

Do not include passwords, private keys, or other sensitive information.