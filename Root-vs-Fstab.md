Based on [issue 62](https://github.com/random-archer/mkinitcpio-systemd-tool/issues/62)

**To All**: to clarify the "root= vs fstab" issue:

1. `systemd` [bootup sequence](https://www.freedesktop.org/software/systemd/man/bootup.html#Bootup%20in%20the%20Initial%20RAM%20Disk%20(initrd)) requires that `sysroot.mount` <br/>
mount unit is defined by someone, somewhere

2. there are 3 ways to define `sysroot.mount`:

**A**. auto-magically, with `root=` + [fstab-generator](https://www.freedesktop.org/software/systemd/man/systemd-fstab-generator.html)  
```
kernel-cmdline: root=... ---> fstab-gen ---> /run/systemd/generator/sysroot.mount
```

**B**. auto-magically, with `/etc/fstab` + [fstab-generator](https://www.freedesktop.org/software/systemd/man/systemd-fstab-generator.html)
```
[initramfs]/etc/fstab ---> fstab-gen ---> /run/systemd/generator/sysroot.mount
```

**C**. manually, with user-provided [mount unit file](https://www.freedesktop.org/software/systemd/man/systemd.mount.html) with a name `sysroot.mount`
```
[initramfs]/etc/systemd/system/sysroot.mount
```

3. **A-vs-B-vs-C** have different set of available features, (which also keeps changing over time);<br/>
**A** is more limited, **B** is more complete, and only **C** is the "real form", <br/>
which allows complete control over [mount unit file](https://www.freedesktop.org/software/systemd/man/systemd.mount.html)

4. in order to understand "how much magic" is done by `fstab-generator`, <br/>
you have to study [fstab-generator.c](https://github.com/systemd/systemd/blob/master/src/fstab-generator/fstab-generator.c)

5. usage examples:

**A**. that is what yourselves describe above about your various setups

**B**. that is what this project recommends in [src/fstab](https://github.com/random-archer/mkinitcpio-systemd-tool/blob/master/src/fstab)

**C**. that is what is used by [Case: Sysroot on Btrfs](https://github.com/random-archer/mkinitcpio-systemd-tool/wiki/Case:-Sysroot-on-Btrfs)
