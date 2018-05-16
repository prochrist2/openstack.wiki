[root@controller ~]# history
    9  sestatus
   10  setenforce 0
   11  vi /etc/selinux/config
   12  ifconfig
   13  systemctl stop firewalld
   14  systemctl stop NetworkManager
   15  systemctl disable firewalld
   16  systemctl disable NetworkManager
   17  vi /etc/hosts
   18  cd /etc/sysconfig/network-scripts/
   19  ls -l
   20  vi ifcfg-ens33
   21  vi ifcfg-ens34
   22  vi ifcfg-ens33
   23  sync;reboot
   24  sync;poweroff
   25  yum list libvirt*
   26  yum update -y libvirt*
   27  yum update -y
   28  ls -l var/run/yum.pid
   29  ls -l /var/run/yum.pid
   30  cat /var/run/yum.pid
   31  ps -ef | grep 2690
   32  kill -9 2690
   33  cat /var/run/yum.pid
   34  kill -9 2690
   35  yum update -y
   36  yum install -y centos-release-openstack-newton
   37  yum install -y centos-release-openstack-ocata
   38  yum update -y
   39  yum install -y openstack-packstack
   40  vi /root/answers.txt
   41  packstack --gen-answer-file /root/answers.txt
   42  vi /root/answers.txt
   43  packstack --answer-file /root/answers.txt
   44  history
[root@controller ~]# 



[root@compute ~]# history
    1  ping 8.8.8.8
    2  sync;reboot
    3  sync;poweroff
    4  exit;
    5  cd /etc/sysconfig/network-scripts/
    6  ls -l ifcfg-*
    7  vi ifcfg-ens33
    8  sync;poweroff
    9  sestatus
   10  setenforce 0
   11  vi /etc/selinux/config
   12  ifconfig
   13  systemctl stop firewalld
   14  systemctl stop NetworkManager
   15  systemctl disable firewalld
   16  systemctl disable NetworkManager
   17  vi /etc/hosts
   18  cd /etc/sysconfig/network-scripts/
   19  ls -l
   20  vi ifcfg-ens33
   21  vi ifcfg-ens34
   22  vi ifcfg-ens33
   23  sync;reboot
   24  sync;poweroff
   25  hostnamectl set-hostname compute
   26  vi /etc/sysconfig/network-scripts/ifcfg-ens33
   27  vi /etc/sysconfig/network-scripts/ifcfg-ens34
   28  systemctl restart network
   29  sync;poweroff
   30  yum list libvirt*
   31  yum update -y
   32  exit
   33  history
[root@compute]