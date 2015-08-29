Build a kernel for your B3 in minutes, using your `crossdev` PC!

## Prerequisites

This guide assumes that you have already set up `crossdev` and the [gentoo-b3](https://github.com/sakaki-/gentoo-b3-overlay) overlay on your PC, per [[these instructions|Set Up Your Gentoo PC for Cross-Compilation with crossdev]]. So, if you haven't yet, please do this first, before proceeding.

## Building a B3-Compatible Kernel

First, we need to download some kernel sources; you can use any that you like, but for simplicity, in this guide we'll use the standard gentoo-sources package (which contains the [kernel.org](https://www.kernel.org) sources, with Gentoo's standard patchset applied).

So, let's say you wanted 4.1.6, the version used in the current live USB image. You should issue the following to pull down the sources (note we use `--nodeps` here; we don't actually want to cross-emerge the `perl` etc. tools that'll be used to patch the sources, as you already have them in your native architecture (`amd64` or whatever) and they'll be called from there):
```
gentoo_pc ~ # PORTDIR_OVERLAY="/usr/local/portage-crossdev" ARCH="arm" armv5tel-softfloat-linux-gnueabi-emerge --ask --verbose --nodeps ~sys-kernel/gentoo-sources-4.1.6
```
This may take some time to complete, depending on the speed of your network connection.

> Note also that while this particular kernel version's ebuild (4.1.6) _was_ in the Gentoo repository at the time of writing, it may have been purged by the time you read this (Gentoo only keeps a subset of all available kernel versions as ebuilds at any point in time). In that case, simply use a more modern version. You can use a tool like `eix` to show all the currently available ebuild versions for a given package (such as `gentoo-sources`).

> Incidentally, the prefix use of `PORTDIR_OVERLAY` here is to avoid polluting the `/etc/portage/make.conf` file (since setting this variable is now deprecated, but is currently required for `crossdev`).

Now, go into the source directory (`crossdev` automatically keeps things separate from your normal sysroot, to avoid pollution):
```
gentoo_pc ~ #  cd /usr/armv5tel-softfloat-linux-gnueabi/usr/src/linux-4.1.6-gentoo
```
Grab a suitable starter config from somewhere, such as [the one used in this project](https://github.com/sakaki-/gentoo-on-b3/blob/master/configs/b3_live_usb_config) ^-^, save it to `.config`, and then run the `buildkernel-b3` script to build the kernel (see its [manpage](https://github.com/sakaki-/gentoo-on-b3/raw/master/reference/buildkernel-b3.pdf) for options - in particular, add `--usb`, if you want to build a kernel that is bootable from USB, rather than the B3's hard drive; `--menuconfig` if you'd like to change the configuration using the editor, at the start of the build; and `--custom-dts=<path_to_dts_file>` if you would like to specify a custom device tree source file, such as the [one used](https://github.com/sakaki-/gentoo-on-b3/raw/master/reference/kirkwood-b3-live-usb.dts) on the live USB (which turns the purple LED on during early boot)):
```
gentoo_pc linux-4.1.6-gentoo # cp <your config file> .config
gentoo_pc linux-4.1.6-gentoo # buildkernel-b3
```
This does a parallel `make`, so on a modern PC, it shoudn't take long (5-15 mins).

When done, you'll have a `deploy_root` directory, which will contain:
* a `lib` directory, with the modules and firmware for the kernel; and
* a `boot` directory, which will contain either:
    * a further `boot` subdirectory, containing `uImage`, `System.map`, and `config` files, if compiling for an HDD deployment (the default, where you did _not_ specify the `--usb` flag to `buildkernel-b3`, above); or
    * an `install` subdirectory, containing the `install.itb`, `System.map` and `config` files, if compiling for a USB deployment (where you _did_ specify the `--usb` flag to `buildkernel-b3`).

You can now simply copy these files over to the real root (on the B3's hard drive, or the live-USB, as appropriate), and you can try booting with your new kernel!

> The next time you invoke `buildkernel-b3` in the same directory (perhaps with a slightly altered configuration) it should be significantly faster, since most of the required components will be already compiled.

## Next Steps

Now that you have a functioning cross-compilation environment on your PC, why not hook it up to `distcc`? This will allow your B3 to leverage the power of your PC when performing local builds (for C and C++ compilation and header pre-processing), and makes it possible to use a source-based distribution like Gentoo without huge update times. See [[these instructions|Set Up Your crossdev PC for Distributed Compilation with distcc]] for details on how to proceed.
