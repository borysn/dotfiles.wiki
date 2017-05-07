# gentoo install

installation notes for gentoo OS

*systemd, lvm, uefi*

## notes

* **official** [gentoo handbook](https://wiki.gentoo.org/wiki/Handbook:Main_Page)
    - read thoroughly!
    - reference for everything gentoo!
* this setup is for my personal desktop & laptop
    - `/etc/**`, `/usr/**`, `/boot/**`
        - if you decide to copy everything
            - you'll want to step through all config files and make any necessary adjustments
    - there are install steps not explicitly stated
    - your system configuration may require other steps
    - again, always reference the **official** [gentoo handbook](https://wiki.gentoo.org/wiki/Handbook:Main_Page)

## prep

1. boot system rescue cd in efi mode
1. connect to network
    - `$ nmtui`
1. manually set date
    - `$ date MMDDHHMMYYYY`
1. download stage-3 tarball (current-stage3-amd64-systemd)
    - [gentoo mirrors](https://www.gentoo.org/downloads/mirrors)
        - US -> OSSU -> releases -> amd64 -> autobuilds
1. verify stage-3 tarball integriy
    - `$ openssl dgst -r -sha512 stage-3.tar.bz2`
    - `$ openssl dgst -r -whirlpool stage-3.tar.bz2`
    - `$ gpg --verify stage3.bz2.DIGESTS.asc`
        - may need to import gpg key
1. prepare drives
    - setup lvm vg for gentoo, and then root & home lv's (SSD's)
    - setup var, tmp partitions (spindles eat r/w costs for builds)
1. mount root to /mnt/gentoo
    - create & mount any secondary drives
        - i.e. var, tmp, home, ...
1. unpack stage3 tarball
    - `$ tar xjf ... --xattrs --numeric-owner -C /mnt/gentoo`
1. copy system config
    - `os/gentoo/desktop/etc/**`
    - can remove portage postsync eix script [file](../blob/master/os/gentoo/desktop/etc/portage/postsync.d/eix) for now
    - ignore any overlay errors for now
1. unmount all drives using [unmount script](../blob/master/os/gentoo/desktop/extra/mountgentoodrivesu)
    - `$ ./mountgentoodrivesu`

## install

1. remount all drives using [mount script](../blob/master/os/gentoo/desktop/extra/mountgentoodrives)
    - `$ ./mountgentoodrives`
1. chroot into gentoo install
    - `$ chroot /mnt/gentoo /bin/bash`
1. check date/time is correct
1. set system time to utc
    - `$ hwclock --systohc --utc`
1. update portage
    - sync
        - `$ emerge-webrsync && emerge --sync --quiet`
    - create `/usr/portage/distfiles` dir
        - copy jdk & jre tars (if necessary)
            - used for oracl jdk/jre
1. config locale
    - `$ nano -w /etc/locale.gen`
        - uncomment `en_US.UTF-8 UTF-8`
    - generate locale
        - `$ locale-gen`
    - `$ eselect locale list`
        - select en_US.utf8
1. building the kernel
    - install gentoo sources
        - `$ emerge gentoo-sources`
    - copy kernel config
        - [.config](../blob/master/os/gentoo/desktop/usr/src/linux/.config)
    - build kernel
        - first save moved config
            - `$ make menuconfig`
            - load .config file
            - save & exit
        - `$ make -j9 -l8 && make modules_install && make install`
1. initial world update for systemd
    - `$ emerge -a --update --deep --with-bdeps=y --newuse @world`
1. install some packages to aide in installation process
    1. `$ emerge neovim-pyhthon-client bash-completion`
    - if receiving an error saying `/usr/bin: file not recognized: Is a directory`
        - `$ unset path && source /etc/profile`
1. install required system applications/libraries
    - [sys app list](../blob/master/os/gentoo/desktop/extra/sysapplist)
    - `$ emerge -a $(< sysapplist)`
1. enable any required services
1. generate initramfs         
    - install genkernel-next
    - `$ genkernel --install initramfs`
1. bootloader
    - first unmerge systemd & emerge systemd-boot
    - `$ bootctl install`
    - unmerge systemd-boot & emerge systemd
1. set root password
    - `$ passwd`
1. add user
    - create group dev
        - `$ groupadd dev`
    - `$ useradd -M -d /home/USERNAME -U -G dev,wheel,video,audio,docker,input,plugdev,systemd-journal,portage,docker -s /bin/zsh USERNAME`
        - *the above command implies you already have your home dir stored somehwere*
    - set passwd
        - `$ passwd USERNAME`
1. wrap up
    - exit chroot
    - unmount all drive using unmount script
    - reboot

## post install

1. add overlays
    - `$ emerge layman`
    - `$ layman -a ...`
        - 0x4d4c betagarden dotnet fkmclane hossie petkovich steam-overlay vifino-overlay`
1. install required system applications/libraries
    - [user app list](../blob/master/os/gentoo/desktop/extra/userapplist)
        - `$ emerge -a $(< test)`
1. move portage postsync eix script back
    - `$ cp os/gentoo/desktop/etc/portage/postsync.d/eix /etc/portage/postsync.d/`

## questions, comments, concerns?
probably want to head on over to the **official** [gentoo handbook](https://wiki.gentoo.org/wiki/Handbook:Main_Page)