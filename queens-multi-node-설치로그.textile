[busan@controller ~]$ su -
Password: 
Last login: Sat May 19 04:43:36 KST 2018 on pts/0
[root@controller ~]# ping 8.8.8.8
PING 8.8.8.8 (8.8.8.8) 56(84) bytes of data.
64 bytes from 8.8.8.8: icmp_seq=1 ttl=128 time=39.8 ms
^C
--- 8.8.8.8 ping statistics ---
1 packets transmitted, 1 received, 0% packet loss, time 0ms
rtt min/avg/max/mdev = 39.839/39.839/39.839/0.000 ms
[root@controller ~]# yum install -y centos-release-openstack-queens
Loaded plugins: fastestmirror, langpacks
Existing lock /var/run/yum.pid: another copy is running as pid 2579.
Another app is currently holding the yum lock; waiting for it to exit...
  The other application is: PackageKit
    Memory :  82 M RSS (568 MB VSZ)
    Started: Fri May 25 08:39:55 2018 - 01:31 ago
    State  : Sleeping, pid: 2579
^C

Exiting on user cancel.
[root@controller ~]# 
[root@controller ~]# kill -9 2579
[root@controller ~]# yum install -y centos-release-openstack-queens
BDB2053 Freeing read locks for locker 0x144: 2579/139867301787456
BDB2053 Freeing read locks for locker 0x146: 2579/139867301787456
Loaded plugins: fastestmirror, langpacks
Loading mirror speeds from cached hostfile
 * base: ftp.tsukuba.wide.ad.jp
 * extras: ftp.tsukuba.wide.ad.jp
 * updates: ftp.tsukuba.wide.ad.jp
Resolving Dependencies
--> Running transaction check
---> Package centos-release-openstack-queens.x86_64 0:1-1.el7.centos will be installed
--> Processing Dependency: centos-release-qemu-ev for package: centos-release-openstack-queens-1-1.el7.centos.x86_64
--> Processing Dependency: centos-release-ceph-luminous for package: centos-release-openstack-queens-1-1.el7.centos.x86_64
--> Running transaction check
---> Package centos-release-ceph-luminous.noarch 0:1.0-1.el7.centos will be installed
--> Processing Dependency: centos-release-storage-common for package: centos-release-ceph-luminous-1.0-1.el7.centos.noarch
---> Package centos-release-qemu-ev.noarch 0:1.0-3.el7.centos will be installed
--> Processing Dependency: centos-release-virt-common for package: centos-release-qemu-ev-1.0-3.el7.centos.noarch
--> Running transaction check
---> Package centos-release-storage-common.noarch 0:1-2.el7.centos will be installed
---> Package centos-release-virt-common.noarch 0:1-1.el7.centos will be installed
--> Finished Dependency Resolution

Dependencies Resolved

================================================================================
 Package                           Arch     Version              Repository
                                                                           Size
================================================================================
Installing:
 centos-release-openstack-queens   x86_64   1-1.el7.centos       extras   5.3 k
Installing for dependencies:
 centos-release-ceph-luminous      noarch   1.0-1.el7.centos     extras   4.1 k
 centos-release-qemu-ev            noarch   1.0-3.el7.centos     extras    11 k
 centos-release-storage-common     noarch   1-2.el7.centos       extras   4.5 k
 centos-release-virt-common        noarch   1-1.el7.centos       extras   4.5 k

Transaction Summary
================================================================================
Install  1 Package (+4 Dependent packages)

Total download size: 29 k
Installed size: 23 k
Downloading packages:
(1/5): centos-release-ceph-luminous-1.0-1.el7.centos.noarc | 4.1 kB   00:00     
(2/5): centos-release-storage-common-1-2.el7.centos.noarch | 4.5 kB   00:00     
(3/5): centos-release-openstack-queens-1-1.el7.centos.x86_ | 5.3 kB   00:00     
(4/5): centos-release-virt-common-1-1.el7.centos.noarch.rp | 4.5 kB   00:00     
(5/5): centos-release-qemu-ev-1.0-3.el7.centos.noarch.rpm  |  11 kB   00:00     
--------------------------------------------------------------------------------
Total                                               39 kB/s |  29 kB  00:00     
Running transaction check
Running transaction test
Transaction test succeeded
Running transaction
  Installing : centos-release-virt-common-1-1.el7.centos.noarch             1/5 
  Installing : centos-release-qemu-ev-1.0-3.el7.centos.noarch               2/5 
  Installing : centos-release-storage-common-1-2.el7.centos.noarch          3/5 
  Installing : centos-release-ceph-luminous-1.0-1.el7.centos.noarch         4/5 
  Installing : centos-release-openstack-queens-1-1.el7.centos.x86_64        5/5 
  Verifying  : centos-release-storage-common-1-2.el7.centos.noarch          1/5 
  Verifying  : centos-release-openstack-queens-1-1.el7.centos.x86_64        2/5 
  Verifying  : centos-release-virt-common-1-1.el7.centos.noarch             3/5 
  Verifying  : centos-release-qemu-ev-1.0-3.el7.centos.noarch               4/5 
  Verifying  : centos-release-ceph-luminous-1.0-1.el7.centos.noarch         5/5 

Installed:
  centos-release-openstack-queens.x86_64 0:1-1.el7.centos                       

Dependency Installed:
  centos-release-ceph-luminous.noarch 0:1.0-1.el7.centos                        
  centos-release-qemu-ev.noarch 0:1.0-3.el7.centos                              
  centos-release-storage-common.noarch 0:1-2.el7.centos                         
  centos-release-virt-common.noarch 0:1-1.el7.centos                            

Complete!
[root@controller ~]# yum repolist
Loaded plugins: fastestmirror, langpacks
Loading mirror speeds from cached hostfile
 * base: ftp.tsukuba.wide.ad.jp
 * extras: ftp.tsukuba.wide.ad.jp
 * updates: ftp.tsukuba.wide.ad.jp
centos-ceph-luminous                                     | 2.9 kB     00:00     
centos-openstack-queens                                  | 2.9 kB     00:00     
centos-qemu-ev                                           | 2.9 kB     00:00     
(1/3): centos-qemu-ev/7/x86_64/primary_db                  |  44 kB   00:00     
(2/3): centos-ceph-luminous/7/x86_64/primary_db            | 115 kB   00:01     
(3/3): centos-openstack-queens/x86_64/primary_db           | 902 kB   00:10     
repo id                               repo name                          status
base/7/x86_64                         CentOS-7 - Base                      9,911
centos-ceph-luminous/7/x86_64         CentOS-7 - Ceph Luminous               174
centos-openstack-queens/x86_64        CentOS-7 - OpenStack queens        2,072+2
centos-qemu-ev/7/x86_64               CentOS-7 - QEMU EV                      55
extras/7/x86_64                       CentOS-7 - Extras                      303
updates/7/x86_64                      CentOS-7 - Updates                     626
repolist: 13,141
[root@controller ~]# yum update -y
Loaded plugins: fastestmirror, langpacks
Loading mirror speeds from cached hostfile
 * base: ftp.tsukuba.wide.ad.jp
 * extras: ftp.tsukuba.wide.ad.jp
 * updates: ftp.tsukuba.wide.ad.jp
Resolving Dependencies
--> Running transaction check
---> Package NetworkManager.x86_64 1:1.10.2-13.el7 will be updated
---> Package NetworkManager.x86_64 1:1.10.2-14.el7_5 will be an update
---> Package NetworkManager-adsl.x86_64 1:1.10.2-13.el7 will be updated
---> Package NetworkManager-adsl.x86_64 1:1.10.2-14.el7_5 will be an update
---> Package NetworkManager-glib.x86_64 1:1.10.2-13.el7 will be updated
---> Package NetworkManager-glib.x86_64 1:1.10.2-14.el7_5 will be an update
---> Package NetworkManager-libnm.x86_64 1:1.10.2-13.el7 will be updated
---> Package NetworkManager-libnm.x86_64 1:1.10.2-14.el7_5 will be an update
---> Package NetworkManager-ppp.x86_64 1:1.10.2-13.el7 will be updated
---> Package NetworkManager-ppp.x86_64 1:1.10.2-14.el7_5 will be an update
---> Package NetworkManager-team.x86_64 1:1.10.2-13.el7 will be updated
---> Package NetworkManager-team.x86_64 1:1.10.2-14.el7_5 will be an update
---> Package NetworkManager-tui.x86_64 1:1.10.2-13.el7 will be updated
---> Package NetworkManager-tui.x86_64 1:1.10.2-14.el7_5 will be an update
---> Package NetworkManager-wifi.x86_64 1:1.10.2-13.el7 will be updated
---> Package NetworkManager-wifi.x86_64 1:1.10.2-14.el7_5 will be an update
---> Package adwaita-gtk2-theme.x86_64 0:3.22.2-1.el7 will be updated
---> Package adwaita-gtk2-theme.x86_64 0:3.22.2-2.el7_5 will be an update
---> Package augeas-libs.x86_64 0:1.4.0-5.el7 will be updated
---> Package augeas-libs.x86_64 0:1.4.0-5.el7_5.1 will be an update
---> Package ca-certificates.noarch 0:2017.2.20-71.el7 will be updated
---> Package ca-certificates.noarch 0:2018.2.22-70.0.el7_5 will be an update
---> Package centos-release.x86_64 0:7-5.1804.el7.centos will be updated
---> Package centos-release.x86_64 0:7-5.1804.el7.centos.2 will be an update
---> Package e2fsprogs.x86_64 0:1.42.9-11.el7 will be updated
---> Package e2fsprogs.x86_64 0:1.42.9-12.el7_5 will be an update
---> Package e2fsprogs-libs.x86_64 0:1.42.9-11.el7 will be updated
---> Package e2fsprogs-libs.x86_64 0:1.42.9-12.el7_5 will be an update
---> Package firefox.x86_64 0:52.7.3-1.el7.centos will be updated
---> Package firefox.x86_64 0:52.8.0-1.el7.centos will be an update
---> Package gnome-themes-standard.x86_64 0:3.22.2-1.el7 will be updated
---> Package gnome-themes-standard.x86_64 0:3.22.2-2.el7_5 will be an update
---> Package gnome-tweak-tool.noarch 0:3.22.0-1.el7 will be updated
---> Package gnome-tweak-tool.noarch 0:3.22.0-2.el7_5 will be an update
---> Package gtk-update-icon-cache.x86_64 0:3.22.26-3.el7 will be updated
---> Package gtk-update-icon-cache.x86_64 0:3.22.26-4.el7_5 will be an update
---> Package gtk3.x86_64 0:3.22.26-3.el7 will be updated
---> Package gtk3.x86_64 0:3.22.26-4.el7_5 will be an update
---> Package gtk3-immodule-xim.x86_64 0:3.22.26-3.el7 will be updated
---> Package gtk3-immodule-xim.x86_64 0:3.22.26-4.el7_5 will be an update
---> Package iptables.x86_64 0:1.4.21-24.el7 will be updated
---> Package iptables.x86_64 0:1.4.21-24.1.el7_5 will be an update
---> Package java-1.8.0-openjdk.x86_64 1:1.8.0.171-7.b10.el7 will be updated
---> Package java-1.8.0-openjdk.x86_64 1:1.8.0.171-8.b10.el7_5 will be an update
---> Package java-1.8.0-openjdk-headless.x86_64 1:1.8.0.171-7.b10.el7 will be updated
---> Package java-1.8.0-openjdk-headless.x86_64 1:1.8.0.171-8.b10.el7_5 will be an update
---> Package kernel.x86_64 0:3.10.0-862.3.2.el7 will be installed
---> Package kernel-tools.x86_64 0:3.10.0-862.2.3.el7 will be updated
---> Package kernel-tools.x86_64 0:3.10.0-862.3.2.el7 will be an update
---> Package kernel-tools-libs.x86_64 0:3.10.0-862.2.3.el7 will be updated
---> Package kernel-tools-libs.x86_64 0:3.10.0-862.3.2.el7 will be an update
---> Package libcacard.x86_64 40:2.5.2-2.el7 will be updated
---> Package libcacard.x86_64 40:2.5.2-2.1.el7 will be an update
---> Package libcom_err.x86_64 0:1.42.9-11.el7 will be updated
---> Package libcom_err.x86_64 0:1.42.9-12.el7_5 will be an update
---> Package libepoxy.x86_64 0:1.3.1-1.el7 will be updated
---> Package libepoxy.x86_64 0:1.3.1-2.el7_5 will be an update
---> Package libgcc.x86_64 0:4.8.5-28.el7 will be updated
---> Package libgcc.x86_64 0:4.8.5-28.el7_5.1 will be an update
---> Package libgomp.x86_64 0:4.8.5-28.el7 will be updated
---> Package libgomp.x86_64 0:4.8.5-28.el7_5.1 will be an update
---> Package libibverbs.x86_64 0:15-6.el7 will be updated
---> Package libibverbs.x86_64 0:15-7.el7_5 will be an update
---> Package librados2.x86_64 1:0.94.5-2.el7 will be updated
---> Package librados2.x86_64 2:12.2.5-0.el7 will be an update
--> Processing Dependency: liblttng-ust.so.0()(64bit) for package: 2:librados2-12.2.5-0.el7.x86_64
---> Package librbd1.x86_64 1:0.94.5-2.el7 will be updated
---> Package librbd1.x86_64 2:12.2.5-0.el7 will be an update
---> Package librdmacm.x86_64 0:15-6.el7 will be updated
---> Package librdmacm.x86_64 0:15-7.el7_5 will be an update
---> Package libss.x86_64 0:1.42.9-11.el7 will be updated
---> Package libss.x86_64 0:1.42.9-12.el7_5 will be an update
---> Package libstdc++.x86_64 0:4.8.5-28.el7 will be updated
---> Package libstdc++.x86_64 0:4.8.5-28.el7_5.1 will be an update
---> Package libvirt-daemon.x86_64 0:3.9.0-14.el7_5.2 will be updated
---> Package libvirt-daemon.x86_64 0:3.9.0-14.el7_5.5 will be an update
---> Package libvirt-daemon-config-network.x86_64 0:3.9.0-14.el7_5.2 will be updated
---> Package libvirt-daemon-config-network.x86_64 0:3.9.0-14.el7_5.5 will be an update
---> Package libvirt-daemon-driver-interface.x86_64 0:3.9.0-14.el7_5.2 will be updated
---> Package libvirt-daemon-driver-interface.x86_64 0:3.9.0-14.el7_5.5 will be an update
---> Package libvirt-daemon-driver-network.x86_64 0:3.9.0-14.el7_5.2 will be updated
---> Package libvirt-daemon-driver-network.x86_64 0:3.9.0-14.el7_5.5 will be an update
---> Package libvirt-daemon-driver-nodedev.x86_64 0:3.9.0-14.el7_5.2 will be updated
---> Package libvirt-daemon-driver-nodedev.x86_64 0:3.9.0-14.el7_5.5 will be an update
---> Package libvirt-daemon-driver-nwfilter.x86_64 0:3.9.0-14.el7_5.2 will be updated
---> Package libvirt-daemon-driver-nwfilter.x86_64 0:3.9.0-14.el7_5.5 will be an update
---> Package libvirt-daemon-driver-qemu.x86_64 0:3.9.0-14.el7_5.2 will be updated
---> Package libvirt-daemon-driver-qemu.x86_64 0:3.9.0-14.el7_5.5 will be an update
---> Package libvirt-daemon-driver-secret.x86_64 0:3.9.0-14.el7_5.2 will be updated
---> Package libvirt-daemon-driver-secret.x86_64 0:3.9.0-14.el7_5.5 will be an update
---> Package libvirt-daemon-driver-storage.x86_64 0:3.9.0-14.el7_5.2 will be updated
---> Package libvirt-daemon-driver-storage.x86_64 0:3.9.0-14.el7_5.5 will be an update
---> Package libvirt-daemon-driver-storage-core.x86_64 0:3.9.0-14.el7_5.2 will be updated
---> Package libvirt-daemon-driver-storage-core.x86_64 0:3.9.0-14.el7_5.5 will be an update
---> Package libvirt-daemon-driver-storage-disk.x86_64 0:3.9.0-14.el7_5.2 will be updated
---> Package libvirt-daemon-driver-storage-disk.x86_64 0:3.9.0-14.el7_5.5 will be an update
---> Package libvirt-daemon-driver-storage-gluster.x86_64 0:3.9.0-14.el7_5.2 will be updated
---> Package libvirt-daemon-driver-storage-gluster.x86_64 0:3.9.0-14.el7_5.5 will be an update
---> Package libvirt-daemon-driver-storage-iscsi.x86_64 0:3.9.0-14.el7_5.2 will be updated
---> Package libvirt-daemon-driver-storage-iscsi.x86_64 0:3.9.0-14.el7_5.5 will be an update
---> Package libvirt-daemon-driver-storage-logical.x86_64 0:3.9.0-14.el7_5.2 will be updated
---> Package libvirt-daemon-driver-storage-logical.x86_64 0:3.9.0-14.el7_5.5 will be an update
---> Package libvirt-daemon-driver-storage-mpath.x86_64 0:3.9.0-14.el7_5.2 will be updated
---> Package libvirt-daemon-driver-storage-mpath.x86_64 0:3.9.0-14.el7_5.5 will be an update
---> Package libvirt-daemon-driver-storage-rbd.x86_64 0:3.9.0-14.el7_5.2 will be updated
---> Package libvirt-daemon-driver-storage-rbd.x86_64 0:3.9.0-14.el7_5.5 will be an update
---> Package libvirt-daemon-driver-storage-scsi.x86_64 0:3.9.0-14.el7_5.2 will be updated
---> Package libvirt-daemon-driver-storage-scsi.x86_64 0:3.9.0-14.el7_5.5 will be an update
---> Package libvirt-daemon-kvm.x86_64 0:3.9.0-14.el7_5.2 will be updated
---> Package libvirt-daemon-kvm.x86_64 0:3.9.0-14.el7_5.5 will be an update
---> Package libvirt-libs.x86_64 0:3.9.0-14.el7_5.2 will be updated
---> Package libvirt-libs.x86_64 0:3.9.0-14.el7_5.5 will be an update
---> Package mariadb-libs.x86_64 1:5.5.56-2.el7 will be updated
---> Package mariadb-libs.x86_64 3:10.1.20-2.el7 will be an update
--> Processing Dependency: mariadb-common(x86-64) = 3:10.1.20-2.el7 for package: 3:mariadb-libs-10.1.20-2.el7.x86_64
---> Package net-snmp-libs.x86_64 1:5.7.2-32.el7 will be updated
---> Package net-snmp-libs.x86_64 1:5.7.2-33.el7_5.2 will be an update
---> Package nspr.x86_64 0:4.17.0-1.el7 will be updated
---> Package nspr.x86_64 0:4.19.0-1.el7_5 will be an update
---> Package nss.x86_64 0:3.34.0-4.el7 will be updated
---> Package nss.x86_64 0:3.36.0-5.el7_5 will be an update
---> Package nss-softokn.x86_64 0:3.34.0-2.el7 will be updated
---> Package nss-softokn.x86_64 0:3.36.0-5.el7_5 will be an update
---> Package nss-softokn-freebl.x86_64 0:3.34.0-2.el7 will be updated
---> Package nss-softokn-freebl.x86_64 0:3.36.0-5.el7_5 will be an update
---> Package nss-sysinit.x86_64 0:3.34.0-4.el7 will be updated
---> Package nss-sysinit.x86_64 0:3.36.0-5.el7_5 will be an update
---> Package nss-tools.x86_64 0:3.34.0-4.el7 will be updated
---> Package nss-tools.x86_64 0:3.36.0-5.el7_5 will be an update
---> Package nss-util.x86_64 0:3.34.0-2.el7 will be updated
---> Package nss-util.x86_64 0:3.36.0-1.el7_5 will be an update
---> Package openldap.x86_64 0:2.4.44-13.el7 will be updated
---> Package openldap.x86_64 0:2.4.44-15.el7_5 will be an update
---> Package python-coverage.x86_64 0:3.6-0.5.b3.el7 will be obsoleted
---> Package python-ipaddress.noarch 0:1.0.16-2.el7 will be updated
---> Package python-ipaddress.noarch 0:1.0.16-3.el7 will be an update
---> Package python-perf.x86_64 0:3.10.0-862.2.3.el7 will be updated
---> Package python-perf.x86_64 0:3.10.0-862.3.2.el7 will be an update
---> Package python-setuptools.noarch 0:0.9.8-7.el7 will be obsoleted
---> Package python-six.noarch 0:1.9.0-2.el7 will be obsoleted
---> Package python2-coverage.x86_64 0:4.4.1-1.el7 will be obsoleting
---> Package python2-setuptools.noarch 0:22.0.5-1.el7 will be obsoleting
---> Package python2-six.noarch 0:1.10.0-9.el7 will be obsoleting
---> Package qemu-img.x86_64 10:1.5.3-156.el7 will be obsoleted
---> Package qemu-img-ev.x86_64 10:2.10.0-21.el7_5.3.1 will be obsoleting
---> Package qemu-kvm.x86_64 10:1.5.3-156.el7 will be obsoleted
---> Package qemu-kvm-common.x86_64 10:1.5.3-156.el7 will be obsoleted
---> Package qemu-kvm-common-ev.x86_64 10:2.10.0-21.el7_5.3.1 will be obsoleting
---> Package qemu-kvm-ev.x86_64 10:2.10.0-21.el7_5.3.1 will be obsoleting
---> Package radvd.x86_64 0:1.9.2-9.el7 will be updated
---> Package radvd.x86_64 0:1.9.2-9.el7_5.4 will be an update
---> Package rasdaemon.x86_64 0:0.4.1-32.el7 will be updated
---> Package rasdaemon.x86_64 0:0.4.1-33.1.el7_5 will be an update
---> Package rdma-core.x86_64 0:15-6.el7 will be updated
---> Package rdma-core.x86_64 0:15-7.el7_5 will be an update
---> Package rsyslog.x86_64 0:8.24.0-16.el7 will be updated
---> Package rsyslog.x86_64 0:8.24.0-16.el7_5.4 will be an update
---> Package sos.noarch 0:3.5-6.el7.centos will be updated
---> Package sos.noarch 0:3.5-7.el7.centos will be an update
---> Package spice-server.x86_64 0:0.14.0-2.el7 will be updated
---> Package spice-server.x86_64 0:0.14.0-2.el7_5.3 will be an update
--> Running transaction check
---> Package lttng-ust.x86_64 0:2.10.0-1.el7 will be installed
--> Processing Dependency: liburcu-cds.so.6()(64bit) for package: lttng-ust-2.10.0-1.el7.x86_64
--> Processing Dependency: liburcu-bp.so.6()(64bit) for package: lttng-ust-2.10.0-1.el7.x86_64
---> Package mariadb-common.x86_64 3:10.1.20-2.el7 will be installed
--> Processing Dependency: /etc/my.cnf for package: 3:mariadb-common-10.1.20-2.el7.x86_64
--> Running transaction check
---> Package mariadb-config.x86_64 3:10.1.20-2.el7 will be installed
---> Package mariadb-libs.x86_64 1:5.5.56-2.el7 will be updated
---> Package mariadb-libs.x86_64 1:5.5.56-2.el7 will be updated
---> Package userspace-rcu.x86_64 0:0.10.0-3.el7 will be installed
--> Finished Dependency Resolution

