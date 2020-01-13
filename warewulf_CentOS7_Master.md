export ntp_server=$hostname)

#### Disable firewall (interferes with warewulf)
* ```chkconfig firewalld disable```
* ```chkconfig firewalld off```
* ```chkconfig firewalld status```
* ```chkconfig firewalld --list```

#### install warewulf:
* ~~```yum -y install ohpc-base```~~
* ```yum -y install ohpc-warewulf```

#### Configure ntpd utility:
* ```systemctl enable ntpd.service```
* ```echo "server ${ntp_server}" >> /etc/ntp.conf```
* ```systemctl restart ntpd```

#### Configure nics, database, http and dhcp services:
* ```perl -pi -e "s/device = eth1/device = enp0s8/" /etc/warewulf/provision.conf111```
* ```perl -pi -e "s/^\s+disable\s+= yes/ disable = no/" /etc/xinetd.d/tftp```
* ```ifconfig ${sms_eth_internal} ${sms_ip} netmask ${internal_netmask} up```
* ```systemctl restart xinetd```
* ```systemctl enable mariadb.service```
* ```systemctl restart mariadb```
* ```systemctl enable httpd.service```
* ```systemctl restart httpd```
* ```systemctl enable dhcpd.service```

* ```
* ```
* ```
* ```
* ```
* ```
* ```
* ```
* ```
* ```
* ```
* ```
* ```

#### 
* ```
* ```
* ```