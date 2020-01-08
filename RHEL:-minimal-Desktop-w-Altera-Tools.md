### Installing RHEL: minimal Desktop w Altera Tools
1. Allocate __8 GB__ of disk space and install CenOS7 Minimal with all default settings.
    1. Don't worry about space since we will add an LVM Volume and mount it at ```/opt``` where all the tools will be installed and user data will be stored.
1. Setup repos:
    1. Mount the __CentOS7-x86_74-Everything-1908.iso__ but remember to disable CD-DRIVE boot option in the VirtualBox.
    1. Before booting, add more storage to copy the rpms to.
    1. add and mount the __lvm__ at ```/opt``` (see Creating LVM Logical Volumes [here](https://github.com/alex-aleyan/linux_wiki/wiki/disk-partitioning-(pv,-vg,-lv))) and mount it at ```/opt```
    1. Mount the DVD containing the repos: ```mount /dev/cdrom /media```
    1. As a __root__ user, copy the repos to a local directory: ```mkdir /opt/repos; cp -rpv /media/* /opt/repos```
    1. install __createrepo__, __yum-config-manager__ (see __Add Repo__ [here](https://github.com/alex-aleyan/linux_wiki/wiki/yum-&-repos))
    1. make sure to disable all repos except the just added local one.
1. Install __VirtualBox Guest Additions__ in __Guest OS__ (CentOS7).
    1. Mount the __VBoxGuestAdditions\_<Version here must match the VM's Version>.iso__ as __Controller: SATA CDROM__ ```mkdir /media/guestadditions; mount /dev/sr1 /media/guestadditions```
    1. Run the ```VBoxLinuxAdditions.run``` to install the GuestAdditions; it may require these utilities to be installed first:
        1. ```yum install kernel-devel bzip2 gcc make perl```
    1. In ```Oracle VM VirtualBox Manager```, add the shared folders (set the checkmark for auto-mount).
1. Configure Proxy for webaccess by adding these lines to ```/etc/enviroment```:
    1. ```export  http_proxy="http://<your_proxy_here>:80```
    1. ```export https_proxy="https://<your_proxy_here>:80```
1. Configure GIT
1. Install Altera tools using [this](https://github.com/alex-aleyan/linux_wiki/wiki/altera-tools-installation) instructions.
    1. Centos7: Install minimal desktop by running ```install_minimal_desktop.sh``` which preforms:
        1. Installation of this packages:
            1. ```gnome-classic-session```
            1. ```gnome-terminal```
            1. ```nautilus-open-terminal```
            1. ```control-center```
        1. Installation of this groups (you might have to configure yum's groups; see __Work with the Groups__ [here](https://github.com/alex-aleyan/linux_wiki/wiki/yum-&-repos)): 
            1. ```X Window System```
            1. ```fonts``` 
        1. Re-configuring OS to boot gnome visual desktop.
    1. Follow [this](https://github.com/alex-aleyan/linux_wiki/wiki/altera-tools-installation) tutorial to install the Altera tools.