Dependencies Resolved

================================================================================
 Package                            Arch   Version                Repository
                                                                           Size
================================================================================
Installing:
 kernel                             x86_64 3.10.0-862.3.2.el7     updates  46 M
 python2-coverage                   x86_64 4.4.1-1.el7            centos-openstack-queens
                                                                          248 k
     replacing  python-coverage.x86_64 3.6-0.5.b3.el7
 python2-setuptools                 noarch 22.0.5-1.el7           centos-openstack-queens
                                                                          485 k
     replacing  python-setuptools.noarch 0.9.8-7.el7
 python2-six                        noarch 1.10.0-9.el7           centos-openstack-queens
                                                                           31 k
     replacing  python-six.noarch 1.9.0-2.el7
 qemu-img-ev                        x86_64 10:2.10.0-21.el7_5.3.1 centos-qemu-ev
                                                                          1.2 M
     replacing  qemu-img.x86_64 10:1.5.3-156.el7
 qemu-kvm-common-ev                 x86_64 10:2.10.0-21.el7_5.3.1 centos-qemu-ev
                                                                          1.1 M
     replacing  qemu-kvm-common.x86_64 10:1.5.3-156.el7
 qemu-kvm-ev                        x86_64 10:2.10.0-21.el7_5.3.1 centos-qemu-ev
                                                                          2.9 M
     replacing  qemu-kvm.x86_64 10:1.5.3-156.el7
Updating:
 NetworkManager                     x86_64 1:1.10.2-14.el7_5      updates 1.7 M
 NetworkManager-adsl                x86_64 1:1.10.2-14.el7_5      updates 158 k
 NetworkManager-glib                x86_64 1:1.10.2-14.el7_5      updates 1.2 M
 NetworkManager-libnm               x86_64 1:1.10.2-14.el7_5      updates 1.3 M
 NetworkManager-ppp                 x86_64 1:1.10.2-14.el7_5      updates 163 k
 NetworkManager-team                x86_64 1:1.10.2-14.el7_5      updates 161 k
 NetworkManager-tui                 x86_64 1:1.10.2-14.el7_5      updates 235 k
 NetworkManager-wifi                x86_64 1:1.10.2-14.el7_5      updates 191 k
 adwaita-gtk2-theme                 x86_64 3.22.2-2.el7_5         updates 128 k
 augeas-libs                        x86_64 1.4.0-5.el7_5.1        updates 355 k
 ca-certificates                    noarch 2018.2.22-70.0.el7_5   updates 392 k
 centos-release                     x86_64 7-5.1804.el7.centos.2  updates  24 k
 e2fsprogs                          x86_64 1.42.9-12.el7_5        updates 699 k
 e2fsprogs-libs                     x86_64 1.42.9-12.el7_5        updates 167 k
 firefox                            x86_64 52.8.0-1.el7.centos    updates  83 M
 gnome-themes-standard              x86_64 3.22.2-2.el7_5         updates 2.8 M
 gnome-tweak-tool                   noarch 3.22.0-2.el7_5         updates 274 k
 gtk-update-icon-cache              x86_64 3.22.26-4.el7_5        updates  27 k
 gtk3                               x86_64 3.22.26-4.el7_5        updates 4.4 M
 gtk3-immodule-xim                  x86_64 3.22.26-4.el7_5        updates  16 k
 iptables                           x86_64 1.4.21-24.1.el7_5      updates 432 k
 java-1.8.0-openjdk                 x86_64 1:1.8.0.171-8.b10.el7_5
                                                                  updates 246 k
 java-1.8.0-openjdk-headless        x86_64 1:1.8.0.171-8.b10.el7_5
                                                                  updates  32 M
 kernel-tools                       x86_64 3.10.0-862.3.2.el7     updates 6.2 M
 kernel-tools-libs                  x86_64 3.10.0-862.3.2.el7     updates 6.2 M
 libcacard                          x86_64 40:2.5.2-2.1.el7       centos-qemu-ev
                                                                           22 k
 libcom_err                         x86_64 1.42.9-12.el7_5        updates  41 k
 libepoxy                           x86_64 1.3.1-2.el7_5          updates 196 k
 libgcc                             x86_64 4.8.5-28.el7_5.1       updates 101 k
 libgomp                            x86_64 4.8.5-28.el7_5.1       updates 156 k
 libibverbs                         x86_64 15-7.el7_5             updates 224 k
 librados2                          x86_64 2:12.2.5-0.el7         centos-ceph-luminous
                                                                          2.8 M
 librbd1                            x86_64 2:12.2.5-0.el7         centos-ceph-luminous
                                                                          1.1 M
 librdmacm                          x86_64 15-7.el7_5             updates  61 k
 libss                              x86_64 1.42.9-12.el7_5        updates  45 k
 libstdc++                          x86_64 4.8.5-28.el7_5.1       updates 303 k
 libvirt-daemon                     x86_64 3.9.0-14.el7_5.5       updates 851 k
 libvirt-daemon-config-network      x86_64 3.9.0-14.el7_5.5       updates 175 k
 libvirt-daemon-driver-interface    x86_64 3.9.0-14.el7_5.5       updates 220 k
 libvirt-daemon-driver-network      x86_64 3.9.0-14.el7_5.5       updates 389 k
 libvirt-daemon-driver-nodedev      x86_64 3.9.0-14.el7_5.5       updates 221 k
 libvirt-daemon-driver-nwfilter     x86_64 3.9.0-14.el7_5.5       updates 243 k
 libvirt-daemon-driver-qemu         x86_64 3.9.0-14.el7_5.5       updates 714 k
 libvirt-daemon-driver-secret       x86_64 3.9.0-14.el7_5.5       updates 210 k
 libvirt-daemon-driver-storage      x86_64 3.9.0-14.el7_5.5       updates 173 k
 libvirt-daemon-driver-storage-core x86_64 3.9.0-14.el7_5.5       updates 404 k
 libvirt-daemon-driver-storage-disk x86_64 3.9.0-14.el7_5.5       updates 182 k
 libvirt-daemon-driver-storage-gluster
                                    x86_64 3.9.0-14.el7_5.5       updates 182 k
 libvirt-daemon-driver-storage-iscsi
                                    x86_64 3.9.0-14.el7_5.5       updates 179 k
 libvirt-daemon-driver-storage-logical
                                    x86_64 3.9.0-14.el7_5.5       updates 183 k
 libvirt-daemon-driver-storage-mpath
                                    x86_64 3.9.0-14.el7_5.5       updates 177 k
 libvirt-daemon-driver-storage-rbd  x86_64 3.9.0-14.el7_5.5       updates 184 k
 libvirt-daemon-driver-storage-scsi x86_64 3.9.0-14.el7_5.5       updates 179 k
 libvirt-daemon-kvm                 x86_64 3.9.0-14.el7_5.5       updates 173 k
 libvirt-libs                       x86_64 3.9.0-14.el7_5.5       updates 4.1 M
 mariadb-libs                       x86_64 3:10.1.20-2.el7        centos-openstack-queens
                                                                          643 k
 net-snmp-libs                      x86_64 1:5.7.2-33.el7_5.2     updates 749 k
 nspr                               x86_64 4.19.0-1.el7_5         updates 127 k
 nss                                x86_64 3.36.0-5.el7_5         updates 835 k
 nss-softokn                        x86_64 3.36.0-5.el7_5         updates 315 k
 nss-softokn-freebl                 x86_64 3.36.0-5.el7_5         updates 222 k
 nss-sysinit                        x86_64 3.36.0-5.el7_5         updates  62 k
 nss-tools                          x86_64 3.36.0-5.el7_5         updates 514 k
 nss-util                           x86_64 3.36.0-1.el7_5         updates  78 k
 openldap                           x86_64 2.4.44-15.el7_5        updates 355 k
 python-ipaddress                   noarch 1.0.16-3.el7           centos-openstack-queens
                                                                           34 k
 python-perf                        x86_64 3.10.0-862.3.2.el7     updates 6.2 M
 radvd                              x86_64 1.9.2-9.el7_5.4        updates  85 k
 rasdaemon                          x86_64 0.4.1-33.1.el7_5       updates  93 k
 rdma-core                          x86_64 15-7.el7_5             updates  48 k
 rsyslog                            x86_64 8.24.0-16.el7_5.4      updates 607 k
 sos                                noarch 3.5-7.el7.centos       updates 410 k
 spice-server                       x86_64 0.14.0-2.el7_5.3       updates 402 k
Installing for dependencies:
 lttng-ust                          x86_64 2.10.0-1.el7           centos-ceph-luminous
                                                                          245 k
 mariadb-common                     x86_64 3:10.1.20-2.el7        centos-openstack-queens
                                                                           63 k
 mariadb-config                     x86_64 3:10.1.20-2.el7        centos-openstack-queens
                                                                           26 k
 userspace-rcu                      x86_64 0.10.0-3.el7           centos-ceph-luminous
                                                                           93 k

Transaction Summary
================================================================================
Install   7 Packages (+4 Dependent packages)
Upgrade  73 Packages

