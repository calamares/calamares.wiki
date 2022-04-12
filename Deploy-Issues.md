# Deployer's Guide -- Known Issues

> These are (historically) documented known "gotchas" when deploying
> Calamares. Typically they are configuration issues and bugs in
> external tools used by Calamares during system installation.
>
> The "gotchas" are grouped by year, since they do tend to
> be tied to specific releases of other software and what was relevant
> in 2018 **probably** is no longer relevant today.

## 2022

### Debian GRUB + EFI

The Debian GRUB EFI packages ship a `grubx64.efi` file that has
`debian` hard-coded as the bootloader ID. This means that installing
the bootloader anywhere other than `/EFI/debian` will result in the
system booting to an emergency `GRUB>` prompt, rather than a working
system.

A workaround from the `GRUB>` prompt is to tell GRUB where to find
the rest of its configuration (this will start the menu normally,
but needs to be done at each reboot):

```
GRUB> configfile $cmdpath/grub.cfg
```

The solution is to configure Calamares with a suitable `bootloader.conf`
file. In particular, set *efiBootloaderId* to `debian`.

- [StackExchange post about GRUB $prefix](https://unix.stackexchange.com/questions/625776/how-to-set-the-default-prefix-for-grub-efi)


## 2021

### f2fs and btrfs interation

(*From issue #117, 2021-09-17*)

The `mkfs.f2fs` tool writes f2fs metadata onto a disk, but does not
erase btrfs metadata (at offset 64kiB on the disk) that was there
previously; other tools, including the Linux kernel, may still see
the disk as btrfs. An upstream bug report has been filed, but versions up to
1.14.0 are still affected.


## 2018

> The 2018 issues are all resolved by consistently updating other
> software to recent (in 2021) releases.

### xfsprogs 4.16 onward will fail grub install

(*From issue #960, 2018-05-21*)

If the root and /boot filesystems are created as XFS, xfsprogs 4.16 and later
use the *spinode* option by default, which will cause a grub-install failure
(unknown filesystem) later. As a workaround, disable *spinode* by default,
as noted in the issue.

### Systemd 237 and rsync

(*From issue #907, 2018-02-14*)

While unpacking the filesystem with rsync, an error message about *getpeergroups()* is displayed and unpacking fails:

```
Assertion 'fd' failed at ../src/basic/socket-util.c:1011, function getpeergroups(). Aborting.
rsync: [receiver] write error: Broken pipe (32)
rsync error: error in socket IO (code 10) at io.c(829) [receiver=3.1.2]

rsync: [sender] write error: Broken pipe (32)
rsync error: error in socket IO (code 10) at io.c(829) [sender=3.1.2]
```

This seems to have been fixed in later systemd versions.


### e2fsprogs 1.42.12 dumpe2fs segfault

There is critical issue involving KPMcore and e2fsprogs which breaks partitioning.
The solution is to **package and deploy e2fsprogs 1.42.13 or later**.

### e2fsprogs 1.43 ext4 default features

As of version 1.43 (including 1.43.1 and possibly later), e2fsprogs ships with different default `mke2fs` features for ext4 filesystems compared to 1.42.13 and earlier. These changes include the features `64bit` and `metadata_csum` being enabled in `/etc/mke2fs.conf`. This is not a problem on its own, however some bootloaders (including GRUB2) refuse to boot from a filesystem which was created with those flags enabled (see [this blog post by Rohan Garg](https://kshadeslayer.wordpress.com/2016/04/11/my-filesystem-has-too-many-bits/) for more information). Also be advised that e2fsck 1.42.13 and earlier fails when checking a filesystem with `metadata_csum` enabled.

To work around this issue, **please update your e2fsprogs 1.43 series package to ship a `mke2fs.conf` file without the features `64bit` and `metadata_csum`**, as it was in 1.42.13 and earlier.

Good:
```
ext4 = {
        features = has_journal,extent,huge_file,flex_bg,uninit_bg,dir_nlink,extra_isize
```
Bad:
```
ext4 = {
        features = has_journal,extent,huge_file,flex_bg,64bit,metadata_csum,dir_nlink,extra_isize
```

This issue will also affect any other installer or even a manual install, unless the application or the user explicitly disables those flags.


## 2014

> While the issue is old, dealing with automount behavior of the
> live system remains a relevant topic: some desktop environments
> do their **own** automount, so you may need to chase local
> configuration settings as well.

### systemd automount generators

As of late 2014, systemd supports automounting, presumably with the goal of
superseding `fstab`. Regardless of one's opinion on whether systemd should or
should not replace certain system components, this behavior of systemd has been
found to break Calamares in some occasions.

Namely, in some situations systemd keeps mounting swap partitions it finds
(`swapon`), even when the user (or Calamares) runs `swapoff` to unmount a swap
partition. For more information, see [Swap Activation by systemd on the Arch
Wiki](https://wiki.archlinux.org/index.php/swap#Activation_by_systemd). This
inconsistently breaks Calamares partitioning: Calamares needs to disable all
swap before performing partitioning operations on that disk, but then systemd
immediately turns swap partitions back on, which makes partitioning operations
fail. For best results, Calamares must have complete control over the mounted
status of all partitions. Any interference might lead to unpredictable behavior.

The specific culprits are `systemd-fstab-generator` and
`systemd-gpt-auto-generator`, both in `/usr/lib/systemd/system-generators`.

The first one, `systemd-fstab-generator`, looks for swap partitions in
`/etc/fstab` and keeps quickly remounting them when the user unmounts them. To
avoid this, simply **make sure that `/etc/fstab` contains no swap partitions**
on the live system.

The second one, `systemd-gpt-auto-generator`, only works on GPT partition
tables. It monitors all the disks with a GPT disklabel and promptly performs a
`swapon` on any partition of type 82 (Linux swap) it can find. It can be
disabled by linking that file to `/dev/null`, either in
`/usr/lib/systemd/system-generators` (invasive) or by adding
a the symlink to `/etc/systemd/system-generators` (less invasive).
This is very ugly, but apparently that's someone's idea of making it
configurable, see
[bug report](https://bugs.freedesktop.org/show_bug.cgi?id=87230),
[commit](https://cgit.freedesktop.org/systemd/systemd/commit/?id=e801700e9a) and
[documentation](https://www.freedesktop.org/software/systemd/man/systemd-gpt-auto-generator.html).
If you test this symlink solution on a running system,
don't forget to `systemctl daemon-reload`.

Please note that this systemd peculiarity only affects the live system. On the
target system, you are free to configure systemd however you like with no impact
on Calamares.


