1. Controller

# sestatus

# setenforce 0

# vi /etc/selinux/config
 SELINUX=disabled

# reboot

# systemctl stop NetworkManager
# systemctl disable NetworkManager

# systemctl stop firewalld
# systemctl disable firewalld

# vi /etc/hosts
192.168.0.10 controller controller.example.com
192.168.0.11 compute compute.example.com

# vi /etc/sysconfig/network-script/ifcfg-ens33
BOOTPROTO=static
ONBOOT=yes
IPADDR=172.25.0.10
NETMASK=255.255.255.0
GATEWAY=172.25.0.2
DNS1=8.8.8.8

# vi /etc/sysconfig/network-script/ifcfg-ens34
BOOTPROTO=static
ONBOOT=yes
IPADDR=192.168.0.10
NETMASK=255.255.255.0

# chkconfig network on 

# systemctl restart network
# systemctl status network

2. Compute
# hostnamectl set-hostname compute.example.com

# vi /etc/sysconfig/network-script/ifcfg-ens33
BOOTPROTO=static
ONBOOT=yes
IPADDR=172.25.0.11
NETMASK=255.255.255.0
GATEWAY=172.25.0.2
DNS1=8.8.8.8

# vi /etc/sysconfig/network-script/ifcfg-ens34
BOOTPROTO=static
ONBOOT=yes
IPADDR=192.168.0.11
NETMASK=255.255.255.0

# chkconfig network on 

# systemctl restart network
# systemctl status network

# nslookup daum.net


3. Controller
# yum install -y centos-release-openstack-newton

※ 최신버전
# yum install -y https://rdoproject.org/repos/rdo-release.rpm

또는 

# yum install -y centos-release-openstack-newton

또는 

# yum install -y https://repos.fedorapeople.org/repos/openstack/openstack-newton/rdo-release-newton-5.noarch.rpm

(설치 가능 오픈스택 버전 확인 : https://repos.fedorapeople.org/repos/openstack/)


# yum update -y

# yum install -y openstack-packstack

# packstack --gen-answer-file /root/answers.txt

# vi /root/answers.txt
CONFIG_DEFAULT