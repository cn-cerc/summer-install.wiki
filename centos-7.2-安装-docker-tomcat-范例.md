yum update -y

# install nginx
yum -y install nginx

# install openjdk 1.8
yum -y install java-1.8.0-openjdk.x86_64

# install maven
wget http://repos.fedorapeople.org/repos/dchen/apache-maven/epel-apache-maven.repo -O /etc/yum.repos.d/epel-apache-maven.repo

yum -y install apache-maven

yum -y install git

git config --global credential.helper store

# install docker

yum -y install docker

service docker start

git clone https://github.com/cn-cerc/summer-sample.git

cd summer-sample

mvn clean package

vim /usr/share/maven/conf/settings.xml

添加如下内容：
···
<mirror>
	<id>nexus</id>
	<mirrorOf>*</mirrorOf>
	<url>http://121.40.194.178:8081/nexus/content/groups/public</url>
</mirror>
···