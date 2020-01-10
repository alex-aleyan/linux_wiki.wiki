### HPC on CENTOS 7
* Links:
    * OHPC wiki: https://openhpc.community/downloads/
    * OHPC rpms: http://build.openhpc.community/OpenHPC:/1.3/
    * OHPC tars: http://build.openhpc.community/dist/
    * CentOS7 repo: http://mirror.centos.org/centos-7/7.7.1908/os/x86_64/
    * CentOS7 epel repo: http://mirror.team-cymru.com/epel/7/x86_64/

### Installation
* Start with minimal installation of CentOS7 (7.7 1908 is good).
* add **CentOS-7-x86_64-Everything-1908.iso** image as a local repo.
    * Remove all repose from ```/etc/yum.repos.d``` except **CentOS-Media.repo**
    * Mount the **CentOS-7-x86_64-Everything-1908.iso** at the location specified in **CentOS-Media.repo**:

        ```
        mount /dev/sr1 /etc/yum.repos.d/<location specified in CentOS-Media.repo>
        ```
    * Run ```yum repolist all``` to confirm successful installation of the repo.
* install: ```yum-utils vim```
* activate ethernet port via ```nmtui```
* configure proxy for yum:

    ```
    vim /etc/yum.conf
    proxy=http://<YOUR PROXY HERE>:8080
    ```
* ~~disable ```chkconfig firewalld off``` and selinux (```/etc/selinux/conf```)~~
* add these mirrors (remove the local repo once done with this step):
    * [```yum-config-manager --add-repo http://mirror.centos.org/centos-7/7.7.1908/os/x86_64/```](http://mirror.centos.org/centos-7/7.7.1908/os/x86_64/)
    * [```yum install https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm```](https://fedoraproject.org/wiki/EPEL)
    * [```yum install http://http://build.openhpc.community/OpenHPC:/1.3/CentOS_7/x86_64/ohpc-release-1.3-1.el7.x86_64.rpm```](http://build.openhpc.community/OpenHPC:/1.3/CentOS_7/x86_64/)
* (Optional) to install minimal Desktop:
    * ```yum install git redhat-lsb-core```
    * Download the **linux_wiki** repo and run ```install_minimal_desktop.sh```. See [This link](https://github.com/alex-aleyan/linux_wiki/wiki/RHEL:-minimal-Desktop-w-Altera-Tools) for more help.             