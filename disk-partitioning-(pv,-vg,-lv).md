====To partition a drive:====
1. Quick Cheat Sheet:

    ```
    parted -l
    parted -> mklabel
    parted -> mkpart
    fdisk -l
    fdisk /dev/sdb
    sfdisk -d /dev/sda
    sfdisk -d /dev/sda | sfdisk --force /dev/sdb
    mkfs.ext4 /dev/sdb1
    ```