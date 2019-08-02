### To partition a drive: 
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

1. Locate the drive using ```ls -la /dev | grep sd.``` (look for devices named as **sda** or **sdb** or **sdc** which are partitioned as sda1, sda2...)
1. See if the drive is mounted by typing: ```mount``` 
1. See where it's mounted by typing: ```df -TH /dev/sda``` or ```mount``` if ```/dev``` contains **sdc1** and **sdc2** for example, it means the partitions of the drive are mounted. Unmount them using ```umount``` or ```umount -l```. 
1. optionally see the size of the filesystem 
    * ```df -TH```
    * ```du -sh /a_dir``` or ```du -ah /a_dir``` or ```du -s ./* | sort -n```
1. Partition the drive by launching the ```parted``` program: 
    * Type ```parted``` to launch the program (typing **End: -0** will partition it to the end of drive). 
    * Type ```print``` to list all drives and their partitions (you can also use ```fdisk -l``` to get a more detailed list).
    * Type ```mklabel gpt``` (> 2GB) or ```mklable msdos``` to make a label. 
    * Type ```mkpart``` to make a partition. Use enter/return key to skip all the settings except the **Partition Type**, **Start** and **End** (-0 will partition it to the end of drive):
        * ```mkpart primary ext4 0% 100%```
        * ```set 1 lvm <on|off>```
        * ```parted -s -a optimal mkpart primary 0% 100%```
1. Create a File System by typing: 
    * ```mkfs.ext4 /dev/sdc1```
    * ```mkfs -t ext4 /dev/sdc1```
1. Mount it by first creating a desired mount directory and then by typing ```mount /dev/sdc1 /media/stick_1```

### Create ISO using command line:
#### Method 1 (using dd command):
Make sure the source device is unmounted and perform next:

    dd if=/dev/sdc0 of=/cygdrive/c/Users/user01/Desktop/clonezilla.iso
    dd if=/dev/sda | ssh root@xxx.xxx.xxx.xxx 'dd of=/path/clonezilla.iso'
    dd if=/dev/sda | ssh root@xxx.xxx.xxx.xxx 'dd of=/dev/sdb'
  
#### Method 2 (using netcat command):
Source (tx): ```bzip2 -c /dev/sda | netcat 192.168.10.100 2222```
    
Destination (rx): ```netcat -p 2222 -l |bzip2 -d | dd of=/dev/sdb```
