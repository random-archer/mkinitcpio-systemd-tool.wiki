#### approach

unlock root disk and bring up system
inside [`systemd-nspawn` container](https://www.freedesktop.org/software/systemd/man/systemd-nspawn.html)

#### assumptions

* system has luks root, i.e.:
```
   /dev/sda1 -> /boot
   /dev/sda2 -> [swap]
   /dev/sda3 -> luks root
```

* system can boot `archiso` usb disk

#### recovery steps

* boot `archiso` usb disk as host

* review soon-to-be-container disk layout
```
lsblk
NAME     MAJ:MIN RM   SIZE RO TYPE  MOUNTPOINT
sda        8:0    0 232.9G  0 disk  
├─sda1     8:1    0   499M  0 part  /boot
├─sda2     8:2    0   4.9G  0 part  
└─sda3     8:3    0 227.5G  0 part  
```

* provide mount points on `archiso` host

```
mkdir -p /mnt/boot
mkdir -p /mnt/root
```

* unlock root partition on `archiso` host
```
cryptsetup luksOpen /dev/sda3 root
```

* prepare `boot` and `root` mounts for the container
```
mount /dev/sda1        /mnt/boot
mount /dev/mapper/root /mnt/root
```

* launch and enter system-to-recover in the machine container
```
systemd-nspawn --boot --bind=/mnt/boot:/boot --directory=/mnt/root
```

#### mkinitcpio rebuild steps

[read the manual and try again](https://github.com/random-archer/mkinitcpio-systemd-tool)
