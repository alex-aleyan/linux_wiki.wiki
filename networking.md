### Configuring static networking (for intra-networks only):

1. Disable **NetworkManager** if installed:

    ```
    service NetworkManager stop
    service NetworkManager status
    chkconfig NetworkManager off
    chkconfig NetworkManager --list
    ```
1. Restart the ''network'' service and make sure that the interface came up:

    ```
    chkconfig --level 2345  on
    chkconfig network --list
    service network restart
    ifconfig
    ```
1. Disable IP Tables:

    ```
    service iptables stop
    service iptables status
    chkconfig iptables off
    chkconfig iptables --list
    ```
1. Disable SElinux Tables:

    ```
    vim /etc/sysconfig/selinux
    SELINUX=disabled
    ```
1. Install rpcbind from CD:

    ```
    yum install nfs-utils rpcbind
    chkconfig rpcbind on
    service rpcbind start
    ```