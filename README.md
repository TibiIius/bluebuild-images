# BlueBuild Images

The successor to my old [os-images](https://github.com/TibiIius/os-images) repo. Uses [BlueBuild](https://blue-build.org/) under the hood.

I build images for multiple different desktops, but only ever use one at a time and thus cannot vouch for the others' reliability. Currently, I run the custom Niri image in this repo. Silverblue and Kinoite images are available but I cannot guarantee that they'll work properly.

The ucore image is meant for servers and rarely changes. I currently still use it, and know of at least one other person running it with no problems. I'll eventually jump off it but likely continue offering support.

## Installation

To rebase an existing atomic Fedora installation to the latest build:

- Rebase using bootc

```sh
  sudo bootc switch ghcr.io/tibiiius/$IMAGE_VARIANT:$DESIRED_TAG
```

- Reboot to complete the rebase:

```sh
  systemctl reboot
```

### Desktop images

Currently available image variants: `silverblue`, `kinoite`, `niri`. Depending on your hardware, you'll either want to use `-main` or `-nvidia`.

**The nvidia images use the new open source kernel modules, and thus don't support Pascal or below (GTX 1xxx or below).**

Tags: `latest` (most up-to-date major Fedora release), `gts` (one release behind). These are also available as pinned majors, e.g. `45`.

### Server

`ucore-hci` is the only available image. Depending on your hardware, you'll want to include `nvidia` in your tags. All images are built with OpenZFS support.

Tags: `stable-zfs` (default, stable CoreOS, OpenZFS support), `stable-zfs-nvidia-lts` (like the previous, but with LTS nvidia drivers).

**Don't use the `-nvidia-lts` tag with a modern nvidia card (Blackwell/RTX 5xxx and up). The drivers are legacy drivers to support Pascal and older (GTX 1xxx).**
