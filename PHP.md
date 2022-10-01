


rpm -qa | grep php


yum -y install epel-release

yum -y install http://rpms.famillecollet.com/enterprise/remi-release-7.rpm


yum -y install --disablerepo=* --enablerepo=epel,remi,remi-safe,remi-php72 php