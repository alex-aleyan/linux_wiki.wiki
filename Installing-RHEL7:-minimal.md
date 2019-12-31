1. Allocate 8 GB of disk space and install CenOS7 Minimal with all default settings.
1. Mount the CentOS7-x86_74-Everything-1908.iso but remember to disable CD-DRIVE boot option in the VirtualBox.
1. Before booting, add more storage to copy the rpms to.
1. add the lvm (see Creating LVM Logical Volumes [here](https://github.com/alex-aleyan/linux_wiki/wiki/disk-partitioning-(pv,-vg,-lv))) and mount it at ```/opt```
1. Mount the DVD containing the repos: ```mount /dev/cdrom /media```
1. As a root user, copy the repos to a local directory: ```mkdir /opt/repos; cp -rpv /media/* /opt/repos```
1. install createrepo, yum-config-manager (see Add Repo [here](https://github.com/alex-aleyan/linux_wiki/wiki/yum-&-repos))
1. make sure to disable all repos except the local one




