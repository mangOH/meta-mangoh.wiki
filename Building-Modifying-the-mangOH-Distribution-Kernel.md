The meta-mangoh repository contains the mangOH project's Yocto layer for construction of the mangOH Yellow's embedded Linux distribution.

The steps below define the mechanism we used to build the mangOH distribution/kernel. In the embedded Linux world, the distribution is usually referred to as the rootfs and that, and the kernel are what we are building below. On mangOH, this rootfs/kernel runs from squashfs (i.e. a read-only rootfs). We are using Yocto to build our rootfs/kernel. Please familiarize yourself with the [Yocto development manuals]( https://www.yoctoproject.org/docs/archived-documents/) (we are currently on Yocto 2.5) and [Kernel development manuals](https://www.kernel.org/doc/html/latest/) before proceeding. Note, for mangOH development all one needs to do is follow the [mangOH Getting Started Guide](https://mangoh.io/mangoh-yellow-resources-getting-started) and then the [README.md of the primary mangOH github repository](https://github.com/mangOH/mangOH/blob/master/README.md). Modification of the distribution is needed only if you need to change the rootfs/kernel. For most kernel drivers one does not need built-in or loadable drivers built with the kernel, thus if you have a kernel driver that you need to add that can work successfully out of kernel, then just follow the development steps for mangOH and Legato development at https://docs.legato.io/latest/ and build your modules and place them in the proper .mdef and/or .sdef files and update the target as needed.

## Yocto Layering Note

We have used the layering mechanism with override's to the base kernel /rootfs with meta-mangoh to drive all of our changes. This is the output of the layering from bitbake for our build environment:

```
user@user-dev:/home/user/wp77/build_bin $ bitbake-layers show-layers
NOTE: Starting bitbake server...
layer path priority
==========================================================================
meta /home/user/wp77/poky/meta 5
meta-poky /home/user/wp77/poky/meta-poky 5
meta-yocto-bsp /home/user/wp77/poky/meta-yocto-bsp 5
meta-oe /home/user/wp77/meta-openembedded/meta-oe 6
meta-networking /home/user/wp77/meta-openembedded/meta-networking 5
meta-python /home/user/wp77/meta-openembedded/meta-python 7
meta-gplv2 /home/user/wp77/meta-gplv2 1
common /home/user/wp77/meta-swi/common 8
meta-swi-mdm9xxx /home/user/wp77/meta-swi/meta-swi-mdm9xxx 10
meta-swi-mdm9x28 /home/user/wp77/meta-swi/meta-swi-mdm9x28 11
common /home/user/wp77/meta-swi-extras/common 15
meta-swi-mdm9x28 /home/user/wp77/meta-swi-extras/meta-swi-mdm9x28 20
meta-mangoh /home/user/wp77/meta-mangoh 40
meta-swi-mdm9xxx-bin /home/user/wp77/meta-swi-extras/meta-swi-mdm9xxx-bin 18
meta-swi-mdm9x28-bin /home/user/wp77/meta-swi-extras/meta-swi-mdm9x28-bin 20
meta-swi-mdm9x28-wp-bin /home/user/wp77/meta-swi-extras/meta-swi-mdm9x28-wp-bin 30
```

We have added meta-mangoh as priority 40 (the last number on each layer's line) to allow its recipes to override all other layer recipes. Briefly, some of the layers are:

1. poky - the default recipes from the Yocto/Poky community
1. meta-openembedded - the default recipes from the openembedded community
1. meta-gplv2 - any GPL V2 licensed reipes
1. meta-swi - non proprietary licensed recipes from Sierra
1. meta-swi-extras - proprietary licensed recipes from Sierra - only src licensed customers will have source here - otherwise, it will be binaries.

To modify the mangoh distribution keep all your changes confined to meta-mangoh recipes as the other meta repositories and poky may change across upgrades to newer versions of Yocto, Qualcomm, or Sierra Wireless (SWI) changes. Finally, if you want to put all your changes in a new layer and thus you do not want to affected by mangOH release upgrades you would need to modify the top-level Makefile and meta-swi/build.sh to add your layer and then add your layer at the top level and override meta-mangoh with a higher priority than 40.

## Repository Structure

Our repository structure is decomposed into 4 git repositories:

1. [repo manifests for mangOH](https://github.com/mangOH/manifest) - manifest to pull in via repo/external gerrit and the base Sierra distribution that includes the base kernel, Legato, and rootfs, and meta-mangoh layer.
1. [meta-mangoh Yocto layer for WP77xx and WP76xx](https://github.com/mangOH/meta-mangoh) - a mangoh specific layer that adds all the mangOH specific changes on top of the base kernel and rootfs - note we are always using the Yocto overrides mechanism across layers to implement our modifications.
1. [Linux backports](https://github.com/mangOH/linux-backports) - a backports tree to pull in and generate the https://github.com/mangOH/linux-backports-generated tree that is actually used as an artifact in the build - i.e. this artifact is not directly used.
1. [backports source trees generated from our linux-backports repository](https://github.com/mangOH/linux-backports-generated) - used for Bluetooth and Cypress Wifi builds with the kernel/rootfs. [mangOH Yellow linux-backports-generated process]( https://github.com/mangOH/linux-backports-generated/blob/master/README.md) describes how to generate this tree

that are used to build the mangOH distribution/kernel. The steps to follow to build the distribution with no changes are (we are assuming that you are working on Linux, preferably Ubuntu based):

1. repo init based on target architecture (wp77/76) from [repo manifests for mangOH]( https://github.com/mangOH/manifest) and follow the README instructions
1. Start a leaf shell - such that the fwupdate command works.
1. From the top level Yocto directory do: fwupdate download build_{bin|src}tmp/deploy/images/swi-mdm9x28-wp/yocto_wp7{7.6}xx.4k.cwe 192.168.2.2 - this includes the rootfs. You can run swicwe to see components packaged in the cwe file.

## Build Process

A top-level Makefile is used to parse the target to build and look at the environment and decide on the target architecture (wp7{6|7}, wp85, ...) and then add many other options before calling into a meta-swi/build.sh script which converts all these options to bitbake options (see the Yocto development manuals) and then starts the build process. The Makefile has a couple of targets commonly used:

1. image_bin - if one has a binary only license for proprietary code then this is the only option to build for the target. Creates a build_bin directory at the top-level that stores all artifacts.
1. image_src - of one has a source license for proprietary code then this is also an option to build for the target. Creates a build_src directory at the top-level that stores all artifacts. This is an unlikely option for most users.
1. clean - blows away the build_{bin|src} directories.
1. toolchain_{bin|src} - to build the toolchain for the repo target you are in.
1. dev_{bin|src} - forks a bitbake development shell to allow to do commands such as:
   1. bitbake -c menuconfig -f linux-quic - to modify the Linux kernel .config for your build and then bitbake linux-quic -c diffconfig to generate a ".cfg" file to add a kernel config patch to meta-mangoh.
   1. See what bitbake environment variables are defined by bitbake -e linux-quic

If one has gone through the Yocto manuals one can use the 2 main Yocto recipes (linux-quic_git.bb & mdm9x28-image-minimal.bb) via bitbake tasks to manually build everything.  linux-quic_git.bb and all the .bbappend's build the core kernel/rootfs and mdm9x28-image-minimal.bb is used to package everything to ubifs & then squashfs (it uses the core poky minimal recipes to do its work). Security is used across both recipes via dm-verity.

## Modifying the Kernel

We had two kernel network subsystems (Bluetooth drivers for BlueZ 5.52 and Cypress Wifi) needing to use a newer kernel so we have leveraged the kernel backports system to generate as a recipe through the meta-mangoh after the regular Kernel config. Thus, if if you need a Kernel config mod that is not in Bluetooth or Wifi use bitbake menuconfig/diffconfig to generate a kernel ".cfg" patch and then add it to the [linux-quic recipe bbapend file](https://github.com/mangOH/meta-mangoh/blob/master/recipes-kernel/linux/linux-quic_git.bbappend) otherwise you will need to add the cfg patch to the [defconfig for mangoh-yellow](https://github.com/mangOH/linux-backports/blob/swi_4.14.y/backport/defconfigs/mangoh-yellow). To build the backport-generated tree is a long drawn out process as described in [mangOH Yellow linux-backports-generated process](https://github.com/mangOH/linux-backports-generated/blob/master/README.md) and is based on the kernel backports system described in [Kernel backports wiki](https://backports.wiki.kernel.org/). We have not written a recipe to automatically generate the backport-generated tree as an temporary artifact, though this possible, instead we have used the checked in backports-generated tree in [linux-backports-generated repository](https://github.com/mangOH/linux-backports-generated) in our build recipe on line 22 of the [backports recipe](https://github.com/mangOH/meta-mangoh/blob/master/recipes-kernel/backports/backports_4.14.bb). Please substitute this SRC_URI with your own generated backports tree as described in comments on lines 12 - 18 of the same file to modify Bluetooth or Cypress Wifi. To add kernel patches the same analogy exists: is it in the Bluetooth or Wifi subsystems then you need to generate the backports tree, otherwise add patches as seen in [linux-quic recipe bbapend file](https://github.com/mangOH/meta-mangoh/blob/master/recipes-kernel/linux/linux-quic_git.bbappend).

## Modifying the Rootfs

To modify the rootfs, with changes to an existing package you will need to identify which metadata repository holds the recipe to build that rootfs component and either modify the relevant files: files (if file mods) or the relevant recipe file with a .bbappend (if logic or config changes). Note many components are built hierarchically with a combination of recipes from poky to meta-swi to meta-mangoh, with each overriding each other based on priority, so you will have to decide where you want to make the change. We strongly suggest you stick to your own defined layer or to meta-mangoh so that you are not affected by all changes in the other lower layer metadata repositories during an upgrade.

Here is high-level diagram of the pieces that are used to build our mangOH distribution:

![](images/building.svg)
