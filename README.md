Vibecoded slopshit to get GCC 16.2.1 on arch linux ARM

# GCC 16.2.1 for Arch Linux ARM (AArch64)

This recipe is based on Arch Linux ARM's [`core/gcc` update to
16.2.1+r23+gd564253eb6c8-1][recipe]. It pins GCC commit
`d564253eb6c859e266d3cae18e82fb4db9a88316` and retains the upstream
source checksums, three-stage bootstrap, and split packages.

## Build on Arch Linux ARM

On an up-to-date AArch64 Arch Linux ARM system, install the prerequisites and
run `makepkg` as a regular user:

```sh
sudo pacman -S --needed base-devel binutils doxygen gcc-d git libisl libmpc libxml2 python rust zstd
makepkg --nocheck --log
```

## Build on x86-64 Linux

Use `build-aarch64.sh` with Bubblewrap, a static `qemu-aarch64`, and a host
`binfmt_misc` registration for AArch64. The script uses `sudo -n` to set up
the guest and runs `makepkg` under your regular UID inside it.

Download the [Arch Linux ARM AArch64 root filesystem][rootfs] and its detached
signature. Verify the signature against the [Arch Linux ARM build system key][key],
then extract it as root:

```sh
mkdir -p .build/rootfs
sudo bsdtar -xpf ArchLinuxARM-aarch64-latest.tar.gz -C .build/rootfs
sudo chown root:root .build/rootfs
./build-aarch64.sh setup
JOBS=16 ./build-aarch64.sh build
```

The emulated build can take hours. Completed packages go in `packages/`;
`ROOTFS`, `QEMU_AARCH64`, and `JOBS` override the default root filesystem,
QEMU executable, and job count.

## Install the built packages

Verify the archives from this build using the included checksum manifest:

```sh
(cd packages && sha256sum -c SHA256SUMS)
```

On an up-to-date AArch64 Arch Linux ARM system, install the split packages
together so Pacman can resolve their matching-version dependencies:

```sh
sudo pacman -U packages/*.pkg.tar.xz
```

[recipe]: https://github.com/archlinuxarm/PKGBUILDs/tree/38093691afa21b42832d3d13e2af17cba7a699c6/core/gcc
[rootfs]: https://ca.us.mirror.archlinuxarm.org/os/ArchLinuxARM-aarch64-latest.tar.gz
[key]: https://archlinuxarm.org/about/package-signing
