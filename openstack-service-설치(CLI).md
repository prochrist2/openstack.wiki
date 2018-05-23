2. openstack CLI 
1) 프로젝트 생성
openstack project create project1
2) 사용자 생성
openstack user create —password-prompt —project project1 user1
3) 역할 생성
openstack role create project1_role
4) 프로젝트에 사용자, 역할 할당
openstack role add —project project1 —user user1 project1_role
5) Public 네트워크 생성
openstack network create —share —external public_network
openstack subnet create —network public_network —no-dhcp —allocation-pool start=172.25.0.100,end=172.25.0.150 —subnet-range 172.25.0.0/24 —gateway=172.25.0.2 public_subnet
6) FLAVOR 생성
openstack flavor create —id 6 —ram 2048 —disk 20 —vcpus 1 —public m1.myflavor
7) 사용자 keystonerc 파일 생성
[root@controller ~(keystone_test_user)]# cat keystonerc_test_user
unset OS_SERVICE_TOKEN
export OS_USERNAME=test_user
export OS_PASSWORD=ktf010
export OS_AUTH_URL=http://172.25.0.10:5000/v2.0
export PS1=’[\u@\h \W(keystone_test_user)]\$ ’

export OS_TENANT_NAME=test_project
export OS_REGION_NAME=RegionOne
8) Private 네트워크 생성
openstack network create —internal private_network
openstack subnet create —dhcp —subnet-range 20.20.20.0/24 —network private_network private_subnet
9) 라우터 생성
openstack router create vRouter
openstack router set —external-gateway external_network vRouter
(neutron router-gateway-set vRouter public_network)
openstack router show vRouter
openstack router add subnet vRouter private_subnet
openstack router show vRouter
openstack subnet list
10) 이미지 생성
openstack image create —file=/home/busan/Downloads/CentOS-7-x86_64-GenericCloud.qcow2 —disk-format qcow2 —unprotected centos_img
11) 보안그룹 생성
openstack security group create “ssh&http”
openstack security group rule create —protocol tcp —dst-port 80 —ingress “ssh&http”
openstack security group rule create —protocol tcp —dst-port 22 —ingress “ssh&http”
openstack security group rule create —protocol icmp —ingress “ssh&http”
12) keypair 생성
openstack keypair create key1 > /root/key1.pem
openstack keypair list
13) Floating ip 생성
openstack floating ip create public_network
openstack floating ip list
14) 인스턴스 생성
openstack server create —image centos_img —flavor m1.myflavor —security-group “ssh&http” —key-name key1 —nic net-id=7af72c85-6a03-4020-a67e-21c9ef088db5 centos_server
15) Floating IP 할당
openstack server add floating ip centos_server 172.25.0.102
openstack floating ip list
openstack server list

인스턴스 접속

ssh -i /root/key1.pem centos@172.25.0.102
sudo passwd root

cat /etc/yum.repo.d/CentOS-Base.repo
cat /etc/resolv.conf 
yum -y install httpd
systemctl start httpd
systemctl enable httpd

16) 볼륨 생성
openstack volume create —size 1 —type iscsi vol1
openstack volume list
17) 볼륨 인스턴스 연결
openstack volume list
nova list
openstack server add volume centos_instance vol1
(nova volume-attach centos_server 4b0e4343-4777-4cfa-a74c-5acab0422ddb /dev/vdb)

인스턴스 접속
lsblk
fdisk -l
df -h
fdisk /dev/vdb
mkfs.ext4 /dev/vdb1
mount /dev/vdb1 /mnt/disk
vi /mnt/disk/test.data

openstack server remove volume centos_instance vol1
(nova volume-detach centos_server 4b0e4343-4777-4cfa-a74c-5acab0422ddb)
lsblk
df -h
fdisk -l
mkdir /mnt/disk2
mount /dev/vdb1 /mnt/disk2
cat /mnt/disk2/test.data ### 데이타 확인

18) SWIFT Container
swift list
openstack container create busan_container
(openstack swift create container pjh_container)
swift upload pjh_container /root/answers.txt
swift list pjh_container
swift download pjh_container /root/answers.txt