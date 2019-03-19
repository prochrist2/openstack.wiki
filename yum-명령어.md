패키지 업데이트
# yum update -y

repolist 정보 확인
# yum repolist

openstack 관련 repository list 확인
# yum search openstack | grep repo$

openstack-newton 관련 repository 설치
# yum -y install centos-release-openstack-newton

등록된 repolist 확인
# yum repolist
# yum search openstack

packstack 설치
# yum -y install openstack-packstack

설치된 openstack 정보 확인 
# yum list *nova*