Total size: 220 M
Total download size: 18 M
Downloading packages:
No Presto metadata available for centos-ceph-luminous
No Presto metadata available for centos-qemu-ev
No Presto metadata available for centos-openstack-queens
Delta RPMs reduced 659 k of updates to 124 k (81% saved)
(1/20): libstdc++-4.8.5-28.el7_4.8.5-28.el7_5.1.x86_64.drp |  66 kB   00:00     
(2/20): augeas-libs-1.4.0-5.el7_1.4.0-5.el7_5.1.x86_64.drp |  58 kB   00:00     
(3/20): libvirt-daemon-driver-nodedev-3.9.0-14.el7_5.5.x86 | 221 kB   00:00     
(4/20): libvirt-daemon-kvm-3.9.0-14.el7_5.5.x86_64.rpm     | 173 kB   00:00     
warning: /var/cache/yum/x86_64/7/centos-qemu-ev/packages/libcacard-2.5.2-2.1.el7.x86_64.rpm: Header V4 RSA/SHA1 Signature, key ID 61e8806c: NOKEY
Public key for libcacard-2.5.2-2.1.el7.x86_64.rpm is not installed
(5/20): libcacard-2.5.2-2.1.el7.x86_64.rpm                 |  22 kB   00:00     
(6/20): kernel-tools-libs-3.10.0-862.3.2.el7.x86_64.rpm    | 6.2 MB   00:01     
warning: /var/cache/yum/x86_64/7/centos-ceph-luminous/packages/librbd1-12.2.5-0.el7.x86_64.rpm: Header V4 RSA/SHA1 Signature, key ID e451e5b5: NOKEY
Public key for librbd1-12.2.5-0.el7.x86_64.rpm is not installed
(7/20): librbd1-12.2.5-0.el7.x86_64.rpm                    | 1.1 MB   00:05     
warning: /var/cache/yum/x86_64/7/centos-openstack-queens/packages/mariadb-config-10.1.20-2.el7.x86_64.rpm: Header V4 RSA/SHA1 Signature, key ID 764429e6: NOKEY
Public key for mariadb-config-10.1.20-2.el7.x86_64.rpm is not installed
(8/20): mariadb-config-10.1.20-2.el7.x86_64.rpm            |  26 kB   00:00     
(9/20): lttng-ust-2.10.0-1.el7.x86_64.rpm                  | 245 kB   00:00     
(10/20): mariadb-common-10.1.20-2.el7.x86_64.rpm           |  63 kB   00:01     
(11/20): mariadb-libs-10.1.20-2.el7.x86_64.rpm             | 643 kB   00:01     
(12/20): python-ipaddress-1.0.16-3.el7.noarch.rpm          |  34 kB   00:00     
(13/20): python2-coverage-4.4.1-1.el7.x86_64.rpm           | 248 kB   00:00     
(14/20): python2-six-1.10.0-9.el7.noarch.rpm               |  31 kB   00:00     
(15/20): librados2-12.2.5-0.el7.x86_64.rpm                 | 2.8 MB   00:08     
(16/20): python2-setuptools-22.0.5-1.el7.noarch.rpm        | 485 kB   00:02     
(17/20): qemu-kvm-common-ev-2.10.0-21.el7_5.3.1.x86_64.rpm | 1.1 MB   00:04     
(18/20): qemu-img-ev-2.10.0-21.el7_5.3.1.x86_64.rpm        | 1.2 MB   00:04     
(19/20): userspace-rcu-0.10.0-3.el7.x86_64.rpm             |  93 kB   00:01     
(20/20): qemu-kvm-ev-2.10.0-21.el7_5.3.1.x86_64.rpm        | 2.9 MB   00:09     
--------------------------------------------------------------------------------
Total                                              799 kB/s |  18 MB  00:22     
Retrieving key from file:///etc/pki/rpm-gpg/RPM-GPG-KEY-CentOS-SIG-Cloud
Importing GPG key 0x764429E6:
 Userid     : "CentOS Cloud SIG (http://wiki.centos.org/SpecialInterestGroup/Cloud) <security@centos.org>"
 Fingerprint: 736a f511 6d9c 40e2 af6b 074b f9b9 fee7 7644 29e6
 Package    : centos-release-openstack-queens-1-1.el7.centos.x86_64 (@extras)
 From       : /etc/pki/rpm-gpg/RPM-GPG-KEY-CentOS-SIG-Cloud
Retrieving key from file:///etc/pki/rpm-gpg/RPM-GPG-KEY-CentOS-SIG-Storage
Importing GPG key 0xE451E5B5:
 Userid     : "CentOS Storage SIG (http://wiki.centos.org/SpecialInterestGroup/Storage) <security@centos.org>"
 Fingerprint: 7412 9c0b 173b 071a 3775 951a d4a2 e50b e451 e5b5
 Package    : centos-release-storage-common-1-2.el7.centos.noarch (@extras)
 From       : /etc/pki/rpm-gpg/RPM-GPG-KEY-CentOS-SIG-Storage
Retrieving key from file:///etc/pki/rpm-gpg/RPM-GPG-KEY-CentOS-SIG-Virtualization
Importing GPG key 0x61E8806C:
 Userid     : "CentOS Virtualization SIG (http://wiki.centos.org/SpecialInterestGroup/Virtualization) <security@centos.org>"
 Fingerprint: a7c8 e761 309d 2f1c 92c5 0b62 7aeb be82 61e8 806c
 Package    : centos-release-virt-common-1-1.el7.centos.noarch (@extras)
 From       : /etc/pki/rpm-gpg/RPM-GPG-KEY-CentOS-SIG-Virtualization
