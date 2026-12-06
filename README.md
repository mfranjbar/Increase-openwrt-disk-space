# Increase OpenWrt Disk Space

Convert the original USB extroot setup script to an installable APK package for OpenWrt 25.12+.

## APK package

Current package version: `1.0.0-r1`.

The package installs the `exroot` command and declares the required USB, ext4, block-mount, and partitioning packages as dependencies.

Installing the APK does **not** repartition the USB drive. Run the command manually only when you intend to configure extroot:

```sh
exroot
```

**Warning:** Running `exroot` repartitions `/dev/sda` with GPT and formats `/dev/sda1` as ext4. All existing data and partitions on that USB drive will be destroyed. Disconnect other USB storage devices first and make sure `/dev/sda` is the intended drive.

## Install

Download the APK for OpenWrt 25.12 from the [latest GitHub Release](https://github.com/mfranjbar/Increase-openwrt-disk-space/releases/latest), then install it:

```sh
apk add --allow-untrusted ./exroot-1.0.0-r1.apk
```

The package is architecture-independent; its runtime dependencies are resolved by the router's configured OpenWrt repositories.

## Build

GitHub Actions builds the APK using the OpenWrt 25.12.6 SDK for `ath79/generic` and publishes it as a GitHub Release when changes are pushed to `main`.

## Original project

The extroot procedure is based on the original work by [AmirHossein Choghaei](https://github.com/amirhosseinchoghaei/Increase-openwrt-disk-space).
