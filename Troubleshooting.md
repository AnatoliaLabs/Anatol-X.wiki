# Troubleshooting

This page covers basic checks for common problems.

> Anatol-X is still in development. Hardware compatibility and behavior
> may vary between images and computers.

## The USB drive does not appear in the boot menu

- Check that the ISO was written to the USB drive using an
  image-writing tool, rather than copied as an ordinary file.
- Try another USB port or USB drive.
- Check your computer manufacturer's instructions for opening the
  boot menu.
- If an image checksum was provided, verify the downloaded ISO.

Writing an image to a USB drive normally erases its contents. Back up
the drive before writing it again.

## The system does not boot with Secure Boot enabled

Liquorix kernels are not signed for standard Secure Boot. Depending on
your setup, you may need to disable Secure Boot or use a suitable custom
signing and enrollment setup.

Firmware settings differ between devices. Consult your manufacturer's
documentation before changing them.

## Wi-Fi, graphics, or audio does not work

First test the hardware in the live environment. Note:

- Your computer model
- The affected hardware
- The Anatol-X image version
- Any error messages
- Whether the problem occurs in the live environment, installed system,
  or both

Hardware support varies. Do not assume that a driver or firmware package
is safe to install without checking whether it matches your device.

## The installer shows an unexpected disk or partition

**Do not continue** if you are unsure which disk or partition will be
changed.

Check the disk names and capacities, review the installer summary, and
make sure important data is backed up. Selecting the wrong disk or
partition can erase data.

See the **Installation** wiki page for general guidance.

## APT reports a repository or signature error

Read the complete error message first. Check that your internet
connection is working and try refreshing the package information:

```bash
sudo apt update
```

If the error continues, report the message rather than disabling
signature verification or adding an unverified key.

## A Flatpak application is missing

Check installed applications:

```bash
flatpak list --app
```

Check configured system remotes:

```bash
flatpak remotes --system
```

A package or application being listed online does not guarantee that
it is installed in the image.

For installation examples, see the **Packages and Updates** wiki page.

## A Windows application does not run with Wine

Wine compatibility varies by application. Some software, games, and
anti-cheat systems may not work.

Check the application's compatibility information and requirements
before changing your system configuration.

## Reporting a problem

If the problem continues, please
[open an issue](https://github.com/AnatoliaLabs/Anatol-X/issues).

Include:

- The Anatol-X image version
- Your computer model and relevant hardware
- Whether you are using the live or installed system
- What you expected to happen
- What actually happened
- Steps to reproduce the problem
- Relevant error messages or screenshots

**Do not share passwords, private keys, access tokens, or other sensitive
information.** Review logs and screenshots before posting them.