Running transaction check
Running transaction test
Transaction test succeeded
Running transaction
  Updating   : libgcc-4.8.5-28.el7_5.1.x86_64                             1/163 
  Updating   : nspr-4.19.0-1.el7_5.x86_64                                 2/163 
  Updating   : nss-util-3.36.0-1.el7_5.x86_64                             3/163 
  Updating   : libstdc++-4.8.5-28.el7_5.1.x86_64                          4/163 
  Updating   : libcom_err-1.42.9-12.el7_5.x86_64                          5/163 
  Updating   : iptables-1.4.21-24.1.el7_5.x86_64                          6/163 
  Updating   : rdma-core-15-7.el7_5.x86_64                                7/163 
  Updating   : libibverbs-15-7.el7_5.x86_64                               8/163 
  Updating   : librdmacm-15-7.el7_5.x86_64                                9/163 
  Updating   : libss-1.42.9-12.el7_5.x86_64                              10/163 
  Updating   : e2fsprogs-libs-1.42.9-12.el7_5.x86_64                     11/163 
  Installing : 10:qemu-kvm-common-ev-2.10.0-21.el7_5.3.1.x86_64          12/163 
  Updating   : nss-softokn-freebl-3.36.0-5.el7_5.x86_64                  13/163 
  Updating   : nss-softokn-3.36.0-5.el7_5.x86_64                         14/163 
  Updating   : nss-3.36.0-5.el7_5.x86_64                                 15/163 
  Updating   : nss-sysinit-3.36.0-5.el7_5.x86_64                         16/163 
  Updating   : 1:NetworkManager-libnm-1.10.2-14.el7_5.x86_64             17/163 
  Updating   : 1:NetworkManager-1.10.2-14.el7_5.x86_64                   18/163 
  Updating   : nss-tools-3.36.0-5.el7_5.x86_64                           19/163 
  Updating   : 40:libcacard-2.5.2-2.1.el7.x86_64                         20/163 
  Updating   : spice-server-0.14.0-2.el7_5.3.x86_64                      21/163 
  Updating   : kernel-tools-libs-3.10.0-862.3.2.el7.x86_64               22/163 
  Updating   : centos-release-7-5.1804.el7.centos.2.x86_64               23/163 
  Updating   : adwaita-gtk2-theme-3.22.2-2.el7_5.x86_64                  24/163 
  Updating   : gtk-update-icon-cache-3.22.26-4.el7_5.x86_64              25/163 
  Installing : 3:mariadb-config-10.1.20-2.el7.x86_64                     26/163 
  Installing : 3:mariadb-common-10.1.20-2.el7.x86_64                     27/163 
  Installing : python2-six-1.10.0-9.el7.noarch                           28/163 
  Updating   : libvirt-libs-3.9.0-14.el7_5.5.x86_64                      29/163 
  Updating   : libvirt-daemon-3.9.0-14.el7_5.5.x86_64                    30/163 
  Updating   : libvirt-daemon-driver-secret-3.9.0-14.el7_5.5.x86_64      31/163 
  Updating   : libvirt-daemon-driver-nwfilter-3.9.0-14.el7_5.5.x86_64    32/163 
  Updating   : libvirt-daemon-driver-interface-3.9.0-14.el7_5.5.x86_6    33/163 
  Updating   : libvirt-daemon-driver-nodedev-3.9.0-14.el7_5.5.x86_64     34/163 
  Updating   : ca-certificates-2018.2.22-70.0.el7_5.noarch               35/163 
  Updating   : 1:java-1.8.0-openjdk-headless-1.8.0.171-8.b10.el7_5.x8    36/163 
  Installing : userspace-rcu-0.10.0-3.el7.x86_64                         37/163 
  Installing : lttng-ust-2.10.0-1.el7.x86_64                             38/163 
  Updating   : 2:librados2-12.2.5-0.el7.x86_64                           39/163 
  Updating   : 2:librbd1-12.2.5-0.el7.x86_64                             40/163 
  Installing : 10:qemu-img-ev-2.10.0-21.el7_5.3.1.x86_64                 41/163 
  Updating   : libvirt-daemon-driver-storage-core-3.9.0-14.el7_5.5.x8    42/163 
  Updating   : libvirt-daemon-driver-storage-iscsi-3.9.0-14.el7_5.5.x    43/163 
  Updating   : libvirt-daemon-driver-storage-disk-3.9.0-14.el7_5.5.x8    44/163 
  Updating   : libvirt-daemon-driver-storage-rbd-3.9.0-14.el7_5.5.x86    45/163 
  Updating   : libvirt-daemon-driver-storage-logical-3.9.0-14.el7_5.5    46/163 
  Updating   : libvirt-daemon-driver-storage-mpath-3.9.0-14.el7_5.5.x    47/163 
  Updating   : libvirt-daemon-driver-storage-scsi-3.9.0-14.el7_5.5.x8    48/163 
  Updating   : libvirt-daemon-driver-storage-gluster-3.9.0-14.el7_5.5    49/163 
  Updating   : libvirt-daemon-driver-storage-3.9.0-14.el7_5.5.x86_64     50/163 
  Installing : 10:qemu-kvm-ev-2.10.0-21.el7_5.3.1.x86_64                 51/163 
  Updating   : libepoxy-1.3.1-2.el7_5.x86_64                             52/163 
  Updating   : gtk3-3.22.26-4.el7_5.x86_64                               53/163 
  Installing : python2-setuptools-22.0.5-1.el7.noarch                    54/163 
  Updating   : radvd-1.9.2-9.el7_5.4.x86_64                              55/163 
  Updating   : libvirt-daemon-driver-network-3.9.0-14.el7_5.5.x86_64     56/163 
  Updating   : libvirt-daemon-driver-qemu-3.9.0-14.el7_5.5.x86_64        57/163 
  Updating   : libvirt-daemon-kvm-3.9.0-14.el7_5.5.x86_64                58/163 
  Updating   : libvirt-daemon-config-network-3.9.0-14.el7_5.5.x86_64     59/163 
  Installing : python2-coverage-4.4.1-1.el7.x86_64                       60/163 
  Updating   : gtk3-immodule-xim-3.22.26-4.el7_5.x86_64                  61/163 
  Updating   : 1:java-1.8.0-openjdk-1.8.0.171-8.b10.el7_5.x86_64         62/163 
  Updating   : sos-3.5-7.el7.centos.noarch                               63/163 
  Updating   : 3:mariadb-libs-10.1.20-2.el7.x86_64                       64/163 
  Updating   : gnome-themes-standard-3.22.2-2.el7_5.x86_64               65/163 
  Installing : kernel-3.10.0-862.3.2.el7.x86_64                          66/163 
  Updating   : kernel-tools-3.10.0-862.3.2.el7.x86_64                    67/163 
  Updating   : openldap-2.4.44-15.el7_5.x86_64                           68/163 
  Updating   : 1:NetworkManager-ppp-1.10.2-14.el7_5.x86_64               69/163 
  Updating   : 1:NetworkManager-tui-1.10.2-14.el7_5.x86_64               70/163 
  Updating   : 1:NetworkManager-wifi-1.10.2-14.el7_5.x86_64              71/163 
  Updating   : 1:NetworkManager-team-1.10.2-14.el7_5.x86_64              72/163 
  Updating   : 1:NetworkManager-adsl-1.10.2-14.el7_5.x86_64              73/163 
  Updating   : 1:NetworkManager-glib-1.10.2-14.el7_5.x86_64              74/163 
  Updating   : firefox-52.8.0-1.el7.centos.x86_64                        75/163 
  Updating   : e2fsprogs-1.42.9-12.el7_5.x86_64                          76/163 
  Updating   : rsyslog-8.24.0-16.el7_5.4.x86_64                          77/163 
  Updating   : augeas-libs-1.4.0-5.el7_5.1.x86_64                        78/163 
  Updating   : 1:net-snmp-libs-5.7.2-33.el7_5.2.x86_64                   79/163 
  Updating   : python-ipaddress-1.0.16-3.el7.noarch                      80/163 
  Updating   : rasdaemon-0.4.1-33.1.el7_5.x86_64                         81/163 
  Updating   : gnome-tweak-tool-3.22.0-2.el7_5.noarch                    82/163 
  Updating   : python-perf-3.10.0-862.3.2.el7.x86_64                     83/163 
  Updating   : libgomp-4.8.5-28.el7_5.1.x86_64                           84/163 
  Cleanup    : libvirt-daemon-kvm-3.9.0-14.el7_5.2.x86_64                85/163 
  Cleanup    : firefox-52.7.3-1.el7.centos.x86_64                        86/163 
  Erasing    : 10:qemu-kvm-1.5.3-156.el7.x86_64                          87/163 
  Cleanup    : 1:NetworkManager-tui-1.10.2-13.el7.x86_64                 88/163 
  Cleanup    : libvirt-daemon-driver-storage-3.9.0-14.el7_5.2.x86_64     89/163 
  Cleanup    : openldap-2.4.44-13.el7.x86_64                             90/163 
  Cleanup    : nss-tools-3.34.0-4.el7.x86_64                             91/163 
  Cleanup    : 1:NetworkManager-glib-1.10.2-13.el7.x86_64                92/163 
  Cleanup    : 40:libcacard-2.5.2-2.el7.x86_64                           93/163 
  Cleanup    : libvirt-daemon-driver-qemu-3.9.0-14.el7_5.2.x86_64        94/163 
  Cleanup    : e2fsprogs-1.42.9-11.el7.x86_64                            95/163 
  Cleanup    : libvirt-daemon-config-network-3.9.0-14.el7_5.2.x86_64     96/163 
  Cleanup    : libvirt-daemon-driver-network-3.9.0-14.el7_5.2.x86_64     97/163 
  Cleanup    : libvirt-daemon-driver-storage-rbd-3.9.0-14.el7_5.2.x86    98/163 
  Cleanup    : librdmacm-15-6.el7.x86_64                                 99/163 
  Erasing    : 10:qemu-kvm-common-1.5.3-156.el7.x86_64                  100/163 
  Cleanup    : libvirt-daemon-driver-nwfilter-3.9.0-14.el7_5.2.x86_64   101/163 
  Cleanup    : 1:NetworkManager-adsl-1.10.2-13.el7.x86_64               102/163 
  Cleanup    : 1:NetworkManager-team-1.10.2-13.el7.x86_64               103/163 
  Cleanup    : 1:NetworkManager-wifi-1.10.2-13.el7.x86_64               104/163 
  Cleanup    : 1:NetworkManager-ppp-1.10.2-13.el7.x86_64                105/163 
  Cleanup    : sos-3.5-6.el7.centos.noarch                              106/163 
  Erasing    : python-coverage-3.6-0.5.b3.el7.x86_64                    107/163 
  Cleanup    : gnome-themes-standard-3.22.2-1.el7.x86_64                108/163 
  Cleanup    : 1:NetworkManager-1.10.2-13.el7.x86_64                    109/163 
  Cleanup    : 1:NetworkManager-libnm-1.10.2-13.el7.x86_64              110/163 
  Cleanup    : libibverbs-15-6.el7.x86_64                               111/163 
  Cleanup    : e2fsprogs-libs-1.42.9-11.el7.x86_64                      112/163 
  Cleanup    : libss-1.42.9-11.el7.x86_64                               113/163 
  Cleanup    : libvirt-daemon-driver-storage-disk-3.9.0-14.el7_5.2.x8   114/163 
  Cleanup    : libvirt-daemon-driver-storage-logical-3.9.0-14.el7_5.2   115/163 
  Cleanup    : libvirt-daemon-driver-storage-scsi-3.9.0-14.el7_5.2.x8   116/163 
  Cleanup    : libvirt-daemon-driver-storage-iscsi-3.9.0-14.el7_5.2.x   117/163 
  Cleanup    : libvirt-daemon-driver-storage-mpath-3.9.0-14.el7_5.2.x   118/163 
  Cleanup    : libvirt-daemon-driver-storage-gluster-3.9.0-14.el7_5.2   119/163 
  Cleanup    : libvirt-daemon-driver-storage-core-3.9.0-14.el7_5.2.x8   120/163 
  Erasing    : 10:qemu-img-1.5.3-156.el7.x86_64                         121/163 
  Cleanup    : 1:librbd1-0.94.5-2.el7.x86_64                            122/163 
  Cleanup    : 1:librados2-0.94.5-2.el7.x86_64                          123/163 
  Cleanup    : spice-server-0.14.0-2.el7.x86_64                         124/163 
  Cleanup    : libvirt-daemon-driver-interface-3.9.0-14.el7_5.2.x86_6   125/163 
  Cleanup    : libvirt-daemon-driver-nodedev-3.9.0-14.el7_5.2.x86_64    126/163 
  Cleanup    : libvirt-daemon-driver-secret-3.9.0-14.el7_5.2.x86_64     127/163 
  Cleanup    : libvirt-daemon-3.9.0-14.el7_5.2.x86_64                   128/163 
  Cleanup    : augeas-libs-1.4.0-5.el7.x86_64                           129/163 
  Cleanup    : 1:mariadb-libs-5.5.56-2.el7.x86_64                       130/163 
  Cleanup    : rsyslog-8.24.0-16.el7.x86_64                             131/163 
  Cleanup    : 1:java-1.8.0-openjdk-1.8.0.171-7.b10.el7.x86_64          132/163 
  Cleanup    : 1:java-1.8.0-openjdk-headless-1.8.0.171-7.b10.el7.x86_   133/163 
  Cleanup    : nss-sysinit-3.34.0-4.el7.x86_64                          134/163 
  Cleanup    : nss-3.34.0-4.el7.x86_64                                  135/163 
  Cleanup    : nss-softokn-3.34.0-2.el7.x86_64                          136/163 
  Cleanup    : nss-softokn-freebl-3.34.0-2.el7.x86_64                   137/163 
  Cleanup    : nss-util-3.34.0-2.el7.x86_64                             138/163 
  Cleanup    : libstdc++-4.8.5-28.el7.x86_64                            139/163 
  Cleanup    : gtk3-immodule-xim-3.22.26-3.el7.x86_64                   140/163 
  Cleanup    : gtk3-3.22.26-3.el7.x86_64                                141/163 
  Cleanup    : kernel-tools-3.10.0-862.2.3.el7.x86_64                   142/163 
  Cleanup    : ca-certificates-2017.2.20-71.el7.noarch                  143/163 
  Erasing    : python-setuptools-0.9.8-7.el7.noarch                     144/163 
  Erasing    : python-six-1.9.0-2.el7.noarch                            145/163 
  Cleanup    : centos-release-7-5.1804.el7.centos.x86_64                146/163 
  Cleanup    : python-ipaddress-1.0.16-2.el7.noarch                     147/163 
  Cleanup    : gnome-tweak-tool-3.22.0-1.el7.noarch                     148/163 
  Cleanup    : kernel-tools-libs-3.10.0-862.2.3.el7.x86_64              149/163 
  Cleanup    : gtk-update-icon-cache-3.22.26-3.el7.x86_64               150/163 
  Cleanup    : libepoxy-1.3.1-1.el7.x86_64                              151/163 
  Cleanup    : libgcc-4.8.5-28.el7.x86_64                               152/163 
  Cleanup    : nspr-4.17.0-1.el7.x86_64                                 153/163 
  Cleanup    : libvirt-libs-3.9.0-14.el7_5.2.x86_64                     154/163 
  Cleanup    : libcom_err-1.42.9-11.el7.x86_64                          155/163 
  Cleanup    : rdma-core-15-6.el7.x86_64                                156/163 
  Cleanup    : adwaita-gtk2-theme-3.22.2-1.el7.x86_64                   157/163 
  Cleanup    : iptables-1.4.21-24.el7.x86_64                            158/163 
  Cleanup    : radvd-1.9.2-9.el7.x86_64                                 159/163 
  Cleanup    : 1:net-snmp-libs-5.7.2-32.el7.x86_64                      160/163 
  Cleanup    : rasdaemon-0.4.1-32.el7.x86_64                            161/163 
  Cleanup    : python-perf-3.10.0-862.2.3.el7.x86_64                    162/163 
  Cleanup    : libgomp-4.8.5-28.el7.x86_64                              163/163 
  Verifying  : 1:NetworkManager-glib-1.10.2-14.el7_5.x86_64               1/163 
  Verifying  : 1:java-1.8.0-openjdk-headless-1.8.0.171-8.b10.el7_5.x8     2/163 
  Verifying  : kernel-tools-3.10.0-862.3.2.el7.x86_64                     3/163 
  Verifying  : rdma-core-15-7.el7_5.x86_64                                4/163 
  Verifying  : libgomp-4.8.5-28.el7_5.1.x86_64                            5/163 
  Verifying  : 1:NetworkManager-ppp-1.10.2-14.el7_5.x86_64                6/163 
  Verifying  : 1:NetworkManager-tui-1.10.2-14.el7_5.x86_64                7/163 
  Verifying  : libvirt-daemon-driver-storage-core-3.9.0-14.el7_5.5.x8     8/163 
  Verifying  : libvirt-daemon-driver-storage-iscsi-3.9.0-14.el7_5.5.x     9/163 
  Verifying  : iptables-1.4.21-24.1.el7_5.x86_64                         10/163 
  Verifying  : radvd-1.9.2-9.el7_5.4.x86_64                              11/163 
  Verifying  : libcom_err-1.42.9-12.el7_5.x86_64                         12/163 
  Verifying  : 3:mariadb-common-10.1.20-2.el7.x86_64                     13/163 
  Verifying  : python-perf-3.10.0-862.3.2.el7.x86_64                     14/163 
  Verifying  : gtk3-immodule-xim-3.22.26-4.el7_5.x86_64                  15/163 
  Verifying  : lttng-ust-2.10.0-1.el7.x86_64                             16/163 
  Verifying  : libvirt-daemon-driver-storage-disk-3.9.0-14.el7_5.5.x8    17/163 
  Verifying  : gnome-tweak-tool-3.22.0-2.el7_5.noarch                    18/163 
  Verifying  : 10:qemu-img-ev-2.10.0-21.el7_5.3.1.x86_64                 19/163 
  Verifying  : openldap-2.4.44-15.el7_5.x86_64                           20/163 
  Verifying  : 2:librbd1-12.2.5-0.el7.x86_64                             21/163 
  Verifying  : libvirt-daemon-driver-secret-3.9.0-14.el7_5.5.x86_64      22/163 
  Verifying  : nspr-4.19.0-1.el7_5.x86_64                                23/163 
  Verifying  : libvirt-daemon-driver-storage-rbd-3.9.0-14.el7_5.5.x86    24/163 
  Verifying  : libvirt-daemon-3.9.0-14.el7_5.5.x86_64                    25/163 
  Verifying  : 1:java-1.8.0-openjdk-1.8.0.171-8.b10.el7_5.x86_64         26/163 
  Verifying  : 10:qemu-kvm-ev-2.10.0-21.el7_5.3.1.x86_64                 27/163 
  Verifying  : e2fsprogs-1.42.9-12.el7_5.x86_64                          28/163 
  Verifying  : python2-setuptools-22.0.5-1.el7.noarch                    29/163 
  Verifying  : libgcc-4.8.5-28.el7_5.1.x86_64                            30/163 
  Verifying  : 1:NetworkManager-wifi-1.10.2-14.el7_5.x86_64              31/163 
  Verifying  : rsyslog-8.24.0-16.el7_5.4.x86_64                          32/163 
  Verifying  : spice-server-0.14.0-2.el7_5.3.x86_64                      33/163 
  Verifying  : libvirt-daemon-driver-network-3.9.0-14.el7_5.5.x86_64     34/163 
  Verifying  : libepoxy-1.3.1-2.el7_5.x86_64                             35/163 
  Verifying  : userspace-rcu-0.10.0-3.el7.x86_64                         36/163 
  Verifying  : libvirt-daemon-driver-storage-logical-3.9.0-14.el7_5.5    37/163 
  Verifying  : ca-certificates-2018.2.22-70.0.el7_5.noarch               38/163 
  Verifying  : gtk3-3.22.26-4.el7_5.x86_64                               39/163 
  Verifying  : libvirt-daemon-config-network-3.9.0-14.el7_5.5.x86_64     40/163 
  Verifying  : 2:librados2-12.2.5-0.el7.x86_64                           41/163 
  Verifying  : 1:NetworkManager-team-1.10.2-14.el7_5.x86_64              42/163 
  Verifying  : rasdaemon-0.4.1-33.1.el7_5.x86_64                         43/163 
  Verifying  : libvirt-daemon-driver-qemu-3.9.0-14.el7_5.5.x86_64        44/163 
  Verifying  : libvirt-daemon-driver-nwfilter-3.9.0-14.el7_5.5.x86_64    45/163 
  Verifying  : kernel-3.10.0-862.3.2.el7.x86_64                          46/163 
  Verifying  : libss-1.42.9-12.el7_5.x86_64                              47/163 
  Verifying  : libvirt-libs-3.9.0-14.el7_5.5.x86_64                      48/163 
  Verifying  : python-ipaddress-1.0.16-3.el7.noarch                      49/163 
  Verifying  : gnome-themes-standard-3.22.2-2.el7_5.x86_64               50/163 
  Verifying  : python2-six-1.10.0-9.el7.noarch                           51/163 
  Verifying  : e2fsprogs-libs-1.42.9-12.el7_5.x86_64                     52/163 
  Verifying  : libvirt-daemon-driver-storage-3.9.0-14.el7_5.5.x86_64     53/163 
  Verifying  : nss-tools-3.36.0-5.el7_5.x86_64                           54/163 
  Verifying  : 1:NetworkManager-libnm-1.10.2-14.el7_5.x86_64             55/163 
  Verifying  : 3:mariadb-config-10.1.20-2.el7.x86_64                     56/163 
  Verifying  : gtk-update-icon-cache-3.22.26-4.el7_5.x86_64              57/163 
  Verifying  : nss-softokn-freebl-3.36.0-5.el7_5.x86_64                  58/163 
  Verifying  : libvirt-daemon-driver-storage-mpath-3.9.0-14.el7_5.5.x    59/163 
  Verifying  : nss-3.36.0-5.el7_5.x86_64                                 60/163 
  Verifying  : adwaita-gtk2-theme-3.22.2-2.el7_5.x86_64                  61/163 
  Verifying  : nss-softokn-3.36.0-5.el7_5.x86_64                         62/163 
  Verifying  : libvirt-daemon-driver-interface-3.9.0-14.el7_5.5.x86_6    63/163 
  Verifying  : 1:NetworkManager-1.10.2-14.el7_5.x86_64                   64/163 
  Verifying  : 3:mariadb-libs-10.1.20-2.el7.x86_64                       65/163 
  Verifying  : augeas-libs-1.4.0-5.el7_5.1.x86_64                        66/163 
  Verifying  : 1:net-snmp-libs-5.7.2-33.el7_5.2.x86_64                   67/163 
  Verifying  : python2-coverage-4.4.1-1.el7.x86_64                       68/163 
  Verifying  : 40:libcacard-2.5.2-2.1.el7.x86_64                         69/163 
  Verifying  : 10:qemu-kvm-common-ev-2.10.0-21.el7_5.3.1.x86_64          70/163 
  Verifying  : librdmacm-15-7.el7_5.x86_64                               71/163 
  Verifying  : nss-sysinit-3.36.0-5.el7_5.x86_64                         72/163 
  Verifying  : libibverbs-15-7.el7_5.x86_64                              73/163 
  Verifying  : centos-release-7-5.1804.el7.centos.2.x86_64               74/163 
  Verifying  : libvirt-daemon-driver-storage-scsi-3.9.0-14.el7_5.5.x8    75/163 
  Verifying  : libvirt-daemon-driver-storage-gluster-3.9.0-14.el7_5.5    76/163 
  Verifying  : sos-3.5-7.el7.centos.noarch                               77/163 
  Verifying  : firefox-52.8.0-1.el7.centos.x86_64                        78/163 
  Verifying  : kernel-tools-libs-3.10.0-862.3.2.el7.x86_64               79/163 
  Verifying  : nss-util-3.36.0-1.el7_5.x86_64                            80/163 
  Verifying  : libvirt-daemon-kvm-3.9.0-14.el7_5.5.x86_64                81/163 
  Verifying  : 1:NetworkManager-adsl-1.10.2-14.el7_5.x86_64              82/163 
  Verifying  : libvirt-daemon-driver-nodedev-3.9.0-14.el7_5.5.x86_64     83/163 
  Verifying  : libstdc++-4.8.5-28.el7_5.1.x86_64                         84/163 
  Verifying  : 1:NetworkManager-adsl-1.10.2-13.el7.x86_64                85/163 
  Verifying  : libgomp-4.8.5-28.el7.x86_64                               86/163 
  Verifying  : libstdc++-4.8.5-28.el7.x86_64                             87/163 
  Verifying  : libgcc-4.8.5-28.el7.x86_64                                88/163 
  Verifying  : centos-release-7-5.1804.el7.centos.x86_64                 89/163 
  Verifying  : libvirt-daemon-driver-storage-disk-3.9.0-14.el7_5.2.x8    90/163 
  Verifying  : python-perf-3.10.0-862.2.3.el7.x86_64                     91/163 
  Verifying  : nss-sysinit-3.34.0-4.el7.x86_64                           92/163 
  Verifying  : libvirt-daemon-driver-storage-3.9.0-14.el7_5.2.x86_64     93/163 
  Verifying  : libvirt-daemon-driver-nodedev-3.9.0-14.el7_5.2.x86_64     94/163 
  Verifying  : nss-3.34.0-4.el7.x86_64                                   95/163 
  Verifying  : libibverbs-15-6.el7.x86_64                                96/163 
  Verifying  : nss-util-3.34.0-2.el7.x86_64                              97/163 
  Verifying  : libepoxy-1.3.1-1.el7.x86_64                               98/163 
  Verifying  : 1:librados2-0.94.5-2.el7.x86_64                           99/163 
  Verifying  : libvirt-daemon-driver-storage-rbd-3.9.0-14.el7_5.2.x86   100/163 
  Verifying  : libvirt-daemon-driver-storage-mpath-3.9.0-14.el7_5.2.x   101/163 
  Verifying  : libvirt-daemon-driver-storage-iscsi-3.9.0-14.el7_5.2.x   102/163 
  Verifying  : libvirt-daemon-3.9.0-14.el7_5.2.x86_64                   103/163 
  Verifying  : libcom_err-1.42.9-11.el7.x86_64                          104/163 
  Verifying  : libvirt-libs-3.9.0-14.el7_5.2.x86_64                     105/163 
  Verifying  : python-setuptools-0.9.8-7.el7.noarch                     106/163 
  Verifying  : e2fsprogs-libs-1.42.9-11.el7.x86_64                      107/163 
  Verifying  : 10:qemu-img-1.5.3-156.el7.x86_64                         108/163 
  Verifying  : python-ipaddress-1.0.16-2.el7.noarch                     109/163 
  Verifying  : libvirt-daemon-driver-interface-3.9.0-14.el7_5.2.x86_6   110/163 
  Verifying  : 1:NetworkManager-ppp-1.10.2-13.el7.x86_64                111/163 
  Verifying  : 1:net-snmp-libs-5.7.2-32.el7.x86_64                      112/163 
  Verifying  : iptables-1.4.21-24.el7.x86_64                            113/163 
  Verifying  : 1:NetworkManager-1.10.2-13.el7.x86_64                    114/163 
  Verifying  : kernel-tools-3.10.0-862.2.3.el7.x86_64                   115/163 
  Verifying  : spice-server-0.14.0-2.el7.x86_64                         116/163 
  Verifying  : 1:NetworkManager-team-1.10.2-13.el7.x86_64               117/163 
  Verifying  : 1:NetworkManager-tui-1.10.2-13.el7.x86_64                118/163 
  Verifying  : libvirt-daemon-driver-network-3.9.0-14.el7_5.2.x86_64    119/163 
  Verifying  : gnome-themes-standard-3.22.2-1.el7.x86_64                120/163 
  Verifying  : libvirt-daemon-driver-nwfilter-3.9.0-14.el7_5.2.x86_64   121/163 
  Verifying  : nspr-4.17.0-1.el7.x86_64                                 122/163 
  Verifying  : nss-softokn-3.34.0-2.el7.x86_64                          123/163 
  Verifying  : libvirt-daemon-config-network-3.9.0-14.el7_5.2.x86_64    124/163 
  Verifying  : libvirt-daemon-driver-storage-scsi-3.9.0-14.el7_5.2.x8   125/163 
  Verifying  : ca-certificates-2017.2.20-71.el7.noarch                  126/163 
  Verifying  : 1:NetworkManager-libnm-1.10.2-13.el7.x86_64              127/163 
  Verifying  : python-coverage-3.6-0.5.b3.el7.x86_64                    128/163 
  Verifying  : 1:java-1.8.0-openjdk-headless-1.8.0.171-7.b10.el7.x86_   129/163 
  Verifying  : rsyslog-8.24.0-16.el7.x86_64                             130/163 
  Verifying  : firefox-52.7.3-1.el7.centos.x86_64                       131/163 
  Verifying  : openldap-2.4.44-13.el7.x86_64                            132/163 
  Verifying  : 1:NetworkManager-glib-1.10.2-13.el7.x86_64               133/163 
  Verifying  : gnome-tweak-tool-3.22.0-1.el7.noarch                     134/163 
  Verifying  : 40:libcacard-2.5.2-2.el7.x86_64                          135/163 
  Verifying  : 1:librbd1-0.94.5-2.el7.x86_64                            136/163 
  Verifying  : 1:NetworkManager-wifi-1.10.2-13.el7.x86_64               137/163 
  Verifying  : rdma-core-15-6.el7.x86_64                                138/163 
  Verifying  : nss-softokn-freebl-3.34.0-2.el7.x86_64                   139/163 
  Verifying  : radvd-1.9.2-9.el7.x86_64                                 140/163 
  Verifying  : nss-tools-3.34.0-4.el7.x86_64                            141/163 
  Verifying  : adwaita-gtk2-theme-3.22.2-1.el7.x86_64                   142/163 
  Verifying  : 10:qemu-kvm-common-1.5.3-156.el7.x86_64                  143/163 
  Verifying  : rasdaemon-0.4.1-32.el7.x86_64                            144/163 
  Verifying  : libvirt-daemon-driver-qemu-3.9.0-14.el7_5.2.x86_64       145/163 
  Verifying  : sos-3.5-6.el7.centos.noarch                              146/163 
  Verifying  : libvirt-daemon-driver-storage-logical-3.9.0-14.el7_5.2   147/163 
  Verifying  : libss-1.42.9-11.el7.x86_64                               148/163 
  Verifying  : kernel-tools-libs-3.10.0-862.2.3.el7.x86_64              149/163 
  Verifying  : gtk3-immodule-xim-3.22.26-3.el7.x86_64                   150/163 
  Verifying  : libvirt-daemon-kvm-3.9.0-14.el7_5.2.x86_64               151/163 
  Verifying  : gtk3-3.22.26-3.el7.x86_64                                152/163 
  Verifying  : libvirt-daemon-driver-storage-core-3.9.0-14.el7_5.2.x8   153/163 
  Verifying  : python-six-1.9.0-2.el7.noarch                            154/163 
  Verifying  : librdmacm-15-6.el7.x86_64                                155/163 
  Verifying  : augeas-libs-1.4.0-5.el7.x86_64                           156/163 
  Verifying  : gtk-update-icon-cache-3.22.26-3.el7.x86_64               157/163 
  Verifying  : libvirt-daemon-driver-storage-gluster-3.9.0-14.el7_5.2   158/163 
  Verifying  : 10:qemu-kvm-1.5.3-156.el7.x86_64                         159/163 
  Verifying  : 1:java-1.8.0-openjdk-1.8.0.171-7.b10.el7.x86_64          160/163 
  Verifying  : libvirt-daemon-driver-secret-3.9.0-14.el7_5.2.x86_64     161/163 
  Verifying  : 1:mariadb-libs-5.5.56-2.el7.x86_64                       162/163 
  Verifying  : e2fsprogs-1.42.9-11.el7.x86_64                           163/163 

