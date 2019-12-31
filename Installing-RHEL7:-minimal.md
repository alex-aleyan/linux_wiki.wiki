1. Allocate 8 GB of disk space and install CenOS7 Minimal with all default settings.
1. Mount the CentOS7-x86_74-Everything-1908.iso but remember to disable CD-DRIVE boot option in the VirtualBox.
1. Before booting, add more storage to copy the rpms to.
1. add the lvm ([Creating LVM Logical Volumes ](https://github.com/alex-aleyan/linux_wiki/wiki/disk-partitioning-(pv,-vg,-lv))) and mount it at ```/opt```
1. Mount the DVD containing the repos: ```mount /dev/cdrom /media```
1. As a root user, copy the repos to a local directory: ```mkdir /opt/repos; cp -rpv /media/* /opt/repos```




