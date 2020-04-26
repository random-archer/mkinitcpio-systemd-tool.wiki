How to re-build `initramfs` after an `mkinitcpio` configuration error resulted in a broken boot?

#### Approach

* unlock crypto root disk and bring system up inside [`systemd-nspawn` container](https://wiki.archlinux.org/index.php/systemd-nspawn), then re-build

* use only `systemd-nspawn`: non-`systemd` containers, such as `chroot` are not supported

#### Assumptions

* system has [luks root](https://wiki.archlinux.org/index.php/Dm-crypt/Encrypting_an_entire_system), 
for example:
<details>

```
   /dev/sda1 -> /boot
   /dev/sda2 -> [swap]
   /dev/sda3 -> [luks root]
```
</details>

* system can boot form [`archiso` usb disk](https://wiki.archlinux.org/index.php/USB_flash_installation_media)

#### Recovery Steps

* boot into `archiso` usb disk as host

* review soon-to-be-container disk layout
```
lsblk
```
<details>

```
NAME     MAJ:MIN RM   SIZE RO TYPE  MOUNTPOINT
sda        8:0    0 232.9G  0 disk  
├─sda1     8:1    0   499M  0 part  
├─sda2     8:2    0   4.9G  0 part  
└─sda3     8:3    0 227.5G  0 part  
```
</details>

* unlock `root` partition form `archiso` host
```
cryptsetup luksOpen /dev/sda3 root
```

* prepare `boot` and `root` mounts for the container
```
mkdir -p /mnt/{boot,root}
mount /dev/sda1 /mnt/boot
mount /dev/mapper/root /mnt/root
```

* launch and enter system-to-recover inside the [machine container](https://wiki.archlinux.org/index.php/systemd-nspawn)
```
systemd-nspawn --boot --bind=/mnt/boot:/boot --directory=/mnt/root
```

#### `mkinitcpio` Rebuild Steps

* [read the manual](https://github.com/random-archer/mkinitcpio-systemd-tool/blob/master/README.md)
* [study the units](https://github.com/random-archer/mkinitcpio-systemd-tool/tree/master/src)
* and try again