Installed:
  kernel.x86_64 0:3.10.0-862.3.2.el7                                            
  python2-coverage.x86_64 0:4.4.1-1.el7                                         
  python2-setuptools.noarch 0:22.0.5-1.el7                                      
  python2-six.noarch 0:1.10.0-9.el7                                             
  qemu-img-ev.x86_64 10:2.10.0-21.el7_5.3.1                                     
  qemu-kvm-common-ev.x86_64 10:2.10.0-21.el7_5.3.1                              
  qemu-kvm-ev.x86_64 10:2.10.0-21.el7_5.3.1                                     

Dependency Installed:
  lttng-ust.x86_64 0:2.10.0-1.el7        mariadb-common.x86_64 3:10.1.20-2.el7 
  mariadb-config.x86_64 3:10.1.20-2.el7  userspace-rcu.x86_64 0:0.10.0-3.el7   

Updated:
  NetworkManager.x86_64 1:1.10.2-14.el7_5                                       
  NetworkManager-adsl.x86_64 1:1.10.2-14.el7_5                                  
  NetworkManager-glib.x86_64 1:1.10.2-14.el7_5                                  
  NetworkManager-libnm.x86_64 1:1.10.2-14.el7_5                                 
  NetworkManager-ppp.x86_64 1:1.10.2-14.el7_5                                   
  NetworkManager-team.x86_64 1:1.10.2-14.el7_5                                  
  NetworkManager-tui.x86_64 1:1.10.2-14.el7_5                                   
  NetworkManager-wifi.x86_64 1:1.10.2-14.el7_5                                  
  adwaita-gtk2-theme.x86_64 0:3.22.2-2.el7_5                                    
  augeas-libs.x86_64 0:1.4.0-5.el7_5.1                                          
  ca-certificates.noarch 0:2018.2.22-70.0.el7_5                                 
  centos-release.x86_64 0:7-5.1804.el7.centos.2                                 
  e2fsprogs.x86_64 0:1.42.9-12.el7_5                                            
  e2fsprogs-libs.x86_64 0:1.42.9-12.el7_5                                       
  firefox.x86_64 0:52.8.0-1.el7.centos                                          
  gnome-themes-standard.x86_64 0:3.22.2-2.el7_5                                 
  gnome-tweak-tool.noarch 0:3.22.0-2.el7_5                                      
  gtk-update-icon-cache.x86_64 0:3.22.26-4.el7_5                                
  gtk3.x86_64 0:3.22.26-4.el7_5                                                 
  gtk3-immodule-xim.x86_64 0:3.22.26-4.el7_5                                    
  iptables.x86_64 0:1.4.21-24.1.el7_5                                           
  java-1.8.0-openjdk.x86_64 1:1.8.0.171-8.b10.el7_5                             
  java-1.8.0-openjdk-headless.x86_64 1:1.8.0.171-8.b10.el7_5                    
  kernel-tools.x86_64 0:3.10.0-862.3.2.el7                                      
  kernel-tools-libs.x86_64 0:3.10.0-862.3.2.el7                                 
  libcacard.x86_64 40:2.5.2-2.1.el7                                             
  libcom_err.x86_64 0:1.42.9-12.el7_5                                           
  libepoxy.x86_64 0:1.3.1-2.el7_5                                               
  libgcc.x86_64 0:4.8.5-28.el7_5.1                                              
  libgomp.x86_64 0:4.8.5-28.el7_5.1                                             
  libibverbs.x86_64 0:15-7.el7_5                                                
  librados2.x86_64 2:12.2.5-0.el7                                               
  librbd1.x86_64 2:12.2.5-0.el7                                                 
  librdmacm.x86_64 0:15-7.el7_5                                                 
  libss.x86_64 0:1.42.9-12.el7_5                                                
  libstdc++.x86_64 0:4.8.5-28.el7_5.1                                           
  libvirt-daemon.x86_64 0:3.9.0-14.el7_5.5                                      
  libvirt-daemon-config-network.x86_64 0:3.9.0-14.el7_5.5                       
  libvirt-daemon-driver-interface.x86_64 0:3.9.0-14.el7_5.5                     
  libvirt-daemon-driver-network.x86_64 0:3.9.0-14.el7_5.5                       
  libvirt-daemon-driver-nodedev.x86_64 0:3.9.0-14.el7_5.5                       
  libvirt-daemon-driver-nwfilter.x86_64 0:3.9.0-14.el7_5.5                      
  libvirt-daemon-driver-qemu.x86_64 0:3.9.0-14.el7_5.5                          
  libvirt-daemon-driver-secret.x86_64 0:3.9.0-14.el7_5.5                        
  libvirt-daemon-driver-storage.x86_64 0:3.9.0-14.el7_5.5                       
  libvirt-daemon-driver-storage-core.x86_64 0:3.9.0-14.el7_5.5                  
  libvirt-daemon-driver-storage-disk.x86_64 0:3.9.0-14.el7_5.5                  
  libvirt-daemon-driver-storage-gluster.x86_64 0:3.9.0-14.el7_5.5               
  libvirt-daemon-driver-storage-iscsi.x86_64 0:3.9.0-14.el7_5.5                 
  libvirt-daemon-driver-storage-logical.x86_64 0:3.9.0-14.el7_5.5               
  libvirt-daemon-driver-storage-mpath.x86_64 0:3.9.0-14.el7_5.5                 
  libvirt-daemon-driver-storage-rbd.x86_64 0:3.9.0-14.el7_5.5                   
  libvirt-daemon-driver-storage-scsi.x86_64 0:3.9.0-14.el7_5.5                  
  libvirt-daemon-kvm.x86_64 0:3.9.0-14.el7_5.5                                  
  libvirt-libs.x86_64 0:3.9.0-14.el7_5.5                                        
  mariadb-libs.x86_64 3:10.1.20-2.el7                                           
  net-snmp-libs.x86_64 1:5.7.2-33.el7_5.2                                       
  nspr.x86_64 0:4.19.0-1.el7_5                                                  
  nss.x86_64 0:3.36.0-5.el7_5                                                   
  nss-softokn.x86_64 0:3.36.0-5.el7_5                                           
  nss-softokn-freebl.x86_64 0:3.36.0-5.el7_5                                    
  nss-sysinit.x86_64 0:3.36.0-5.el7_5                                           
  nss-tools.x86_64 0:3.36.0-5.el7_5                                             
  nss-util.x86_64 0:3.36.0-1.el7_5                                              
  openldap.x86_64 0:2.4.44-15.el7_5                                             
  python-ipaddress.noarch 0:1.0.16-3.el7                                        
  python-perf.x86_64 0:3.10.0-862.3.2.el7                                       
  radvd.x86_64 0:1.9.2-9.el7_5.4                                                
  rasdaemon.x86_64 0:0.4.1-33.1.el7_5                                           
  rdma-core.x86_64 0:15-7.el7_5                                                 
  rsyslog.x86_64 0:8.24.0-16.el7_5.4                                            
  sos.noarch 0:3.5-7.el7.centos                                                 
  spice-server.x86_64 0:0.14.0-2.el7_5.3                                        

Replaced:
  python-coverage.x86_64 0:3.6-0.5.b3.el7                                       
  python-setuptools.noarch 0:0.9.8-7.el7                                        
  python-six.noarch 0:1.9.0-2.el7                                               
  qemu-img.x86_64 10:1.5.3-156.el7                                              
  qemu-kvm.x86_64 10:1.5.3-156.el7                                              
  qemu-kvm-common.x86_64 10:1.5.3-156.el7                                       

Complete!
[root@controller ~]# 
[root@controller ~]# 
[root@controller ~]# 
[root@controller ~]# yum install -y openstack-packstack
Loaded plugins: fastestmirror, langpacks
Loading mirror speeds from cached hostfile
 * base: ftp.tsukuba.wide.ad.jp
 * extras: ftp.tsukuba.wide.ad.jp
 * updates: ftp.tsukuba.wide.ad.jp
