# install nginx
yum -y install nginx

# install openjdk 1.8
yum -y install openjdk1.8

# install maven
wget http://repos.fedorapeople.org/repos/dchen/apache-maven/epel-apache-maven.repo -O /etc/yum.repos.d/epel-apache-maven.repo
yum -y install apache-maven

# install docker
yum -y docker
service docker start

https://github.com/cn-cerc/summer-sample.git
cd summer-sample
mvn clean package
