## Ubuntu Linux Setup
```
Download Ubuntu 20.14 LTS ISO
```

## Install Java8, Java11 & Maven
```
sudo yum list java*jdk-devel
sudo yum install java-1.8.0-openjdk-devel.x86_64

sudo yum list java*jdk-devel
sudo yum install java-11-openjdk-devel.x86_64

sudo alternatives --config java
==> And choose java11
```

```
sudo wget https://archive.apache.org/dist/maven/maven-3/3.6.3/binaries/apache-maven-3.6.3-bin.tar.gz -P /tmp
sudo tar xf /tmp/apache-maven-3.6.3-bin.tar.gz -C /opt
sudo ln -s /opt/apache-maven-3.6.3 /opt/maven
sudo nano /etc/profile.d/maven.sh
```

Add below
```
# Apache Maven Environment Variables
# MAVEN_HOME for Maven 1 - M2_HOME for Maven 2
export M2_HOME=/opt/maven
export PATH=${M2_HOME}/bin:${PATH}
```

And next ..
```
sudo chmod +x /etc/profile.d/maven.sh
source /etc/profile.d/maven.sh
mvn --version 
```