Resolving Dependencies
--> Running transaction check
---> Package openstack-packstack.noarch 1:12.0.0-2.el7 will be installed
--> Processing Dependency: openstack-packstack-puppet = 1:12.0.0-2.el7 for package: 1:openstack-packstack-12.0.0-2.el7.noarch
--> Processing Dependency: pyOpenSSL >= 16.2.0 for package: 1:openstack-packstack-12.0.0-2.el7.noarch
--> Processing Dependency: python-pbr for package: 1:openstack-packstack-12.0.0-2.el7.noarch
--> Processing Dependency: python-netifaces for package: 1:openstack-packstack-12.0.0-2.el7.noarch
--> Processing Dependency: python-netaddr for package: 1:openstack-packstack-12.0.0-2.el7.noarch
--> Processing Dependency: python-docutils for package: 1:openstack-packstack-12.0.0-2.el7.noarch
--> Processing Dependency: PyYAML for package: 1:openstack-packstack-12.0.0-2.el7.noarch
--> Running transaction check
---> Package PyYAML.x86_64 0:3.10-11.el7 will be installed
--> Processing Dependency: libyaml-0.so.2()(64bit) for package: PyYAML-3.10-11.el7.x86_64
---> Package openstack-packstack-puppet.noarch 1:12.0.0-2.el7 will be installed
--> Processing Dependency: puppet-xinetd for package: 1:openstack-packstack-puppet-12.0.0-2.el7.noarch
--> Processing Dependency: puppet-vswitch for package: 1:openstack-packstack-puppet-12.0.0-2.el7.noarch
--> Processing Dependency: puppet-vcsrepo for package: 1:openstack-packstack-puppet-12.0.0-2.el7.noarch
--> Processing Dependency: puppet-trove for package: 1:openstack-packstack-puppet-12.0.0-2.el7.noarch
--> Processing Dependency: puppet-tempest for package: 1:openstack-packstack-puppet-12.0.0-2.el7.noarch
--> Processing Dependency: puppet-sysctl for package: 1:openstack-packstack-puppet-12.0.0-2.el7.noarch
--> Processing Dependency: puppet-swift for package: 1:openstack-packstack-puppet-12.0.0-2.el7.noarch
--> Processing Dependency: puppet-stdlib for package: 1:openstack-packstack-puppet-12.0.0-2.el7.noarch
--> Processing Dependency: puppet-ssh for package: 1:openstack-packstack-puppet-12.0.0-2.el7.noarch
--> Processing Dependency: puppet-sahara for package: 1:openstack-packstack-puppet-12.0.0-2.el7.noarch
--> Processing Dependency: puppet-rsync for package: 1:openstack-packstack-puppet-12.0.0-2.el7.noarch
--> Processing Dependency: puppet-remote for package: 1:openstack-packstack-puppet-12.0.0-2.el7.noarch
--> Processing Dependency: puppet-redis for package: 1:openstack-packstack-puppet-12.0.0-2.el7.noarch
--> Processing Dependency: puppet-rabbitmq for package: 1:openstack-packstack-puppet-12.0.0-2.el7.noarch
--> Processing Dependency: puppet-panko for package: 1:openstack-packstack-puppet-12.0.0-2.el7.noarch
--> Processing Dependency: puppet-ovn for package: 1:openstack-packstack-puppet-12.0.0-2.el7.noarch
--> Processing Dependency: puppet-oslo for package: 1:openstack-packstack-puppet-12.0.0-2.el7.noarch
--> Processing Dependency: puppet-openstacklib for package: 1:openstack-packstack-puppet-12.0.0-2.el7.noarch
--> Processing Dependency: puppet-openstack_extras for package: 1:openstack-packstack-puppet-12.0.0-2.el7.noarch
--> Processing Dependency: puppet-nssdb for package: 1:openstack-packstack-puppet-12.0.0-2.el7.noarch
--> Processing Dependency: puppet-nova for package: 1:openstack-packstack-puppet-12.0.0-2.el7.noarch
--> Processing Dependency: puppet-neutron for package: 1:openstack-packstack-puppet-12.0.0-2.el7.noarch
--> Processing Dependency: puppet-mysql for package: 1:openstack-packstack-puppet-12.0.0-2.el7.noarch
--> Processing Dependency: puppet-memcached for package: 1:openstack-packstack-puppet-12.0.0-2.el7.noarch
--> Processing Dependency: puppet-manila for package: 1:openstack-packstack-puppet-12.0.0-2.el7.noarch
--> Processing Dependency: puppet-magnum for package: 1:openstack-packstack-puppet-12.0.0-2.el7.noarch
--> Processing Dependency: puppet-keystone for package: 1:openstack-packstack-puppet-12.0.0-2.el7.noarch
--> Processing Dependency: puppet-ironic for package: 1:openstack-packstack-puppet-12.0.0-2.el7.noarch
--> Processing Dependency: puppet-inifile for package: 1:openstack-packstack-puppet-12.0.0-2.el7.noarch
--> Processing Dependency: puppet-horizon for package: 1:openstack-packstack-puppet-12.0.0-2.el7.noarch
--> Processing Dependency: puppet-heat for package: 1:openstack-packstack-puppet-12.0.0-2.el7.noarch
--> Processing Dependency: puppet-gnocchi for package: 1:openstack-packstack-puppet-12.0.0-2.el7.noarch
--> Processing Dependency: puppet-glance for package: 1:openstack-packstack-puppet-12.0.0-2.el7.noarch
--> Processing Dependency: puppet-firewall for package: 1:openstack-packstack-puppet-12.0.0-2.el7.noarch
--> Processing Dependency: puppet-concat for package: 1:openstack-packstack-puppet-12.0.0-2.el7.noarch
--> Processing Dependency: puppet-cinder for package: 1:openstack-packstack-puppet-12.0.0-2.el7.noarch
--> Processing Dependency: puppet-certmonger for package: 1:openstack-packstack-puppet-12.0.0-2.el7.noarch
--> Processing Dependency: puppet-ceilometer for package: 1:openstack-packstack-puppet-12.0.0-2.el7.noarch
--> Processing Dependency: puppet-apache for package: 1:openstack-packstack-puppet-12.0.0-2.el7.noarch
--> Processing Dependency: puppet-aodh for package: 1:openstack-packstack-puppet-12.0.0-2.el7.noarch
---> Package python-docutils.noarch 0:0.11-0.3.20130715svn7687.el7 will be installed
--> Processing Dependency: python-imaging for package: python-docutils-0.11-0.3.20130715svn7687.el7.noarch
---> Package python-netifaces.x86_64 0:0.10.4-3.el7 will be installed
---> Package python2-netaddr.noarch 0:0.7.19-5.el7 will be installed
---> Package python2-pbr.noarch 0:3.1.1-1.el7 will be installed
---> Package python2-pyOpenSSL.noarch 0:17.3.0-3.el7 will be installed
--> Processing Dependency: python-cryptography >= 1.3.0 for package: python2-pyOpenSSL-17.3.0-3.el7.noarch
--> Running transaction check
---> Package libyaml.x86_64 0:0.1.4-11.el7_0 will be installed
---> Package puppet-aodh.noarch 0:12.4.0-1.el7 will be installed
--> Processing Dependency: puppet >= 2.7.0 for package: puppet-aodh-12.4.0-1.el7.noarch
---> Package puppet-apache.noarch 0:2.3.1-1.e587f2agit.el7 will be installed
---> Package puppet-ceilometer.noarch 0:12.5.0-1.el7 will be installed
---> Package puppet-certmonger.noarch 0:2.3.0-1.el7 will be installed
---> Package puppet-cinder.noarch 0:12.4.0-1.el7 will be installed
---> Package puppet-concat.noarch 0:4.1.1-1.d4857dfgit.el7 will be installed
---> Package puppet-firewall.noarch 0:1.12.0-1.3dc1990git.el7 will be installed
---> Package puppet-glance.noarch 0:12.5.0-1.el7 will be installed
---> Package puppet-gnocchi.noarch 0:12.4.0-1.el7 will be installed
---> Package puppet-heat.noarch 0:12.4.0-1.el7 will be installed
---> Package puppet-horizon.noarch 0:12.4.0-1.el7 will be installed
---> Package puppet-inifile.noarch 0:2.2.0-1.d2c38b9git.el7 will be installed
---> Package puppet-ironic.noarch 0:12.4.0-1.el7 will be installed
---> Package puppet-keystone.noarch 0:12.4.0-1.el7 will be installed
---> Package puppet-magnum.noarch 0:12.2.0-1.el7 will be installed
---> Package puppet-manila.noarch 0:12.4.0-1.el7 will be installed
---> Package puppet-memcached.noarch 0:3.1.0-1.el7 will be installed
---> Package puppet-mysql.noarch 0:5.2.1-1.a5497b2git.el7 will be installed
--> Processing Dependency: puppet-staging for package: puppet-mysql-5.2.1-1.a5497b2git.el7.noarch
---> Package puppet-neutron.noarch 0:12.4.0-1.el7 will be installed
---> Package puppet-nova.noarch 0:12.4.0-1.el7 will be installed
---> Package puppet-nssdb.noarch 0:1.0.1-1.el7 will be installed
---> Package puppet-openstack_extras.noarch 0:12.4.0-1.el7 will be installed
--> Processing Dependency: puppet-corosync for package: puppet-openstack_extras-12.4.0-1.el7.noarch
---> Package puppet-openstacklib.noarch 0:12.4.0-1.el7 will be installed
---> Package puppet-oslo.noarch 0:12.4.0-1.el7 will be installed
---> Package puppet-ovn.noarch 0:12.4.0-1.el7 will be installed
---> Package puppet-panko.noarch 0:12.4.0-1.el7 will be installed
---> Package puppet-rabbitmq.noarch 0:8.1.1-0.d4b06b7git.el7 will be installed
--> Processing Dependency: puppet-archive for package: puppet-rabbitmq-8.1.1-0.d4b06b7git.el7.noarch
---> Package puppet-redis.noarch 0:3.2.0-2.bfcc212git.el7 will be installed
---> Package puppet-remote.noarch 0:0.0.1-3.7420908git.el7 will be installed
---> Package puppet-rsync.noarch 0:0.4.0-3.447685fgit.el7 will be installed
---> Package puppet-sahara.noarch 0:12.4.0-1.el7 will be installed
---> Package puppet-ssh.noarch 0:3.0.1-4.fb2de75git.el7 will be installed
---> Package puppet-stdlib.noarch 0:4.24.0-1.b0d99adgit.el7 will be installed
---> Package puppet-swift.noarch 0:12.4.0-1.el7 will be installed
---> Package puppet-sysctl.noarch 0:0.0.11-1.el7 will be installed
---> Package puppet-tempest.noarch 0:12.5.0-1.el7 will be installed
---> Package puppet-trove.noarch 0:12.4.0-1.el7 will be installed
---> Package puppet-vcsrepo.noarch 0:2.3.0-1.bb1209egit.el7 will be installed
---> Package puppet-vswitch.noarch 0:8.4.0-1.el7 will be installed
---> Package puppet-xinetd.noarch 0:3.0.0-1.b95c79cgit.el7 will be installed
---> Package python2-cryptography.x86_64 0:2.1.4-1.el7 will be installed
--> Processing Dependency: python2-idna >= 2.1 for package: python2-cryptography-2.1.4-1.el7.x86_64
--> Processing Dependency: python2-cffi >= 1.7 for package: python2-cryptography-2.1.4-1.el7.x86_64
--> Processing Dependency: python2-asn1crypto >= 0.21 for package: python2-cryptography-2.1.4-1.el7.x86_64
--> Processing Dependency: python-enum34 for package: python2-cryptography-2.1.4-1.el7.x86_64
---> Package python2-pillow.x86_64 0:4.0.0-1.el7 will be installed
--> Processing Dependency: python2-olefile for package: python2-pillow-4.0.0-1.el7.x86_64
--> Processing Dependency: libopenjp2.so.7()(64bit) for package: python2-pillow-4.0.0-1.el7.x86_64
--> Processing Dependency: libimagequant.so.0()(64bit) for package: python2-pillow-4.0.0-1.el7.x86_64
--> Running transaction check
---> Package libimagequant.x86_64 0:2.8.2-2.el7 will be installed
---> Package openjpeg2.x86_64 0:2.1.2-1.el7 will be installed
---> Package puppet.noarch 0:4.8.2-1.el7 will be installed
--> Processing Dependency: hiera >= 1.0.0 for package: puppet-4.8.2-1.el7.noarch
--> Processing Dependency: facter >= 1.6.6 for package: puppet-4.8.2-1.el7.noarch
--> Processing Dependency: rubygem(rgen) for package: puppet-4.8.2-1.el7.noarch
--> Processing Dependency: rubygem(json) for package: puppet-4.8.2-1.el7.noarch
--> Processing Dependency: ruby(shadow) for package: puppet-4.8.2-1.el7.noarch
--> Processing Dependency: ruby(selinux) for package: puppet-4.8.2-1.el7.noarch
--> Processing Dependency: ruby(release) for package: puppet-4.8.2-1.el7.noarch
--> Processing Dependency: ruby(augeas) for package: puppet-4.8.2-1.el7.noarch
--> Processing Dependency: ruby for package: puppet-4.8.2-1.el7.noarch
--> Processing Dependency: /usr/bin/ruby for package: puppet-4.8.2-1.el7.noarch
---> Package puppet-archive.noarch 0:2.2.1-0.10888dbgit.el7 will be installed
---> Package puppet-corosync.noarch 0:6.0.1-0.9940eb9git.el7 will be installed
---> Package puppet-staging.noarch 0:1.0.4-1.b466d93git.el7 will be installed
---> Package python-enum34.noarch 0:1.0.4-1.el7 will be installed
---> Package python2-asn1crypto.noarch 0:0.23.0-2.el7 will be installed
---> Package python2-cffi.x86_64 0:1.11.2-1.el7 will be installed
--> Processing Dependency: python-pycparser for package: python2-cffi-1.11.2-1.el7.x86_64
---> Package python2-idna.noarch 0:2.5-1.el7 will be installed
---> Package python2-olefile.noarch 0:0.44-1.el7 will be installed
--> Running transaction check
---> Package facter.x86_64 1:2.4.4-4.el7 will be installed
---> Package hiera.noarch 1:1.3.4-5.el7 will be installed
---> Package libselinux-ruby.x86_64 0:2.5-12.el7 will be installed
---> Package python-pycparser.noarch 0:2.14-1.el7 will be installed
--> Processing Dependency: python-ply for package: python-pycparser-2.14-1.el7.noarch
---> Package ruby.x86_64 0:2.0.0.648-33.el7_4 will be installed
--> Processing Dependency: rubygem(bigdecimal) >= 1.2.0 for package: ruby-2.0.0.648-33.el7_4.x86_64
--> Processing Dependency: ruby(rubygems) >= 2.0.14.1 for package: ruby-2.0.0.648-33.el7_4.x86_64
---> Package ruby-augeas.x86_64 0:0.5.0-1.el7 will be installed
---> Package ruby-libs.x86_64 0:2.0.0.648-33.el7_4 will be installed
---> Package ruby-shadow.x86_64 0:1.4.1-23.el7 will be installed
---> Package rubygem-json.x86_64 0:1.7.7-33.el7_4 will be installed
---> Package rubygem-rgen.noarch 0:0.6.6-2.el7 will be installed
--> Running transaction check
---> Package python-ply.noarch 0:3.4-11.el7 will be installed
---> Package rubygem-bigdecimal.x86_64 0:1.2.0-33.el7_4 will be installed
---> Package rubygems.noarch 0:2.0.14.1-33.el7_4 will be installed
--> Processing Dependency: rubygem(rdoc) >= 4.0.0 for package: rubygems-2.0.14.1-33.el7_4.noarch
--> Processing Dependency: rubygem(psych) >= 2.0.0 for package: rubygems-2.0.14.1-33.el7_4.noarch
--> Processing Dependency: rubygem(io-console) >= 0.4.2 for package: rubygems-2.0.14.1-33.el7_4.noarch
--> Running transaction check
---> Package rubygem-io-console.x86_64 0:0.4.2-33.el7_4 will be installed
---> Package rubygem-psych.x86_64 0:2.0.0-33.el7_4 will be installed
---> Package rubygem-rdoc.noarch 0:4.0.0-33.el7_4 will be installed
--> Processing Dependency: ruby(irb) = 2.0.0.648 for package: rubygem-rdoc-4.0.0-33.el7_4.noarch
--> Running transaction check
---> Package ruby-irb.noarch 0:2.0.0.648-33.el7_4 will be installed
--> Finished Dependency Resolution

Dependencies Resolved

================================================================================
 Package            Arch   Version                Repository               Size
================================================================================
Installing:
 openstack-packstack
                    noarch 1:12.0.0-2.el7         centos-openstack-queens 190 k
Installing for dependencies:
 PyYAML             x86_64 3.10-11.el7            base                    153 k
 facter             x86_64 1:2.4.4-4.el7          centos-openstack-queens 101 k
 hiera              noarch 1:1.3.4-5.el7          centos-openstack-queens  25 k
 libimagequant      x86_64 2.8.2-2.el7            centos-openstack-queens  52 k
 libselinux-ruby    x86_64 2.5-12.el7             base                    121 k
 libyaml            x86_64 0.1.4-11.el7_0         base                     55 k
 openjpeg2          x86_64 2.1.2-1.el7            centos-openstack-queens 112 k
 openstack-packstack-puppet
                    noarch 1:12.0.0-2.el7         centos-openstack-queens  61 k
 puppet             noarch 4.8.2-1.el7            centos-openstack-queens 1.6 M
 puppet-aodh        noarch 12.4.0-1.el7           centos-openstack-queens  44 k
 puppet-apache      noarch 2.3.1-1.e587f2agit.el7 centos-openstack-queens 211 k
 puppet-archive     noarch 2.2.1-0.10888dbgit.el7 centos-openstack-queens  38 k
 puppet-ceilometer  noarch 12.5.0-1.el7           centos-openstack-queens  59 k
 puppet-certmonger  noarch 2.3.0-1.el7            centos-openstack-queens  21 k
 puppet-cinder      noarch 12.4.0-1.el7           centos-openstack-queens  96 k
 puppet-concat      noarch 4.1.1-1.d4857dfgit.el7 centos-openstack-queens  29 k
 puppet-corosync    noarch 6.0.1-0.9940eb9git.el7 centos-openstack-queens  55 k
 puppet-firewall    noarch 1.12.0-1.3dc1990git.el7
                                                  centos-openstack-queens  65 k
 puppet-glance      noarch 12.5.0-1.el7           centos-openstack-queens  71 k
 puppet-gnocchi     noarch 12.4.0-1.el7           centos-openstack-queens  50 k
 puppet-heat        noarch 12.4.0-1.el7           centos-openstack-queens  54 k
 puppet-horizon     noarch 12.4.0-1.el7           centos-openstack-queens  45 k
 puppet-inifile     noarch 2.2.0-1.d2c38b9git.el7 centos-openstack-queens  34 k
 puppet-ironic      noarch 12.4.0-1.el7           centos-openstack-queens  95 k
 puppet-keystone    noarch 12.4.0-1.el7           centos-openstack-queens 114 k
 puppet-magnum      noarch 12.2.0-1.el7           centos-openstack-queens  39 k
 puppet-manila      noarch 12.4.0-1.el7           centos-openstack-queens  61 k
 puppet-memcached   noarch 3.1.0-1.el7            centos-openstack-queens  12 k
 puppet-mysql       noarch 5.2.1-1.a5497b2git.el7 centos-openstack-queens  78 k
 puppet-neutron     noarch 12.4.0-1.el7           centos-openstack-queens 179 k
 puppet-nova        noarch 12.4.0-1.el7           centos-openstack-queens 148 k
 puppet-nssdb       noarch 1.0.1-1.el7            centos-openstack-queens 6.7 k
 puppet-openstack_extras
                    noarch 12.4.0-1.el7           centos-openstack-queens  39 k
 puppet-openstacklib
                    noarch 12.4.0-1.el7           centos-openstack-queens  48 k
 puppet-oslo        noarch 12.4.0-1.el7           centos-openstack-queens  36 k
 puppet-ovn         noarch 12.4.0-1.el7           centos-openstack-queens  21 k
 puppet-panko       noarch 12.4.0-1.el7           centos-openstack-queens  35 k
 puppet-rabbitmq    noarch 8.1.1-0.d4b06b7git.el7 centos-openstack-queens 326 k
 puppet-redis       noarch 3.2.0-2.bfcc212git.el7 centos-openstack-queens  43 k
 puppet-remote      noarch 0.0.1-3.7420908git.el7 centos-openstack-queens  11 k
 puppet-rsync       noarch 0.4.0-3.447685fgit.el7 centos-openstack-queens  20 k
 puppet-sahara      noarch 12.4.0-1.el7           centos-openstack-queens  45 k
 puppet-ssh         noarch 3.0.1-4.fb2de75git.el7 centos-openstack-queens  22 k
 puppet-staging     noarch 1.0.4-1.b466d93git.el7 centos-openstack-queens  78 k
 puppet-stdlib      noarch 4.24.0-1.b0d99adgit.el7
                                                  centos-openstack-queens 133 k
 puppet-swift       noarch 12.4.0-1.el7           centos-openstack-queens  95 k
 puppet-sysctl      noarch 0.0.11-1.el7           centos-openstack-queens 9.1 k
 puppet-tempest     noarch 12.5.0-1.el7           centos-openstack-queens  33 k
 puppet-trove       noarch 12.4.0-1.el7           centos-openstack-queens  58 k
 puppet-vcsrepo     noarch 2.3.0-1.bb1209egit.el7 centos-openstack-queens  44 k
 puppet-vswitch     noarch 8.4.0-1.el7            centos-openstack-queens  36 k
 puppet-xinetd      noarch 3.0.0-1.b95c79cgit.el7 centos-openstack-queens  21 k
 python-docutils    noarch 0.11-0.3.20130715svn7687.el7
                                                  base                    1.5 M
 python-enum34      noarch 1.0.4-1.el7            base                     52 k
 python-netifaces   x86_64 0.10.4-3.el7           base                     17 k
 python-ply         noarch 3.4-11.el7             base                    123 k
 python-pycparser   noarch 2.14-1.el7             base                    104 k
 python2-asn1crypto noarch 0.23.0-2.el7           centos-openstack-queens 172 k
 python2-cffi       x86_64 1.11.2-1.el7           centos-openstack-queens 229 k
 python2-cryptography
                    x86_64 2.1.4-1.el7            centos-openstack-queens 509 k
 python2-idna       noarch 2.5-1.el7              centos-openstack-queens  94 k
 python2-netaddr    noarch 0.7.19-5.el7           centos-openstack-queens 1.5 M
 python2-olefile    noarch 0.44-1.el7             centos-openstack-queens 773 k
 python2-pbr        noarch 3.1.1-1.el7            centos-openstack-queens 263 k
 python2-pillow     x86_64 4.0.0-1.el7            centos-openstack-queens 552 k
 python2-pyOpenSSL  noarch 17.3.0-3.el7           centos-openstack-queens  92 k
 ruby               x86_64 2.0.0.648-33.el7_4     base                     71 k
 ruby-augeas        x86_64 0.5.0-1.el7            centos-openstack-queens  23 k
 ruby-irb           noarch 2.0.0.648-33.el7_4     base                     92 k
 ruby-libs          x86_64 2.0.0.648-33.el7_4     base                    2.8 M
 ruby-shadow        x86_64 1.4.1-23.el7           centos-openstack-queens  13 k
 rubygem-bigdecimal x86_64 1.2.0-33.el7_4         base                     83 k
 rubygem-io-console x86_64 0.4.2-33.el7_4         base                     54 k
 rubygem-json       x86_64 1.7.7-33.el7_4         base                     79 k
 rubygem-psych      x86_64 2.0.0-33.el7_4         base                     82 k
 rubygem-rdoc       noarch 4.0.0-33.el7_4         base                    322 k
 rubygem-rgen       noarch 0.6.6-2.el7            centos-openstack-queens  84 k
 rubygems           noarch 2.0.14.1-33.el7_4      base                    219 k

