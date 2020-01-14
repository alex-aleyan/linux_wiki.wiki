export ntp_server=$hostname)

#### Disable firewall (interferes with warewulf)
* 
    ```
    chkconfig firewalld disable
    chkconfig firewalld off
    chkconfig firewalld status
    chkconfig firewalld --list
    ```
* 
    ```
    systemctl stop firewalld
    systemctl disable firewalld
    systemctl status firewalld
    ```
* ```perl -pi -e "s/SELINUX=enforcing/SELINUX=disabled/" /etc/selinux/config```

#### install warewulf:
* ```yum -y install ohpc-base```
* ```yum -y install ohpc-warewulf```

#### Configure ntpd utility:
* ```systemctl enable ntpd.service```
* ```echo "server 192.168.1.10" >> /etc/ntp.conf```
* ```systemctl restart ntpd```

#### Configure nics, database, http and dhcp services:
* ```sed -i "/network\ device\ =/c\network\ device\ =\ enp0s8" /etc/warewulf/provision.conf```
* ```sed -i "/disable\ =\ yes/c\disable\ =\ no" /etc/xinetd.d/tftp```
* ```ifconfig enp0s8 192.168/1.10 netmask 255.255.255.0 up```
    * vim /etc/sysconfig/network-scripts/ifcfg-enp0s8
        ```
        TYPE=Ethernet
        BROWSER_ONLY=no
        PROXY_METHOD=none
        BOOTPROTO=static
        NAME=enp0s8
        IPADDR=192.168.1.10
        NETMASK=255.255.255.0
        NM_CONTROLLED=no
        DEVICE=enp0s8
        ONBOOT=yes
        ```
* ```echo "DHCPDARGS="enp0s8";" >> /etc/dhcp/dhcpd.conf```
* ```systemctl restart xinetd```
* ```systemctl enable mariadb.service```
* ```systemctl restart mariadb```
* ```systemctl enable httpd.service```
* ```systemctl restart httpd```
* ```systemctl enable dhcpd.service```

#### Build BOS (Base OS) image ([other OS'](http://warewulf.lbl.gov/subprojects_components_plugins/vnfs.html))
* ```echo 'export CHROOT=/opt/ohpc/admin/images/centos7' >> /etc/bashrc```
* ```mkdir -p $CHROOT```
* ```wwmkchroot centos-7 $CHROOT```

#### Import Files:
* ```wwsh file import /etc/passwd```
* ```wwsh file import /etc/group```
* ```wwsh file import /etc/shadow```

#### Assemble bootstrap image:
* ```export WW_CONF=/etc/warewulf/bootstrap.conf```
* ```echo "drivers += updates/kernel/" >> $WW_CONF```
* ```echo "drivers += overlay" >> $WW_CONF```
* ```wwbootstrap $(uname -r)```
* ```wwvnfs --chroot $CHROOT```

#### Adding a node
* ```echo "GATEWAYDEV=enp0s8" > /etc/sysconfig/network```
* ```wwsh -y file import /etc/sysconfig/network```
* ```wwsh node new node01 --ipaddr=192.168.1.11 --hwaddr=<YOU_MAC_HERE> -D eth0```
* add this file to provision
    * Create this file
        ```
        DEVICE=eth0
        BOOTPROTO=static
        IPADDR=%{NETDEVS::ETH0::IPADDR}
        NETMASK=%{NETDEVS::ETH0::NETMASK}
        GATEWAY=%{NETDEVS::ETH0::GATEWAY}
        MTU=%{NETDEVS::ETH0::MTU}
        ONBOOT=yes
        ```
    * ```wwsh file import /path/to/that/file/ifcfg-eth0 --path=/etc/sysconfig/network-scripts/ifcfg-eth0```
    * ```wwsh provision set --fileadd=ifcfg-eth0 node01```
* 
    ```
    wwsh -y provision set node01" --vnfs=centos7 --bootstrap=$(uname -r) \
    --files=dynamic_hosts,passwd,group,shadow,network
    ```
* ```systemctl restart dhcpd```
* ```wwsh pxe update```