Transaction Summary
================================================================================
Install  1 Package (+78 Dependent packages)

Total download size: 15 M
Installed size: 57 M
Downloading packages:
(1/79): PyYAML-3.10-11.el7.x86_64.rpm                      | 153 kB   00:00     
(2/79): hiera-1.3.4-5.el7.noarch.rpm                       |  25 kB   00:01     
(3/79): libselinux-ruby-2.5-12.el7.x86_64.rpm              | 121 kB   00:00     
(4/79): libyaml-0.1.4-11.el7_0.x86_64.rpm                  |  55 kB   00:00     
(5/79): libimagequant-2.8.2-2.el7.x86_64.rpm               |  52 kB   00:00     
(6/79): facter-2.4.4-4.el7.x86_64.rpm                      | 101 kB   00:03     
(7/79): openjpeg2-2.1.2-1.el7.x86_64.rpm                   | 112 kB   00:01     
(8/79): openstack-packstack-puppet-12.0.0-2.el7.noarch.rpm |  61 kB   00:00     
(9/79): openstack-packstack-12.0.0-2.el7.noarch.rpm        | 190 kB   00:01     
(10/79): puppet-aodh-12.4.0-1.el7.noarch.rpm               |  44 kB   00:00     
(11/79): puppet-apache-2.3.1-1.e587f2agit.el7.noarch.rpm   | 211 kB   00:01     
(12/79): puppet-archive-2.2.1-0.10888dbgit.el7.noarch.rpm  |  38 kB   00:00     
(13/79): puppet-ceilometer-12.5.0-1.el7.noarch.rpm         |  59 kB   00:00     
(14/79): puppet-certmonger-2.3.0-1.el7.noarch.rpm          |  21 kB   00:00     
(15/79): puppet-cinder-12.4.0-1.el7.noarch.rpm             |  96 kB   00:00     
(16/79): puppet-concat-4.1.1-1.d4857dfgit.el7.noarch.rpm   |  29 kB   00:00     
(17/79): puppet-corosync-6.0.1-0.9940eb9git.el7.noarch.rpm |  55 kB   00:00     
(18/79): puppet-firewall-1.12.0-1.3dc1990git.el7.noarch.rp |  65 kB   00:00     
(19/79): puppet-glance-12.5.0-1.el7.noarch.rpm             |  71 kB   00:00     
(20/79): puppet-gnocchi-12.4.0-1.el7.noarch.rpm            |  50 kB   00:00     
(21/79): puppet-heat-12.4.0-1.el7.noarch.rpm               |  54 kB   00:00     
(22/79): puppet-horizon-12.4.0-1.el7.noarch.rpm            |  45 kB   00:00     
(23/79): puppet-inifile-2.2.0-1.d2c38b9git.el7.noarch.rpm  |  34 kB   00:00     
(24/79): puppet-ironic-12.4.0-1.el7.noarch.rpm             |  95 kB   00:00     
(25/79): puppet-4.8.2-1.el7.noarch.rpm                     | 1.6 MB   00:10     
(26/79): puppet-keystone-12.4.0-1.el7.noarch.rpm           | 114 kB   00:01     
(27/79): puppet-magnum-12.2.0-1.el7.noarch.rpm             |  39 kB   00:00     
(28/79): puppet-memcached-3.1.0-1.el7.noarch.rpm           |  12 kB   00:00     
(29/79): puppet-manila-12.4.0-1.el7.noarch.rpm             |  61 kB   00:00     
(30/79): puppet-mysql-5.2.1-1.a5497b2git.el7.noarch.rpm    |  78 kB   00:00     
(31/79): puppet-neutron-12.4.0-1.el7.noarch.rpm            | 179 kB   00:01     
(32/79): puppet-nssdb-1.0.1-1.el7.noarch.rpm               | 6.7 kB   00:00     
(33/79): puppet-nova-12.4.0-1.el7.noarch.rpm               | 148 kB   00:01     
(34/79): puppet-openstack_extras-12.4.0-1.el7.noarch.rpm   |  39 kB   00:00     
(35/79): puppet-openstacklib-12.4.0-1.el7.noarch.rpm       |  48 kB   00:00     
(36/79): puppet-oslo-12.4.0-1.el7.noarch.rpm               |  36 kB   00:00     
(37/79): puppet-ovn-12.4.0-1.el7.noarch.rpm                |  21 kB   00:00     
(38/79): puppet-panko-12.4.0-1.el7.noarch.rpm              |  35 kB   00:00     
(39/79): puppet-redis-3.2.0-2.bfcc212git.el7.noarch.rpm    |  43 kB   00:00     
(40/79): puppet-remote-0.0.1-3.7420908git.el7.noarch.rpm   |  11 kB   00:00     
(41/79): puppet-rsync-0.4.0-3.447685fgit.el7.noarch.rpm    |  20 kB   00:00     
(42/79): puppet-sahara-12.4.0-1.el7.noarch.rpm             |  45 kB   00:00     
(43/79): puppet-ssh-3.0.1-4.fb2de75git.el7.noarch.rpm      |  22 kB   00:00     
(44/79): puppet-rabbitmq-8.1.1-0.d4b06b7git.el7.noarch.rpm | 326 kB   00:02     
(45/79): puppet-staging-1.0.4-1.b466d93git.el7.noarch.rpm  |  78 kB   00:00     
(46/79): puppet-stdlib-4.24.0-1.b0d99adgit.el7.noarch.rpm  | 133 kB   00:01     
(47/79): puppet-sysctl-0.0.11-1.el7.noarch.rpm             | 9.1 kB   00:00     
(48/79): puppet-swift-12.4.0-1.el7.noarch.rpm              |  95 kB   00:01     
(49/79): puppet-tempest-12.5.0-1.el7.noarch.rpm            |  33 kB   00:00     
(50/79): puppet-trove-12.4.0-1.el7.noarch.rpm              |  58 kB   00:00     
(51/79): puppet-vswitch-8.4.0-1.el7.noarch.rpm             |  36 kB   00:00     
(52/79): puppet-vcsrepo-2.3.0-1.bb1209egit.el7.noarch.rpm  |  44 kB   00:00     
(53/79): puppet-xinetd-3.0.0-1.b95c79cgit.el7.noarch.rpm   |  21 kB   00:00     
(54/79): python-enum34-1.0.4-1.el7.noarch.rpm              |  52 kB   00:00     
(55/79): python-netifaces-0.10.4-3.el7.x86_64.rpm          |  17 kB   00:00     
(56/79): python-ply-3.4-11.el7.noarch.rpm                  | 123 kB   00:00     
(57/79): python-pycparser-2.14-1.el7.noarch.rpm            | 104 kB   00:00     
(58/79): python-docutils-0.11-0.3.20130715svn7687.el7.noar | 1.5 MB   00:01     
(59/79): python2-asn1crypto-0.23.0-2.el7.noarch.rpm        | 172 kB   00:01     
(60/79): python2-cffi-1.11.2-1.el7.x86_64.rpm              | 229 kB   00:02     
(61/79): python2-idna-2.5-1.el7.noarch.rpm                 |  94 kB   00:00     
(62/79): python2-cryptography-2.1.4-1.el7.x86_64.rpm       | 509 kB   00:03     
(63/79): python2-olefile-0.44-1.el7.noarch.rpm             | 773 kB   00:06     
(64/79): python2-netaddr-0.7.19-5.el7.noarch.rpm           | 1.5 MB   00:08     
(65/79): python2-pbr-3.1.1-1.el7.noarch.rpm                | 263 kB   00:02     
(66/79): ruby-2.0.0.648-33.el7_4.x86_64.rpm                |  71 kB   00:00     
(67/79): python2-pyOpenSSL-17.3.0-3.el7.noarch.rpm         |  92 kB   00:00     
(68/79): ruby-irb-2.0.0.648-33.el7_4.noarch.rpm            |  92 kB   00:00     
(69/79): ruby-augeas-0.5.0-1.el7.x86_64.rpm                |  23 kB   00:00     
(70/79): rubygem-bigdecimal-1.2.0-33.el7_4.x86_64.rpm      |  83 kB   00:00     
(71/79): rubygem-io-console-0.4.2-33.el7_4.x86_64.rpm      |  54 kB   00:00     
(72/79): rubygem-json-1.7.7-33.el7_4.x86_64.rpm            |  79 kB   00:00     
(73/79): rubygem-psych-2.0.0-33.el7_4.x86_64.rpm           |  82 kB   00:00     
(74/79): rubygem-rdoc-4.0.0-33.el7_4.noarch.rpm            | 322 kB   00:00     
(75/79): ruby-shadow-1.4.1-23.el7.x86_64.rpm               |  13 kB   00:00     
(76/79): rubygems-2.0.14.1-33.el7_4.noarch.rpm             | 219 kB   00:00     
(77/79): ruby-libs-2.0.0.648-33.el7_4.x86_64.rpm           | 2.8 MB   00:00     
(78/79): python2-pillow-4.0.0-1.el7.x86_64.rpm             | 552 kB   00:03     
(79/79): rubygem-rgen-0.6.6-2.el7.noarch.rpm               |  84 kB   00:00     
--------------------------------------------------------------------------------
Total                                              392 kB/s |  15 MB  00:39     
Running transaction check
Running transaction test
Transaction test succeeded
Running transaction
  Installing : ruby-libs-2.0.0.648-33.el7_4.x86_64                         1/79 
  Installing : libyaml-0.1.4-11.el7_0.x86_64                               2/79 
  Installing : rubygem-bigdecimal-1.2.0-33.el7_4.x86_64                    3/79 
  Installing : rubygem-io-console-0.4.2-33.el7_4.x86_64                    4/79 
  Installing : rubygem-json-1.7.7-33.el7_4.x86_64                          5/79 
  Installing : rubygem-psych-2.0.0-33.el7_4.x86_64                         6/79 
  Installing : rubygems-2.0.14.1-33.el7_4.noarch                           7/79 
  Installing : ruby-2.0.0.648-33.el7_4.x86_64                              8/79 
  Installing : ruby-irb-2.0.0.648-33.el7_4.noarch                          9/79 
  Installing : rubygem-rdoc-4.0.0-33.el7_4.noarch                         10/79 
  Installing : 1:facter-2.4.4-4.el7.x86_64                                11/79 
  Installing : rubygem-rgen-0.6.6-2.el7.noarch                            12/79 
  Installing : PyYAML-3.10-11.el7.x86_64                                  13/79 
  Installing : ruby-augeas-0.5.0-1.el7.x86_64                             14/79 
  Installing : ruby-shadow-1.4.1-23.el7.x86_64                            15/79 
  Installing : 1:hiera-1.3.4-5.el7.noarch                                 16/79 
  Installing : libimagequant-2.8.2-2.el7.x86_64                           17/79 
  Installing : libselinux-ruby-2.5-12.el7.x86_64                          18/79 
  Installing : puppet-4.8.2-1.el7.noarch                                  19/79 
  Installing : puppet-stdlib-4.24.0-1.b0d99adgit.el7.noarch               20/79 
  Installing : puppet-inifile-2.2.0-1.d2c38b9git.el7.noarch               21/79 
  Installing : puppet-concat-4.1.1-1.d4857dfgit.el7.noarch                22/79 
  Installing : puppet-apache-2.3.1-1.e587f2agit.el7.noarch                23/79 
  Installing : puppet-sysctl-0.0.11-1.el7.noarch                          24/79 
  Installing : puppet-xinetd-3.0.0-1.b95c79cgit.el7.noarch                25/79 
  Installing : puppet-vcsrepo-2.3.0-1.bb1209egit.el7.noarch               26/79 
  Installing : puppet-rsync-0.4.0-3.447685fgit.el7.noarch                 27/79 
  Installing : puppet-firewall-1.12.0-1.3dc1990git.el7.noarch             28/79 
  Installing : puppet-memcached-3.1.0-1.el7.noarch                        29/79 
  Installing : puppet-vswitch-8.4.0-1.el7.noarch                          30/79 
  Installing : puppet-horizon-12.4.0-1.el7.noarch                         31/79 
  Installing : puppet-ssh-3.0.1-4.fb2de75git.el7.noarch                   32/79 
  Installing : puppet-redis-3.2.0-2.bfcc212git.el7.noarch                 33/79 
  Installing : puppet-nssdb-1.0.1-1.el7.noarch                            34/79 
  Installing : puppet-certmonger-2.3.0-1.el7.noarch                       35/79 
  Installing : puppet-archive-2.2.1-0.10888dbgit.el7.noarch               36/79 
  Installing : puppet-rabbitmq-8.1.1-0.d4b06b7git.el7.noarch              37/79 
  Installing : puppet-ovn-12.4.0-1.el7.noarch                             38/79 
  Installing : puppet-corosync-6.0.1-0.9940eb9git.el7.noarch              39/79 
  Installing : puppet-openstack_extras-12.4.0-1.el7.noarch                40/79 
  Installing : puppet-remote-0.0.1-3.7420908git.el7.noarch                41/79 
  Installing : puppet-staging-1.0.4-1.b466d93git.el7.noarch               42/79 
  Installing : puppet-mysql-5.2.1-1.a5497b2git.el7.noarch                 43/79 
  Installing : puppet-openstacklib-12.4.0-1.el7.noarch                    44/79 
  Installing : puppet-oslo-12.4.0-1.el7.noarch                            45/79 
  Installing : puppet-keystone-12.4.0-1.el7.noarch                        46/79 
  Installing : puppet-glance-12.5.0-1.el7.noarch                          47/79 
  Installing : puppet-cinder-12.4.0-1.el7.noarch                          48/79 
  Installing : puppet-nova-12.4.0-1.el7.noarch                            49/79 
  Installing : puppet-neutron-12.4.0-1.el7.noarch                         50/79 
  Installing : puppet-manila-12.4.0-1.el7.noarch                          51/79 
  Installing : puppet-ceilometer-12.5.0-1.el7.noarch                      52/79 
  Installing : puppet-gnocchi-12.4.0-1.el7.noarch                         53/79 
  Installing : puppet-heat-12.4.0-1.el7.noarch                            54/79 
  Installing : puppet-panko-12.4.0-1.el7.noarch                           55/79 
  Installing : puppet-sahara-12.4.0-1.el7.noarch                          56/79 
  Installing : puppet-ironic-12.4.0-1.el7.noarch                          57/79 
  Installing : puppet-trove-12.4.0-1.el7.noarch                           58/79 
  Installing : puppet-magnum-12.2.0-1.el7.noarch                          59/79 
  Installing : puppet-swift-12.4.0-1.el7.noarch                           60/79 
  Installing : puppet-aodh-12.4.0-1.el7.noarch                            61/79 
  Installing : puppet-tempest-12.5.0-1.el7.noarch                         62/79 
  Installing : 1:openstack-packstack-puppet-12.0.0-2.el7.noarch           63/79 
  Installing : python-netifaces-0.10.4-3.el7.x86_64                       64/79 
  Installing : python2-netaddr-0.7.19-5.el7.noarch                        65/79 
  Installing : python2-asn1crypto-0.23.0-2.el7.noarch                     66/79 
  Installing : python2-olefile-0.44-1.el7.noarch                          67/79 
  Installing : python2-pbr-3.1.1-1.el7.noarch                             68/79 
  Installing : python-ply-3.4-11.el7.noarch                               69/79 
  Installing : python-pycparser-2.14-1.el7.noarch                         70/79 
  Installing : python2-cffi-1.11.2-1.el7.x86_64                           71/79 
  Installing : openjpeg2-2.1.2-1.el7.x86_64                               72/79 
  Installing : python2-pillow-4.0.0-1.el7.x86_64                          73/79 
  Installing : python-docutils-0.11-0.3.20130715svn7687.el7.noarch        74/79 
  Installing : python2-idna-2.5-1.el7.noarch                              75/79 
  Installing : python-enum34-1.0.4-1.el7.noarch                           76/79 
  Installing : python2-cryptography-2.1.4-1.el7.x86_64                    77/79 
  Installing : python2-pyOpenSSL-17.3.0-3.el7.noarch                      78/79 
  Installing : 1:openstack-packstack-12.0.0-2.el7.noarch                  79/79 
  Verifying  : puppet-redis-3.2.0-2.bfcc212git.el7.noarch                  1/79 
  Verifying  : puppet-oslo-12.4.0-1.el7.noarch                             2/79 
  Verifying  : puppet-rsync-0.4.0-3.447685fgit.el7.noarch                  3/79 
  Verifying  : ruby-2.0.0.648-33.el7_4.x86_64                              4/79 
  Verifying  : puppet-ceilometer-12.5.0-1.el7.noarch                       5/79 
  Verifying  : puppet-nssdb-1.0.1-1.el7.noarch                             6/79 
  Verifying  : puppet-stdlib-4.24.0-1.b0d99adgit.el7.noarch                7/79 
  Verifying  : python2-cryptography-2.1.4-1.el7.x86_64                     8/79 
  Verifying  : puppet-gnocchi-12.4.0-1.el7.noarch                          9/79 
  Verifying  : rubygem-rdoc-4.0.0-33.el7_4.noarch                         10/79 
  Verifying  : python-enum34-1.0.4-1.el7.noarch                           11/79 
  Verifying  : ruby-augeas-0.5.0-1.el7.x86_64                             12/79 
  Verifying  : puppet-heat-12.4.0-1.el7.noarch                            13/79 
  Verifying  : 1:openstack-packstack-12.0.0-2.el7.noarch                  14/79 
  Verifying  : puppet-nova-12.4.0-1.el7.noarch                            15/79 
  Verifying  : puppet-cinder-12.4.0-1.el7.noarch                          16/79 
  Verifying  : python-docutils-0.11-0.3.20130715svn7687.el7.noarch        17/79 
  Verifying  : python2-idna-2.5-1.el7.noarch                              18/79 
  Verifying  : puppet-xinetd-3.0.0-1.b95c79cgit.el7.noarch                19/79 
  Verifying  : ruby-libs-2.0.0.648-33.el7_4.x86_64                        20/79 
  Verifying  : puppet-mysql-5.2.1-1.a5497b2git.el7.noarch                 21/79 
  Verifying  : rubygem-bigdecimal-1.2.0-33.el7_4.x86_64                   22/79 
  Verifying  : openjpeg2-2.1.2-1.el7.x86_64                               23/79 
  Verifying  : puppet-panko-12.4.0-1.el7.noarch                           24/79 
  Verifying  : puppet-sysctl-0.0.11-1.el7.noarch                          25/79 
  Verifying  : puppet-apache-2.3.1-1.e587f2agit.el7.noarch                26/79 
  Verifying  : rubygem-io-console-0.4.2-33.el7_4.x86_64                   27/79 
  Verifying  : puppet-firewall-1.12.0-1.3dc1990git.el7.noarch             28/79 
  Verifying  : puppet-remote-0.0.1-3.7420908git.el7.noarch                29/79 
  Verifying  : python2-cffi-1.11.2-1.el7.x86_64                           30/79 
  Verifying  : rubygems-2.0.14.1-33.el7_4.noarch                          31/79 
  Verifying  : puppet-certmonger-2.3.0-1.el7.noarch                       32/79 
  Verifying  : puppet-openstacklib-12.4.0-1.el7.noarch                    33/79 
  Verifying  : puppet-concat-4.1.1-1.d4857dfgit.el7.noarch                34/79 
  Verifying  : rubygem-rgen-0.6.6-2.el7.noarch                            35/79 
  Verifying  : puppet-4.8.2-1.el7.noarch                                  36/79 
  Verifying  : puppet-vcsrepo-2.3.0-1.bb1209egit.el7.noarch               37/79 
  Verifying  : python-ply-3.4-11.el7.noarch                               38/79 
  Verifying  : python2-pbr-3.1.1-1.el7.noarch                             39/79 
  Verifying  : python2-olefile-0.44-1.el7.noarch                          40/79 
  Verifying  : python2-asn1crypto-0.23.0-2.el7.noarch                     41/79 
  Verifying  : puppet-neutron-12.4.0-1.el7.noarch                         42/79 
  Verifying  : puppet-horizon-12.4.0-1.el7.noarch                         43/79 
  Verifying  : puppet-staging-1.0.4-1.b466d93git.el7.noarch               44/79 
  Verifying  : puppet-keystone-12.4.0-1.el7.noarch                        45/79 
  Verifying  : python2-netaddr-0.7.19-5.el7.noarch                        46/79 
  Verifying  : python-netifaces-0.10.4-3.el7.x86_64                       47/79 
  Verifying  : ruby-shadow-1.4.1-23.el7.x86_64                            48/79 
  Verifying  : rubygem-json-1.7.7-33.el7_4.x86_64                         49/79 
  Verifying  : 1:facter-2.4.4-4.el7.x86_64                                50/79 
  Verifying  : python2-pillow-4.0.0-1.el7.x86_64                          51/79 
  Verifying  : puppet-ssh-3.0.1-4.fb2de75git.el7.noarch                   52/79 
  Verifying  : rubygem-psych-2.0.0-33.el7_4.x86_64                        53/79 
  Verifying  : 1:openstack-packstack-puppet-12.0.0-2.el7.noarch           54/79 
  Verifying  : puppet-archive-2.2.1-0.10888dbgit.el7.noarch               55/79 
  Verifying  : puppet-sahara-12.4.0-1.el7.noarch                          56/79 
  Verifying  : libyaml-0.1.4-11.el7_0.x86_64                              57/79 
  Verifying  : puppet-glance-12.5.0-1.el7.noarch                          58/79 
  Verifying  : puppet-aodh-12.4.0-1.el7.noarch                            59/79 
  Verifying  : puppet-vswitch-8.4.0-1.el7.noarch                          60/79 
  Verifying  : puppet-ironic-12.4.0-1.el7.noarch                          61/79 
  Verifying  : puppet-ovn-12.4.0-1.el7.noarch                             62/79 
  Verifying  : puppet-openstack_extras-12.4.0-1.el7.noarch                63/79 
  Verifying  : puppet-trove-12.4.0-1.el7.noarch                           64/79 
  Verifying  : puppet-corosync-6.0.1-0.9940eb9git.el7.noarch              65/79 
  Verifying  : ruby-irb-2.0.0.648-33.el7_4.noarch                         66/79 
  Verifying  : puppet-memcached-3.1.0-1.el7.noarch                        67/79 
  Verifying  : libselinux-ruby-2.5-12.el7.x86_64                          68/79 
  Verifying  : puppet-inifile-2.2.0-1.d2c38b9git.el7.noarch               69/79 
  Verifying  : libimagequant-2.8.2-2.el7.x86_64                           70/79 
  Verifying  : 1:hiera-1.3.4-5.el7.noarch                                 71/79 
  Verifying  : PyYAML-3.10-11.el7.x86_64                                  72/79 
  Verifying  : puppet-tempest-12.5.0-1.el7.noarch                         73/79 
  Verifying  : python-pycparser-2.14-1.el7.noarch                         74/79 
  Verifying  : puppet-manila-12.4.0-1.el7.noarch                          75/79 
  Verifying  : puppet-magnum-12.2.0-1.el7.noarch                          76/79 
  Verifying  : puppet-swift-12.4.0-1.el7.noarch                           77/79 
  Verifying  : puppet-rabbitmq-8.1.1-0.d4b06b7git.el7.noarch              78/79 
  Verifying  : python2-pyOpenSSL-17.3.0-3.el7.noarch                      79/79 

Installed:
  openstack-packstack.noarch 1:12.0.0-2.el7                                     

Dependency Installed:
  PyYAML.x86_64 0:3.10-11.el7                                                   
  facter.x86_64 1:2.4.4-4.el7                                                   
  hiera.noarch 1:1.3.4-5.el7                                                    
  libimagequant.x86_64 0:2.8.2-2.el7                                            
  libselinux-ruby.x86_64 0:2.5-12.el7                                           
  libyaml.x86_64 0:0.1.4-11.el7_0                                               
  openjpeg2.x86_64 0:2.1.2-1.el7                                                
  openstack-packstack-puppet.noarch 1:12.0.0-2.el7                              
  puppet.noarch 0:4.8.2-1.el7                                                   
  puppet-aodh.noarch 0:12.4.0-1.el7                                             
  puppet-apache.noarch 0:2.3.1-1.e587f2agit.el7                                 
  puppet-archive.noarch 0:2.2.1-0.10888dbgit.el7                                
  puppet-ceilometer.noarch 0:12.5.0-1.el7                                       
  puppet-certmonger.noarch 0:2.3.0-1.el7                                        
  puppet-cinder.noarch 0:12.4.0-1.el7                                           
  puppet-concat.noarch 0:4.1.1-1.d4857dfgit.el7                                 
  puppet-corosync.noarch 0:6.0.1-0.9940eb9git.el7                               
  puppet-firewall.noarch 0:1.12.0-1.3dc1990git.el7                              
  puppet-glance.noarch 0:12.5.0-1.el7                                           
  puppet-gnocchi.noarch 0:12.4.0-1.el7                                          
  puppet-heat.noarch 0:12.4.0-1.el7                                             
  puppet-horizon.noarch 0:12.4.0-1.el7                                          
  puppet-inifile.noarch 0:2.2.0-1.d2c38b9git.el7                                
  puppet-ironic.noarch 0:12.4.0-1.el7                                           
  puppet-keystone.noarch 0:12.4.0-1.el7                                         
  puppet-magnum.noarch 0:12.2.0-1.el7                                           
  puppet-manila.noarch 0:12.4.0-1.el7                                           
  puppet-memcached.noarch 0:3.1.0-1.el7                                         
  puppet-mysql.noarch 0:5.2.1-1.a5497b2git.el7                                  
  puppet-neutron.noarch 0:12.4.0-1.el7                                          
  puppet-nova.noarch 0:12.4.0-1.el7                                             
  puppet-nssdb.noarch 0:1.0.1-1.el7                                             
  puppet-openstack_extras.noarch 0:12.4.0-1.el7                                 
  puppet-openstacklib.noarch 0:12.4.0-1.el7                                     
  puppet-oslo.noarch 0:12.4.0-1.el7                                             
  puppet-ovn.noarch 0:12.4.0-1.el7                                              
  puppet-panko.noarch 0:12.4.0-1.el7                                            
  puppet-rabbitmq.noarch 0:8.1.1-0.d4b06b7git.el7                               
  puppet-redis.noarch 0:3.2.0-2.bfcc212git.el7                                  
  puppet-remote.noarch 0:0.0.1-3.7420908git.el7                                 
  puppet-rsync.noarch 0:0.4.0-3.447685fgit.el7                                  
  puppet-sahara.noarch 0:12.4.0-1.el7                                           
  puppet-ssh.noarch 0:3.0.1-4.fb2de75git.el7                                    
  puppet-staging.noarch 0:1.0.4-1.b466d93git.el7                                
  puppet-stdlib.noarch 0:4.24.0-1.b0d99adgit.el7                                
  puppet-swift.noarch 0:12.4.0-1.el7                                            
  puppet-sysctl.noarch 0:0.0.11-1.el7                                           
  puppet-tempest.noarch 0:12.5.0-1.el7                                          
  puppet-trove.noarch 0:12.4.0-1.el7                                            
  puppet-vcsrepo.noarch 0:2.3.0-1.bb1209egit.el7                                
  puppet-vswitch.noarch 0:8.4.0-1.el7                                           
  puppet-xinetd.noarch 0:3.0.0-1.b95c79cgit.el7                                 
  python-docutils.noarch 0:0.11-0.3.20130715svn7687.el7                         
  python-enum34.noarch 0:1.0.4-1.el7                                            
  python-netifaces.x86_64 0:0.10.4-3.el7                                        
  python-ply.noarch 0:3.4-11.el7                                                
  python-pycparser.noarch 0:2.14-1.el7                                          
  python2-asn1crypto.noarch 0:0.23.0-2.el7                                      
  python2-cffi.x86_64 0:1.11.2-1.el7                                            
  python2-cryptography.x86_64 0:2.1.4-1.el7                                     
  python2-idna.noarch 0:2.5-1.el7                                               
  python2-netaddr.noarch 0:0.7.19-5.el7                                         
  python2-olefile.noarch 0:0.44-1.el7                                           
  python2-pbr.noarch 0:3.1.1-1.el7                                              
  python2-pillow.x86_64 0:4.0.0-1.el7                                           
  python2-pyOpenSSL.noarch 0:17.3.0-3.el7                                       
  ruby.x86_64 0:2.0.0.648-33.el7_4                                              
  ruby-augeas.x86_64 0:0.5.0-1.el7                                              
  ruby-irb.noarch 0:2.0.0.648-33.el7_4                                          
  ruby-libs.x86_64 0:2.0.0.648-33.el7_4                                         
  ruby-shadow.x86_64 0:1.4.1-23.el7                                             
  rubygem-bigdecimal.x86_64 0:1.2.0-33.el7_4                                    
  rubygem-io-console.x86_64 0:0.4.2-33.el7_4                                    
  rubygem-json.x86_64 0:1.7.7-33.el7_4                                          
  rubygem-psych.x86_64 0:2.0.0-33.el7_4                                         
  rubygem-rdoc.noarch 0:4.0.0-33.el7_4                                          
  rubygem-rgen.noarch 0:0.6.6-2.el7                                             
  rubygems.noarch 0:2.0.14.1-33.el7_4                                           

Complete!
[root@controller ~]# packstack --gen-answer-file /root/answers.txt
Packstack changed given value  to required value /root/.ssh/id_rsa.pub
[root@controller ~]# vi answers.txt
[root@controller ~]# packstack --answer-file /root/answers.txt
Welcome to the Packstack setup utility

The installation log file is available at: /var/tmp/packstack/20180525-084938-P5EQCL/openstack-setup.log

Installing:
Clean Up                                             [ DONE ]
Discovering ip protocol version                      [ DONE ]
root@172.25.0.11's password: 
root@172.25.0.10's password: 
Setting up ssh keys                                  [ DONE ]
Preparing servers                                    [ DONE ]
Pre installing Puppet and discovering hosts' details [ DONE ]
Preparing pre-install entries                        [ DONE ]
Installing time synchronization via NTP              [ DONE ]
Setting up CACERT                                    [ DONE ]
Preparing AMQP entries                               [ DONE ]
Preparing MariaDB entries                            [ DONE ]
Fixing Keystone LDAP config parameters to be undef if empty[ DONE ]
Preparing Keystone entries                           [ DONE ]
Preparing Glance entries                             [ DONE ]
Checking if the Cinder server has a cinder-volumes vg[ DONE ]
Preparing Cinder entries                             [ DONE ]
Preparing Nova API entries                           [ DONE ]
Creating ssh keys for Nova migration                 [ DONE ]
Gathering ssh host keys for Nova migration           [ DONE ]
Preparing Nova Compute entries                       [ DONE ]
Preparing Nova Scheduler entries                     [ DONE ]
Preparing Nova VNC Proxy entries                     [ DONE ]
Preparing OpenStack Network-related Nova entries     [ DONE ]
Preparing Nova Common entries                        [ DONE ]
Preparing Neutron LBaaS Agent entries                [ DONE ]
Preparing Neutron API entries                        [ DONE ]
Preparing Neutron L3 entries                         [ DONE ]
Preparing Neutron L2 Agent entries                   [ DONE ]
Preparing Neutron DHCP Agent entries                 [ DONE ]
Preparing Neutron Metering Agent entries             [ DONE ]
Checking if NetworkManager is enabled and running    [ DONE ]
Preparing OpenStack Client entries                   [ DONE ]
Preparing Horizon entries                            [ DONE ]
Preparing Swift builder entries                      [ DONE ]
Preparing Swift proxy entries                        [ DONE ]
Preparing Swift storage entries                      [ DONE ]
Preparing Gnocchi entries                            [ DONE ]
Preparing Redis entries                              [ DONE ]
Preparing Ceilometer entries                         [ DONE ]
Preparing Aodh entries                               [ DONE ]
Preparing Puppet manifests                           [ DONE ]
Copying Puppet modules and manifests                 [ DONE ]
Applying 172.25.0.10_controller.pp
Testing if puppet apply is finished: 172.25.0.10_controller.pp  [ / ] 
172.25.0.10_controller.pp:                           [ DONE ]        
Applying 172.25.0.10_network.pp
172.25.0.10_network.pp:                              [ DONE ]     
Applying 172.25.0.11_compute.pp
Applying 172.25.0.10_compute.pp
172.25.0.10_compute.pp:                              [ DONE ]     
172.25.0.11_compute.pp:                              [ DONE ]     
Applying Puppet manifests                            [ DONE ]
Finalizing                                           [ DONE ]

 **** Installation completed successfully ******

Additional information:
 * File /root/keystonerc_admin has been created on OpenStack client host 172.25.0.10. To use the command line tools you need to source the file.
 * To access the OpenStack Dashboard browse to http://172.25.0.10/dashboard .
Please, find your login credentials stored in the keystonerc_admin in your home directory.
 * Because of the kernel update the host 172.25.0.10 requires reboot.
 * The installation log file is available at: /var/tmp/packstack/20180525-084938-P5EQCL/openstack-setup.log
 * The generated manifests are available at: /var/tmp/packstack/20180525-084938-P5EQCL/manifests
[root@controller ~]# 
